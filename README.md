# tumbleweed-network-monitoring

> Network monitoring for openSUSE Tumbleweed — blackbox probes + ping latency

Prometheus metrics and Grafana dashboard for HTTP/ICMP probing and network latency.

---

## What is monitored

| Signal | Source | Tool |
|---|---|---|
| HTTP endpoint availability | blackbox_exporter (:9115) | Prometheus |
| ICMP ping success | blackbox_exporter (:9115) | Prometheus |
| DNS resolution probe | blackbox_exporter (:9115) | Prometheus |
| Ping latency (P50, P95, P99) | ping_exporter (:9427) | Prometheus |

---

## Contents

```
tumbleweed-network-monitoring/
├── grafana/
│   └── network-full-v1.json     # Grafana dashboard export
├── prometheus/
│   ├── blackbox-targets.yml     # blackbox_exporter scrape targets
│   └── ping-targets.yml         # ping_exporter scrape targets
├── blackbox/
│   └── blackbox.yml             # blackbox_exporter module config
├── CHANGELOG.md
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
├── MAINTAINERS
├── README.md
├── RELEASE
├── SECURITY.md
└── SUPPORT.md
```

---

## Requirements

- openSUSE Tumbleweed
- blackbox_exporter
- ping_exporter
- Prometheus, Grafana

## License

GNU General Public License v3.0 — see [LICENSE](./LICENSE)
