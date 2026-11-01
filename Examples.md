The examples are in the directory [examples](https://github.com/pschatzmann/TinyNTP/tree/main/examples). Open them in the Arduino IDE (File > Examples > TinyNTP), enter the name and the password of your network (`ssid`, `password`) and upload them. They use the `WiFiUDP` of the ESP32; for other boards and network libraries change the UDP class, see [UDP Stacks](UDP-Stacks).

| Example | Shows |
|---|---|
| [ntp-wifi](https://github.com/pschatzmann/TinyNTP/blob/main/examples/ntp-wifi/ntp-wifi.ino) | The basics: get the UTC time, update it every 60 seconds, a [fixed time offset](Time-Zones#fixed-offset) of one hour and the correction factor of `millis()` |
| [ntp-wifi-timezone](https://github.com/pschatzmann/TinyNTP/blob/main/examples/ntp-wifi-timezone/ntp-wifi-timezone.ino) | The local time with summer/winter time for Zurich (`TZ_EUROPE_ZURICH`), see [Time Zones](Time-Zones) |
| [ntp-wifi-server](https://github.com/pschatzmann/TinyNTP/blob/main/examples/ntp-wifi-server/ntp-wifi-server.ino) | A device that gets the time from the internet once an hour and [serves it](NTP-Server) to the other devices in your network. The client uses another local port, because the server uses port 123 |
| [ntp-wifi-server-rtc](https://github.com/pschatzmann/TinyNTP/blob/main/examples/ntp-wifi-server-rtc/ntp-wifi-server-rtc.ino) | A server that serves the time of an RTC (DS3231) with a high stratum, and whose time can be [set over the network](NTP-Server#setting-the-time-over-the-network) with the [command line tool](Command-Line-Tool) (the RTC is written as well). It needs the RTClib library and a board with an RTC |

## On the desktop

The examples except the one with the RTC can also be built as programs for the desktop with CMake and the [Arduino emulator](https://github.com/pschatzmann/arduino-emulator), which is downloaded from GitHub:

```bash
cmake -S examples -B build-examples && cmake --build build-examples
./build-examples/ntp-wifi-timezone/ntp-wifi-timezone
```
Each of these example directories also has its own `CMakeLists.txt`, so that you can build one example on its own:

```bash
cmake -S examples/ntp-wifi -B build-ntp-wifi && cmake --build build-ntp-wifi
```
The whole project (the examples, the [`tinyntp` tool](Command-Line-Tool) and, with `-DTINYNTP_BUILD_TESTS=ON`, the [tests](Tests)) builds with `cmake -S . -B build && cmake --build build`. The emulator is downloaded once for all of it (`cmake/Emulator.cmake`). The Arduino IDE adds `Arduino.h` to each `.ino` file; the CMake files do the same.

On Linux, binding the UDP port 123 needs root: without it the emulator prints `could not bind socket: 13` (twice at the start), but the programs still work, because the system chooses a port when the request is sent. To avoid the messages run them with `sudo`, or call `ntp.setLocalPort()` with another port in the sketch.
