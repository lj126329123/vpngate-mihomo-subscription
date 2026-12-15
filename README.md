# Auto-updating JP/KR Mihomo subscription

This public repository publishes a Mihomo-compatible configuration generated from the public VPN Gate node list.

**Stable import URL:**

```text
https://raw.githubusercontent.com/lj126329123/vpngate-mihomo-subscription/main/mihomo-jp-kr.yaml
```

GitHub Actions refreshes `mihomo-jp-kr.yaml` every three hours and can also be run manually from the Actions tab. The URL remains the same as the file is updated. In the Clash/Mihomo client, import the URL as a remote configuration/subscription and set its update interval to three hours or less.

The repository and its subscription file are public. Node availability and country pool size vary because VPN Gate nodes are operated by volunteers. The generator keeps the previous published file if a refresh cannot produce a usable configuration.
