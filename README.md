# kasa_exporter

Prometheus exporter for TP-Link Kasa smart plugs with energy monitoring.

It exposes energy metrics (current, voltage, power) from Kasa smart plugs that
have an energy meter, along with device information and reachability status.

[![CI](https://github.com/thelande/kasa_exporter/actions/workflows/ci.yml/badge.svg)](https://github.com/thelande/kasa_exporter/actions/workflows/ci.yml)
![Docker Pulls](https://img.shields.io/docker/pulls/thelande/kasa_exporter)
![License](https://img.shields.io/badge/license-Apache-2.0-blue.svg)

## Metrics

| Metric               | Type  | Description                                    |
| -------------------- | ----- | ---------------------------------------------- |
| `kasa_up`            | gauge | `1` if the device is reachable, `0` otherwise  |
| `kasa_meta`          | info  | Device information (`alias` label)             |
| `kasa_device_current`| gauge | Current pulled by the device (mA)              |
| `kasa_device_voltage`| gauge | Input voltage of the device (mV)               |
| `kasa_device_power_mw`| gauge | Power consumption of the device (mW)           |

The energy metrics (`kasa_device_current`, `kasa_device_voltage`,
`kasa_device_power_mw`) are only exposed for devices with an energy meter.

## Usage

The exporter serves metrics for a single device per request: the device's IP
address is passed as the `target` query parameter.

```
http://localhost:9907/metrics?target=192.168.1.50
```

A simple web page at `/` lets you enter a target and fetch its metrics.

### Docker

```sh
docker run -d --name kasa-exporter -p 9907:9907 docker.io/thelande/kasa_exporter:rolling
```

Images are published to Docker Hub as `thelande/kasa_exporter` with tags
`rolling`, `v<version>` and `sha-<git-sha>`.

### Kubernetes

Apply the manifests in `deploy/manifests/` (Deployment + Service in the
`monitoring` namespace):

```sh
kubectl apply -f deploy/manifests/
```

### Prometheus

Because the target is a per-request query parameter, use one scrape config
per device:

```yaml
scrape_configs:
  - job_name: kasa
    metrics_path: /metrics
    params:
      target: ["192.168.1.50"]
    static_configs:
      - targets: ["kasa-exporter.monitoring.svc.cluster.local:9907"]
```

## Development

Requirements: [mise](https://mise.jdx.dev) and [uv](https://docs.astral.sh/uv/)
(Python >= 3.14 is managed by mise).

```sh
mise install    # install python, uv, ruff, pre-commit and bump-my-version
uv sync         # install dependencies
```

Available mise tasks:

| Task          | Description                          |
| ------------- | ------------------------------------ |
| `mise dev`    | Run the app locally with `fastapi dev` |
| `mise lint`   | Lint with ruff                       |
| `mise fix`    | Lint and auto-fix with ruff          |
| `mise fmt`    | Format with ruff                     |
| `mise analyze`| Analyze the dependency graph         |
| `mise build`  | Build the wheel with uv              |
| `mise bump <patch\|minor\|major>` | Bump the version and tag the release |

Pre-commit hooks (trailing whitespace, end-of-file, YAML, ruff) run on commit:

```sh
pre-commit install
```

## Releasing

Pushing a `v*` tag triggers the CI: pre-commit checks, a multi-arch Docker
image build pushed to Docker Hub, and a GitHub release with generated notes.

```sh
mise bump patch   # or minor / major — updates pyproject.toml, deploy manifests and docker-bake.hcl
git push --follow-tags
```

## License

[Apache-2.0](LICENSE)
