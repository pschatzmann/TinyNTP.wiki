`TinyNTPClient` is a template: you select the network stack by passing the UDP class of that stack as template argument:

```cpp
TinyNTPClient<WiFiUDP> ntp(NTP_IP_GOOGLE_1);      // WiFi
TinyNTPClient<EthernetUDP> ntp(NTP_IP_GOOGLE_1);  // Ethernet
```
The constructor takes the NTP server (IP address or host name), the port (default 123) and the timeout in ms. The library has no dependency on a specific network library: include the header of your stack before `TinyNTP.h` and make sure that the network is connected before you call `ntp.begin()`.

## What a UDP class needs to provide

The library uses only these methods of the Arduino `UDP` API:

| Method | Used for |
|---|---|
| default constructor | the client creates its own instance (`ntp.getUDP()` gives access to it) |
| `begin(uint16_t port)` | open the local socket |
| `beginPacket(const char* host, uint16_t port)` | start the request. A host name needs DNS support of the stack, an IP address given as text does not |
| `write(const uint8_t*, size_t)` | the 48 byte NTP packet |
| `endPacket()` | send the request |
| `parsePacket()` | wait for the response |
| `available()`, `read(uint8_t*, size_t)` | read the response |
| `stop()` | close the socket |

The [NTP Server](NTP-Server) additionally needs `remoteIP()`, `remotePort()` and `beginPacket(IPAddress, uint16_t)` to answer the sender of a request.

Any class with these methods works, so the list below is only a guide to the usual ones.

## Stacks

| Hardware / library | Include | UDP class |
|---|---|---|
| ESP32 WiFi | `<WiFi.h>`, `<WiFiUdp.h>` | `WiFiUDP` |
| ESP32 Ethernet (`ETH.h`) | `<ETH.h>`, `<WiFiUdp.h>` | `WiFiUDP` |
| ESP8266 | `<ESP8266WiFi.h>`, `<WiFiUdp.h>` | `WiFiUDP` |
| Raspberry Pi Pico W (arduino-pico) | `<WiFi.h>` | `WiFiUDP` |
| Arduino UNO R4 WiFi | `<WiFiS3.h>` | `WiFiUDP` |
| WiFiNINA (Nano 33 IoT, MKR WiFi 1010, Nano RP2040 Connect) | `<WiFiNINA.h>`, `<WiFiUdp.h>` | `WiFiUDP` |
| WiFi101 (MKR1000) | `<WiFi101.h>`, `<WiFiUdp.h>` | `WiFiUDP` |
| Arduino GIGA, Portenta, Opta (Mbed) | `<WiFi.h>` or `<Ethernet.h>` | `WiFiUDP` / `EthernetUDP` |
| Ethernet (W5100, W5200, W5500) | `<Ethernet.h>` | `EthernetUDP` |
| EthernetENC (ENC28J60) | `<EthernetENC.h>` | `EthernetUDP` |
| UIPEthernet (ENC28J60) | `<UIPEthernet.h>` | `UIPUDP` |
| STM32Ethernet | `<STM32Ethernet.h>` | `EthernetUDP` |
| Teensy 4.1 with QNEthernet | `<QNEthernet.h>` | `qindesign::network::EthernetUDP` |
| WiFiEspAT (ESP8266/ESP32 as AT modem) | `<WiFiEspAT.h>` | `WiFiUDP` |
| WiFiEsp (ESP8266 as AT modem) | `<WiFiEsp.h>` | `WiFiEspUDP` |
| MKR GSM 1400 | `<MKRGSM.h>` | `GSMUDP` |
| MKR NB 1500 | `<MKRNB.h>` | `NBUDP` |
| Desktop with [arduino-emulator](https://github.com/pschatzmann/arduino-emulator) | `"WiFi.h"`, `"WiFiUdp.h"` | `WiFiUDP` |

The library is tested on the desktop with `WiFiUDP` and `EthernetUDP` of the Arduino emulator and with a class on top of POSIX sockets (see [Tests](Tests)), and the examples use the `WiFiUDP` of the ESP32. The other classes are the usual UDP classes of these libraries; they were not tested here, so check the name in the version of your library.

## Examples

### WiFi

```cpp
#include <WiFi.h>
#include <WiFiUdp.h>
#include "TinyNTP.h"

TinyNTPClient<WiFiUDP> ntp(NTP_IP_GOOGLE_1, 123, 1000);

void setup() {
  Serial.begin(115200);
  WiFi.begin("SSID", "PASSWORD");
  while (WiFi.status() != WL_CONNECTED) delay(500);
  ntp.begin();
}
```

### Ethernet

```cpp
#include <SPI.h>
#include <Ethernet.h>
#include "TinyNTP.h"

TinyNTPClient<EthernetUDP> ntp(NTP_IP_GOOGLE_1, 123, 1000);
byte mac[] = {0xDE, 0xAD, 0xBE, 0xEF, 0xFE, 0xED};

void setup() {
  Serial.begin(115200);
  Ethernet.begin(mac);  // DHCP
  ntp.begin();
}
```

### Another UDP class or a wrapper

If your stack does not provide the Arduino `UDP` API, or you want to use a different API, write a small class that provides the methods from the table above and use it as template argument:

```cpp
class MyUDP {
 public:
  uint8_t begin(uint16_t port);
  int beginPacket(const char* host, uint16_t port);
  size_t write(const uint8_t* buffer, size_t size);
  int endPacket();
  int parsePacket();
  int available();
  int read(uint8_t* buffer, size_t len);
  void stop();
};
TinyNTPClient<MyUDP> ntp(NTP_HOST_POOL);
```
On a platform without an Arduino core the client also expects a global function `unsigned long millis()` and a global object `Serial` with a method `print(const char*)` (the client prints diagnostic messages). The [command line tool](Command-Line-Tool) is an example: it has both, and a UDP class on top of POSIX sockets.

## Notes

- The client binds the local socket to the same port as the NTP server (123 by default). If another service on the device uses this port (e.g. a `TinyNTPServer`), the update fails: use `ntp.setLocalPort()` to select a different local port.
- Use the IP address of the NTP server if your stack has no (or an unreliable) DNS resolver.
- The NTP response is awaited for the timeout that you pass to the constructor (default 6000 ms), during which `update()` blocks.
- The UDP object is a member of the client: `ntp.getUDP()` gives access to it, e.g. for stack specific settings.
