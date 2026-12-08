# keda-helm-chart

This repository holds an unmodified copy of the official [KEDA](https://keda.sh/) Helm chart.

| Chart | App version | Chart path | Package | SHA-256 | Source |
| --- | --- | --- | --- | --- | --- |
| 2.21.1 | 2.21.1 | `charts/keda-2.21.1/` | `packages/keda-2.21.1.tgz` | `76b45621e48e18c9872cdc0c46295e4cbac1236fd379d06bca38ef91d8fb883e` | [Artifact Hub](https://artifacthub.io/packages/helm/kedacore/keda/2.21.1) / [keda-2.21.1.tgz](https://kedacore.github.io/charts/keda-2.21.1.tgz) |

Helm repository: https://kedacore.github.io/charts (chart `kedacore/keda`).

The SHA-256 matches the digest published on Artifact Hub, in the Helm repository `index.yaml`, and a direct download of the chart package.

Chart files were extracted from the official package without changes. The original `.tgz` is kept under `packages/`.

## Kubernetes compatibility

KEDA's [Kubernetes compatibility matrix](https://keda.sh/docs/latest/operate/cluster/#kubernetes-compatibility) (tested versions, "N-2" policy):

| KEDA | Kubernetes tested | Helm chart(s) on Artifact Hub |
| --- | --- | --- |
| v2.21 | v1.34 – v1.36 | 2.21.1 (this repo), 2.21.0 |
| v2.20 | v1.33 – v1.35 | 2.20.2, 2.20.1, 2.20.0 |
| v2.19 | v1.32 – v1.34 | 2.19.0 |

**Kubernetes v1.34 is supported by KEDA v2.19, v2.20 and v2.21; v2.21 is the latest**, so this repo publishes chart 2.21.1 (appVersion 2.21.1). Note that v1.34 is at the **lower edge** of the v2.21 tested range (v1.34 – v1.36); if you need to stay in the middle of the range, v2.20 (v1.33 – v1.35) is the alternative, but it is not included here. The chart itself only declares `kubeVersion: >=v1.23.0-0`. KEDA is community-supported and other versions may work but are not guaranteed.

The [v2.21.0 release notes](https://github.com/kedacore/keda/releases/tag/v2.21.0) list breaking changes when upgrading from v2.20 (service account token audience enforcement, Temporal scaler settings, Azure Pipelines in-flight jobs); review them before upgrading.

## Container images

Digests were resolved with [crane](https://github.com/google/go-containerregistry) 0.22.1 on **2026-12-08 12:33 Asia/Taipei (UTC+8)**, rendering the chart with default values and again with every optional component enabled (cert-manager, ServiceMonitors/PodMonitors/PrometheusRules, PodDisruptionBudgets, network policies). The chart does not pin image digests; tags can be re-pushed, so these SHAs are point-in-time. All three images are published only on GHCR (`ghcr.io/kedacore/*`, tag defaults to appVersion), so the digests below were resolved from `ghcr.io` itself and there is no other registry to compare. Every package page and `?tag=2.21.1` link was checked to return HTTP 200.

Machine-readable copies: [`images/inventory.csv`](images/inventory.csv) and [`images/inventory.json`](images/inventory.json).

### Chart 2.21.1 (appVersion 2.21.1)

| component | image:tag | index digest | amd64 digest | arm64 digest | GHCR | default/optional |
| --- | --- | --- | --- | --- | --- | --- |
| KEDA operator | `ghcr.io/kedacore/keda:2.21.1` | `sha256:d09d92c0a310e3057a3c54df387b99abf2bf31352218dbe1adcb00e807886488` | `sha256:3cf67fd9662888224a2b60e1d6629eb4dc11821aa621a920132aa664d595a8f4` | `sha256:f150841ec35dbb73ad3f8d660fa57f19ae52286f6f68492b121d353be28fbd4b` | [package](https://github.com/kedacore/keda/pkgs/container/keda) · [2.21.1](https://github.com/kedacore/keda/pkgs/container/keda?tag=2.21.1); resolved on `ghcr.io` | default — Always deployed (no toggle). `image.keda.*`; tag defaults to appVersion 2.21.1 |
| Metrics API server | `ghcr.io/kedacore/keda-metrics-apiserver:2.21.1` | `sha256:747e376b3e80dc4f72bf4f7043f47cc4cdb56f34b1aed9531789f474996e1c84` | `sha256:24df19f4bf5e8368c79dddf74011971ef9fd566180cdbe93f92ed628584146f2` | `sha256:3171d3ea6b940cead418ae9da4a00d378b8f783bb0ac4a2b157e81acfb9d7eb4` | [package](https://github.com/kedacore/keda/pkgs/container/keda-metrics-apiserver) · [2.21.1](https://github.com/kedacore/keda/pkgs/container/keda-metrics-apiserver?tag=2.21.1); resolved on `ghcr.io` | default — `metricsServer.enabled=true` by default; set `false` to drop this image. `image.metricsApiServer.*` |
| Admission webhooks | `ghcr.io/kedacore/keda-admission-webhooks:2.21.1` | `sha256:5f4b0b0f7831b9f53738be85e99449a1747a5effa970305fe602455ab0f4fcd3` | `sha256:afbaf9407657824b9a9697a59a4647f9c6fabe14951cc265f7419c0ba39168fd` | `sha256:d70aac9185978a8b2846aee0a8c0324fd559d28e7be6e6a8dbb3e646f605caf5` | [package](https://github.com/kedacore/keda/pkgs/container/keda-admission-webhooks) · [2.21.1](https://github.com/kedacore/keda/pkgs/container/keda-admission-webhooks?tag=2.21.1); resolved on `ghcr.io` | default — `webhooks.enabled=true` by default; set `false` to drop this image. `image.webhooks.*` |

Each index also lists `linux/s390x` and attestation (`unknown/unknown`) manifests; only the amd64 and arm64 digests are shown.

**Hook/test-only images:** none. The chart has no Helm hooks, no test pods, and no Jobs or CronJobs. Disabling `metricsServer.enabled` and `webhooks.enabled` leaves only the operator image. `operator.extraContainers` and `operator.extraInitContainers` are empty by default and would add user-supplied images. `global.image.registry` and `image.*.registry`/`repository`/`tag` can override registries and tags.

## License

The upstream project and chart are licensed under the Apache License, Version 2.0. Copyright 2020 The KEDA Authors.

The top-level `LICENSE` file is the Apache-2.0 text from [kedacore/charts](https://github.com/kedacore/charts). It is byte-identical to the [kedacore/keda](https://github.com/kedacore/keda) LICENSE at tag `v2.21.1`.
