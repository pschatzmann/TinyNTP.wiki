`TinyNTPServer` answers the requests of NTP clients, so a device can serve the time to the other devices in your network. A typical setup is a device that gets the time from the internet with a `TinyNTPClient` and serves it to the local network.

```cpp
#include <WiFi.h>
#include <WiFiUdp.h>
#include "TinyNTP.h"

TinyNTPClient<WiFiUDP> ntp(NTP_IP_GOOGLE_1, 123, 1000);
TinyNTPServer<WiFiUDP> server;

void setup() {
  // ... connect to the network ...
  ntp.setLocalPort(12300);  // the server uses port 123
  ntp.begin();
  server.begin(ntp);        // port 123
}

void loop() {
  server.process();         // answers a pending request
  // ... call ntp.update() from time to time ...
}
```
The complete sketch is [ntp-wifi-server](https://github.com/pschatzmann/TinyNTP/blob/main/examples/ntp-wifi-server/ntp-wifi-server.ino).

## Time source

`begin()` takes a `TinyTimeSource`: an object with a `getTimeMs()` method which returns the **UTC** time in milliseconds since 1970-01-01 and 0 as long as the time is not known. The library provides several, see [Server Time Sources](Server-Time-Sources):

- `TinyNTPClient` is a time source. Don't set a time offset (`setTimeOffsetSeconds()`) on this client: it is part of `getTimeMs()`, but the server must report UTC. A time zone (`setTimeZone()`) is fine: it does not change `getTimeMs()`.
- `TinySystemTimeSource` serves the system clock and `TinyClockTimeSource` is a clock that you set from an RTC or a GPS.
- To use anything else, derive your own class from `TinyTimeSource` and implement `getTimeMs()`.

While the time source returns 0, the requests are ignored and the clients run into their timeout.

## Methods

| Method | Description |
|---|---|
| `begin(source, port = 123)` | Start listening. Returns false if the socket can't be opened |
| `process()` | Answer a pending request. Doesn't block: call it regularly in `loop()`. Returns true if a request was answered |
| `setStratum(n)` | Stratum that is reported to the clients (default 3). Use 1 for a reference clock (e.g. GPS), otherwise the stratum of your upstream server plus one |
| `enableTimeSetting(secret)` | Allow to [set the time over the network](#setting-the-time-over-the-network) (off by default) |
| `disableTimeSetting()` | Do not allow it (default) |
| `getRequestCount()` | Number of requests that were answered |
| `getTimeSetCount()` | Number of times the time was set over the network |
| `getUDP()` | Access to the UDP object |
| `end()` | Stop listening |

## Setting the time over the network

NTP has no way to set the time of a server, so a device with only a `TinyClockTimeSource` (RTC, GPS) could not be given the time from outside. For this the server supports an optional **set time request**, which you send with the [command line tool](Command-Line-Tool):

```cpp
server.begin(clockSource);
server.enableTimeSetting("a-long-random-secret");
```
```bash
tinyntp set 192.168.1.50 -k a-long-random-secret
```
The time is set on the time source with `TinyTimeSource::setTimeMs()`. `TinyClockTimeSource` supports this. For a source that is backed by an RTC, derive from it and write the RTC as well (see [Server Time Sources](Server-Time-Sources#rtc-ds3231-ds1307-pcf8523-)). A source that does not override `setTimeMs()` (e.g. `TinyNTPClient`) answers "not supported".

**How it works**, so that you can judge the security:
- The request is a private message (NTP mode 7, never sent by NTP clients) on the NTP port, so you don't need another port.
- The tool asks the device for a *nonce*, then sends the time with a **HMAC-SHA256** (secret, nonce and time). The secret is never sent over the network.
- A nonce is valid for 10 seconds and can be used once, and only the last nonce that the server has issued is valid. A recorded request is therefore useless: it cannot be replayed, and the time cannot be changed without the secret. A request with a wrong signature does not use up the nonce, so nobody can block a valid request by sending bad ones.
- The tool measures the round trip time and adds half of it to the time, so the time is set to within a few ms on a LAN.
- Times before 2020 are refused.

**What it does not protect**: the messages are not encrypted, so someone in your network can see the time that you set (it's not secret), and anybody who knows the secret can change the time that the server serves. Use a long random secret, keep it out of your public code, and use this in a trusted network only. Without `enableTimeSetting()`, the server ignores all set requests.

## Port 123 and the client

The `TinyNTPClient` uses the port of the NTP server (123) as local port and keeps its socket open. If the same device runs a server on port 123, the client must use a different local port: `ntp.setLocalPort(12300)`. The default of the client has not changed.

## Limitations

- The reply contains the current time as reference time and a reference ID of 0, because the server doesn't know when its source was synchronized.
- There is no rate limit and no access control: don't make the server reachable from the internet.
- The server is an SNTP server: it supports the client mode (version 1 to 4) and does not keep any state for the clients (only the last nonce for setting the time).
- The UDP class needs the methods from the [UDP Stacks](UDP-Stacks) page and additionally `remoteIP()`, `remotePort()` and `beginPacket(IPAddress, port)`, which any Arduino `UDP` class has.
