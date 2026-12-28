# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Update the upstream kube-state-metrics chart from 9.0.1 to 9.2.0 (kube-state-metrics [v2.21.0](https://github.com/kubernetes/kube-state-metrics/releases/tag/v2.21.0)).
- **Breaking:** `kube_pod_init_container_resource_requests` and `kube_pod_init_container_resource_limits` no longer export the `node` of the pod (stored as `exported_node` in 0.1.0). Their `node` label is the node of kube-state-metrics. To get the node of the pod, join with `kube_pod_info` on `uid` and take its `node` label.
- **Breaking:** kube-state-metrics validates flags and allowlists at startup and exits on invalid values. The defaults of this app are valid; check your own overrides.

### Fixed

- With custom resource state metrics enabled (off by default), changes to unrelated CRDs no longer make kube-state-metrics rebuild its stores. During a rebuild, scrapes returned HTTP 200 with missing or no metrics ([kubernetes/kube-state-metrics#3128](https://github.com/kubernetes/kube-state-metrics/issues/3128)).
- Scrapes during a relist no longer return missing metrics ([kubernetes/kube-state-metrics#3144](https://github.com/kubernetes/kube-state-metrics/pull/3144)).

### Security

- kube-state-metrics v2.21.0 updates `golang.org/x/crypto` (CVE-2026-56854), `golang.org/x/net`, gRPC and OpenTelemetry.

## [0.1.0] - 2026-11-12

### Added

- First release: the upstream kube-state-metrics chart 9.0.1 (kube-state-metrics 2.20.0) with Giant Swarm defaults, aligned with the kube-state-metrics in `kube-prometheus-stack-app`: the image from gsoci, VPA, network policy, the label allowlist, and the relabelings for dashboards and cardinality on the ServiceMonitor.
- Network policy that allows egress to the API server by port, 443 and 6443, like the kube-state-metrics in `kube-prometheus-stack-app`, and ingress to the metrics ports.
- Scrape the kube-state-metrics telemetry endpoint (`selfMonitor`), with the same `app` and `node` labels as the kube-state-metrics endpoint.

[Unreleased]: https://github.com/giantswarm/kube-state-metrics-app/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/giantswarm/kube-state-metrics-app/releases/tag/v0.1.0
