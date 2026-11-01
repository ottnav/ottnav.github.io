---
title: "The provider is not reachable: proxy, DNS, VPN"
section: connection
order: 190
legacy: [provider-is-not-reachable-from-my-network-proxy-dns-vpn]
summary: "Provider blocked by your internet provider: in-app proxy (HTTP, SOCKS5), DNS over HTTPS, VPN check, wait for network."
---

If your provider works on another network (mobile data, a friend's Wi-Fi) but not on yours, your internet provider or
network may block it. The app has network options in `Settings > Extended settings > System settings > Network`
(not shown in `Simplified mode`):

- `Use DNS over HTTPS` (since 1.7.5.2, premium): the app looks up server addresses over an encrypted connection
  instead of your internet provider's DNS. Helps when that DNS does not resolve, or replaces, your provider's address.
  Needs an app restart.
- `Proxy server` (since 1.7.5.2, premium): the app connects through this proxy; the rest of the device does not.
  Enter it as `http://host:port` or `socks5://host:port`, with a login if needed: `socks5://user:pass@host:port`.
  Addresses in your local network bypass the proxy. Needs an app restart.
- `App should ensure that system-configured VPN is connected on app start`: for a VPN app you installed. While the VPN
  is not connected, the app does not load your providers and the TV guide; at start it opens the VPN app or the VPN
  settings so you can connect. The home screen shows whether the VPN is on (`☑ VPN` / `☐ VPN`).
- `Wait for the network connection to become live`: at start the app waits (up to 30 seconds) for the network before
  loading. For boxes that start the app before Wi-Fi or Ethernet is up.
- `Verify network availability before updating data from providers`: skip updates while the device has no network
  (on by default).
- `HTTP User-Agent`: what the app calls itself in its requests. Some providers accept only some players.
- `Allow invalid SSL certificates` (`Expert mode`): see
  [SSL errors: hostname not verified, chain validation failed]({% link _faq/connection/ssl-errors.md %}).

Blocked by IP or for too many connections rather than by network: see
[The provider blocks my IP (403)]({% link _faq/connection/ip-blocked.md %}).
