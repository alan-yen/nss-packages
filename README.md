# nss-packages (`NSS-12.5-K6.x`)

Qualcomm **NSS 12.5** networking packages feed for OpenWrt `25.12` (Linux 6.12 LTS), forked from **[qosmio/nss-packages](https://github.com/qosmio/nss-packages)** and maintained as the companion NSS feed for **[aywl1207/openwrt-ipq807x-qnap-301w](https://github.com/aywl1207/openwrt-ipq807x-qnap-301w)** (QNAP QHora-301W).

## Supported SoCs

- **IPQ807x** (tested on QNAP QHora-301W, `qualcommax/ipq807x`)
- **IPQ60xx** (untested)
- **IPQ50xx** (untested)

> **Note**: This repository is the OpenWrt package feed only. It requires the corresponding NSS kernel patches and `qca-nss-dp` / `qca-ssdk` integration from the main OpenWrt tree (`aywl1207/openwrt-ipq807x-qnap-301w` or `qosmio/openwrt-ipq`).

## Maintained Fixes on Top of `qosmio/nss-packages`

| Package | Fix |
|---|---|
| `firmware/nss-firmware` | Pre-creates `qca-nss0.bin -> qca-nss0-retail.bin` (and `qca-nss1.bin -> qca-nss1-retail.bin` on IPQ807x) at package install time so `request_firmware()` loads NSS firmware immediately in kernel space without waiting on usermode `procd` hotplug. |
| `qca-nss-drv` | Fixes unbalanced `enable_irq()` during NAPI busy poll (upstream PR #72) and triggers rebuild when NSS 12.5 firmware selection changes (upstream PR #79). |
| `qca-nss-ecm` | Preserves explicit directional UDP conntrack QoS priorities instead of overwriting with `skb->priority` (upstream PR #78). |
| `qca-ssdk-shell` | Fixes parallel `make` race condition during multi-core builds (upstream PR #74). |

## Usage in `feeds.conf.default`

```text
src-git nss_packages https://github.com/aywl1207/nss-packages.git;NSS-12.5-K6.x
```

## License

See [`LICENSE`](LICENSE) and individual package Makefiles.
