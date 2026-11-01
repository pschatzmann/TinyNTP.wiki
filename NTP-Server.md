`TinyNTPServer` answers the requests of NTP clients, so a device can serve the time to the other devices in your network. A typical setup is a device that gets the time from the internet with a `TinyNTPClient` and serves it to the local network.

```cpp
#include <WiFi.h>
#include <WiFiUdp.h>
#include "TinyNTPClient.h"
#include "TinyNTPServer.h"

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
The complete sketch is [ntp-wifi-server](https://github.com/pschatzmann/TinyNTPClient/blob/main/examples/ntp-wifi-server/ntp-wifi-server.ino).

## Time source

`begin()` takes a `TinyTimeSource`: an object with a `getTimeMs()` method which returns the **UTC** time in milliseconds since 1970-01-01 and 0 as long as the time is not known. The library provides several, see [Server Time Sources](Server-Time-Sources):

- `TinyNTPClient` is a time source. Don't set a time offset (`setTimeOffsetSeconds()`) or a time zone on this client: the server must report UTC.
- `TinySystemTimeSource` serves the system clock and `TinyClockTimeSource` is a clock that you set from an RTC or a GPS.
- To use anything else, derive your own class from `TinyTimeSource` and implement `getTimeMs()`.

While the time source returns 0, the requests are ignored and the clients run into their timeout.

## Methods

| Method | Description |
|---|---|
| `begin(source, port = 123)` | Start listening. Returns false if the socket can't be opened |
| `process()` | Answer a pending request. Doesn't block: call it regularly in `loop()`. Returns true if a request was answered |
| `setStratum(n)` | Stratum that is reported to the clients (default 3). Use 1 for a reference clock (e.g. GPS), otherwise the stratum of your upstream server plus one |
| `getRequestCount()` | Number of requests that were answered |
| `getUDP()` | Access to the UDP object |
| `end()` | Stop listening |

## Port 123 and the client

The `TinyNTPClient` uses the port of the NTP server (123) as local port and keeps its socket open. If the same device runs a server on port 123, the client must use a different local port: `ntp.setLocalPort(12300)`. The default of the client has not changed.

## Limitations

- The reply contains the current time as reference time and a reference ID of 0, because the server doesn't know when its source was synchronized.
- There is no rate limit and no access control: don't make the server reachable from the internet.
- The server is an SNTP server: it supports the client mode (version 1 to 4) and does not keep any state.
- The UDP class needs the methods from the [UDP Stacks](UDP-Stacks) page and additionally `remoteIP()`, `remotePort()` and `beginPacket(IPAddress, port)`, which any Arduino `UDP` class has.
