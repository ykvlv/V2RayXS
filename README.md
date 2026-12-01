# V2RayXS

A personal fork of [tzmax/V2RayXS](https://github.com/tzmax/V2RayXS) by tzmax, the macOS menu bar app for Xray.

Below are the fork's changes since upstream [247e771](https://github.com/tzmax/V2RayXS/commit/247e7713b48d1ed3dec2646f9a6afb64e3b28dff) that a user would notice or that change how the app behaves.

## Changes

- **Subscriptions.** One menu item imports share links and adds http(s) links as subscriptions. Requests carry a V2RayXS User-Agent and a hardcoded HWID, which remnawave needs. Servers are cached, encrypted when configuration encryption is on, so the app starts without network, and refresh on the provider's `profile-update-interval`. The server menu groups them under the subscription's `profile-title`, with `announce` as a tooltip.
- **Full Xray configs** ([Incy format](https://docs.incy.cc/en/full-xray-config/)) from a subscription become servers that run with their own outbounds, routing and DNS behind the app's inbounds.
- **Routing.** A Happ/Incy routing profile from the subscription becomes the routing rules, DNS and geodata; the Routing menu chooses it or a manual rule set. A last rule that matches every port is dropped and its outbound becomes the default, so `IPIfNonMatch` still checks IP rules. One server runs at a time: "Use All" and the `balance` route are gone.
- **Core.** Xray 26.9.9 and Loyalsoldier geodata are bundled. A custom core in `~/Library/Application Support/V2RayXS/xray-core/` must be 26.9.9 or later, and `geoip.dat` and `geosite.dat` there without `xray` replace only the geodata. Advanced > Core > Update Geodata downloads them there.
- **TUN mode.** The core's outbounds are bound to the physical interface, so server addresses need no routes around the tunnel. The core answers DNS with FakeDNS, so connections reach the proxy by name, and the helper points the system resolver through the tunnel. IPv6 is rejected, and a network change rebuilds the setup. Switching TUN on or off keeps traffic in the proxy or the tunnel throughout.
- **Other.** With configuration encryption on, the password dialog opens at launch. All targets need macOS 13. Update checks and links point to ykvlv/V2RayXS. `tests/` checks subscription parsing and routing; each file has its build command at the top.
