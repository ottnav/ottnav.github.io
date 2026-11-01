---
title: "Streams do not play: 401, 403, other 4xx and 5xx errors"
section: connection
order: 160
legacy: [streams-not-playing-401-403-or-other-4xx-and-5xx-errors]
summary: "\"403 Access denied (incorrect key?)\", \"404 Stream not reachable\", \"cannot connect\": what the provider's server is saying."
---

The number is the answer of your provider's server
([list of HTTP codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)). The app shows it in front of its
message:

| The app shows | Usually means |
|---|---|
| `401 Access denied (incorrect key?). Contact your provider`, `403 ...` | The server refuses you: subscription expired, wrong login or key, the connection limit is reached, your IP or country is blocked, or the server wants particular request headers |
| `404 Stream not reachable. Contact your provider` (also 405, 410, 500, 502, 503) | The stream is gone or the server is down: the playlist is outdated, or the provider has a problem |
| `Stream not reachable (cannot connect). Contact your provider` | The server does not accept connections at all: wrong address, the server is down, or your network blocks it |

## What to try

1. **Play another channel.** If only some channels fail, the problem is with those streams: tell your provider.
2. **Reload the provider**: `Settings > Provider`, select it, `Reload data`. Stream links of some providers expire.
3. **Check the subscription and the number of devices.** Many providers allow one or two streams at a time; a stream
   left open on another device, a preview in the list or a recording counts too. See
   [The provider blocks my IP (403)]({% link _faq/connection/ip-blocked.md %}).
4. **Request headers.** Some servers accept only a particular `User-Agent` or `Referer`. Set them in
   `Settings > Provider`, select the provider, `Provider properties`: `HTTP User Agent (Content)` for streams,
   `HTTP Referer`, `Custom HTTP attributes` for other headers. A playlist can also set them per channel
   ([M3U playlist format]({% link _faq/formats/m3u.md %})).
5. **Try another network** (mobile hotspot, VPN). If it plays there, your network or IP is blocked: see
   [The provider is not reachable: proxy, DNS, VPN]({% link _faq/connection/network-proxy-dns-vpn.md %}).
6. **Ask your provider.** These codes come from their server, so only they can say why it refuses you.

If the channel list itself does not load, see [The provider does not load]({% link _faq/connection/provider-not-loading.md %}).
