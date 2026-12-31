# GKE Autopilot allowlist confirmation (manual e2e)

Manual end-to-end check that a New Relic `WorkloadAllowlist` admits the privileged nri-kubernetes
workload on GKE Autopilot and that the expected node/host metrics show up. Not wired into CI. Run it by
hand against an existing GKE Autopilot cluster.

## What is here

| File | Purpose |
|---|---|
| `newrelic-infrastructure-hostnet-on.workloadallowlist.yaml` | Fixture CR, node-scoped shape (`hostNetwork: true`). |
| `newrelic-infrastructure-hostnet-off.workloadallowlist.yaml` | Fixture CR, pod-scoped shape (`hostNetwork: false`). |
| `newrelic-infrastructure-hostnet-on-v5-0-2.workloadallowlist.yaml` / `-off-v5-0-2` | Same shapes, plus env `^NEW_RELIC_METADATA_KUBERNETES_.*$`, which `nri-metadata-injection` adds to the kubelet pods when it runs in the same namespace. |
| `.env.example` | Runner config template (copy to `.env`, gitignored). |
| `../test-specs-gke-autopilot.yml` | The two scenarios and their metric assertions. |
| `../e2e-values-gke-autopilot-node.yml` / `-pod.yml` | Helm values per shape (kubelet DaemonSet only; ksm + controlPlane disabled). |
| `../run-gke-autopilot-e2e.sh` | The runner. |

These CRs are the New Relic `WorkloadAllowlist` files for GKE Autopilot, the same manifests submitted
to Google. Google treats an approved file as immutable, so a pod-spec change ships as a new file next to
the old one, and Warden admits a pod that matches any of them. Keep them in sync with what is submitted.
They are both the test fixtures here and the source a drift-check would diff against.

## Image source: released vs local

The runner asks which images the workload runs (`IMAGE_SOURCE`):

- `released` (default): the published `newrelic/nri-kubernetes` image (chart default). No registry, no
  build, no push. Confirms the allowlist against the shipped artifact, and it's the quickest path.
- `local`: build the integration image from source, push it to a registry the cluster can pull, then run
  that. Confirms your source/chart changes. Requires `REGISTRY` plus docker auth. The approved CRs pin the
  image to `^(docker\.io/)?newrelic/nri-kubernetes$`, so an image from any other registry is denied by
  Warden unless you loosen the `image` regex in a local copy of the CR.

## Prerequisites

- A GKE Autopilot cluster you can reach. The runner defaults to your active kube-context and only
  verifies it, never switches. The `WorkloadAllowlist` CRD only exists on Autopilot, and applying a CR
  directly requires a "blessed" project.
- A New Relic production account: `ACCOUNT_ID`, a USER API key, an INGEST license key.
- `helm`, `kubectl`, `go`. Local mode also needs `docker`, `make compile-multiarch`, and a container
  registry the cluster can pull from (Artifact Registry).

## Run it

```bash
bash e2e/run-gke-autopilot-e2e.sh
```

The runner prompts for anything missing (context, registry, tag, account id, keys), shows defaults, and
offers to save your answers to a gitignored `.env` so later runs are non-interactive. It never switches
your kube-context or docker/gcloud identity. If the context is wrong or the push is unauthenticated, it
prints the exact command to run and exits.

## What each scenario asserts

Both scenarios deploy only the kubelet DaemonSet and assert:

- `k8s.node.*`, `k8s.pod.*`, `k8s.container.*` are present (the agent is scraping the kubelet).
- The host layer is present (`SystemSample` / `ProcessSample`). That is what the allowlist buys.

Shape-specific:

- node (`hostNetwork: true`): `NetworkSample` reports multiple interfaces (node `eth0` plus `cilium_*` /
  `lxc*`), so network metrics are node-scoped.
- pod (`hostNetwork: false`): `NetworkSample` is present but scoped to the agent pod's `eth0`.

The assertion schema has a lower bound but no upper bound, so node-vs-pod is an observational check:
compare the `net ifaces` value each scenario logs. Node should be clearly higher than pod.

## Host-layer query model

The host layer lands as infra-agent events (`SystemSample` / `ProcessSample` / `NetworkSample`), scoped
by `clusterName`, not as `host.*` Metric names (`metricName LIKE 'host.%'` is empty). The scenarios
assert those event types. If you re-run against a different cluster or agent version, sanity-check that
these events populate for your `clusterName`.

## Negative check (manual)

To prove the CR is what admits the workload, delete it and redeploy the same values. Warden should deny
the privileged pod.

```bash
# released images (default). For a local dev image, append the same --set images.integration.* flags the runner uses.
kubectl delete -f gke-autopilot-allowlists/newrelic-infrastructure-hostnet-on.workloadallowlist.yaml
helm upgrade --install neg --namespace nr-neg --create-namespace ../charts/newrelic-infrastructure \
  --values e2e-values-gke-autopilot-node.yml --set global.licenseKey=$LICENSE_KEY --set global.cluster=neg
kubectl get pods -n nr-neg   # expect the kubelet pod blocked by Warden
```
