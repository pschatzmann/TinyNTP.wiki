`TinyNTPServers.h` (included by `TinyNTPClient.h`) defines the host names and IP addresses of well known public NTP servers, so you don't need to look them up:

```cpp
TinyNTPClient<WiFiUDP> ntp(NTP_IP_GOOGLE_1);        // IP address: no DNS needed
TinyNTPClient<WiFiUDP> ntp2(NTP_HOST_POOL_CH);      // host name: needs DNS
```

## IP addresses (`NTP_IP_*`)

| Operator | Defines |
|---|---|
| Google (`time.google.com`) | `NTP_IP_GOOGLE_1` to `NTP_IP_GOOGLE_4` |
| Cloudflare (`time.cloudflare.com`) | `NTP_IP_CLOUDFLARE_1`, `NTP_IP_CLOUDFLARE_2` |
| NIST, USA | `NTP_IP_NIST` (load balanced), `NTP_IP_NIST_A`, `NTP_IP_NIST_B`, `NTP_IP_NIST_C` |
| Meta (`time.facebook.com`) | `NTP_IP_FACEBOOK` |
| PTB, Germany | `NTP_IP_PTB_1` to `NTP_IP_PTB_3` |
| METAS, Switzerland | `NTP_IP_METAS` |

Google and Meta smear leap seconds, so they can differ from other servers by up to 0.5 s around a leap second: don't mix them in one setup.

## Host names (`NTP_HOST_*`)

| Define | Host name |
|---|---|
| `NTP_HOST_POOL` | pool.ntp.org |
| `NTP_HOST_POOL_EUROPE`, `_NORTH_AMERICA`, `_SOUTH_AMERICA`, `_ASIA`, `_OCEANIA`, `_AFRICA` | europe.pool.ntp.org, ... |
| `NTP_HOST_POOL_CH`, `_DE`, `_US` | ch.pool.ntp.org, ... |
| `NTP_HOST_GOOGLE` | time.google.com |
| `NTP_HOST_CLOUDFLARE` | time.cloudflare.com |
| `NTP_HOST_NIST` | time.nist.gov |
| `NTP_HOST_FACEBOOK` | time.facebook.com |
| `NTP_HOST_APPLE` | time.apple.com |
| `NTP_HOST_MICROSOFT` | time.windows.com |
| `NTP_HOST_PTB` | ptbtime1.ptb.de |
| `NTP_HOST_METAS` | ntp.metas.ch |

## Notes

- All IP addresses were checked with an NTP request on 2026-10-31. The operators can change them without notice: use the host names if your stack has a DNS resolver.
- There are no IP defines for `pool.ntp.org`, `time.apple.com` and `time.windows.com`: they hand out different addresses by region and change often.
- Please respect the usage policies of the operators. Polling once per hour is plenty.
