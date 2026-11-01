Welcome to the TinyNTP wiki! TinyNTP is an NTP client and server for Arduino.

Include `TinyNTP.h`: it provides everything. All classes are in the namespace `tiny_ntp`, and `TinyNTP.h` uses it (`using namespace tiny_ntp;`), so the pages use the plain class names. If your code has classes with the same names, define `NO_TINY_NTP_NAMESPACE` before you include `TinyNTP.h` and write `tiny_ntp::TinyNTPClient<...>`. The individual headers in `src/TinyNTP/` do not use the namespace. The `NTP_*` and `TZ_*` defines are macros: they have no namespace.

- [UDP Stacks](UDP-Stacks): the supported networking stacks (WiFi, Ethernet, GSM, ...) and what a UDP class needs to provide
- [Time Zones](Time-Zones): fixed offset, POSIX TZ strings, the `TZ_*` defines and `TinyTimeZone`
- [NTP Server](NTP-Server): serve the time to your network with TinyNTPServer
- [Server Time Sources](Server-Time-Sources): the possible time sources for the NTP server (NTP, system time, GPS, RTC)
- [Public NTP Servers](Public-NTP-Servers): the `NTP_IP_*` and `NTP_HOST_*` defines for well known NTP servers
- [Examples](Examples): the example sketches, also for the desktop
- [Command Line Tool](Command-Line-Tool): `tinyntp` for the desktop: query a server, serve the time of your computer, set the time of a device
- [Tests](Tests): the automatic tests for the desktop
