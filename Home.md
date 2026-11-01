Welcome to the TinyNTP wiki! TinyNTP is an NTP client and server for Arduino.

Include `TinyNTP.h`: it provides everything. All classes are in the namespace `tiny_ntp`. `TinyNTP.h` applies `using namespace tiny_ntp;` automatically in Arduino sketches (`ARDUINO` is defined), so the pages use the plain class names. On other platforms write `tiny_ntp::TinyNTPClient<...>` or add `using namespace tiny_ntp;` yourself. The individual headers are in `src/TinyNTP/` and do not use the namespace. The `NTP_*` and `TZ_*` defines are macros: they have no namespace.

- [Time Zones](Time-Zones)
- [UDP Stacks](UDP-Stacks)
- [NTP Server](NTP-Server): serve the time to your network with TinyNTPServer
- [Server Time Sources](Server-Time-Sources): the possible time sources for the NTP server (NTP, system time, GPS, RTC)
- [Public NTP Servers](Public-NTP-Servers): defines for well known NTP servers
- [Command Line Tool](Command-Line-Tool): tinyntp for the desktop
- [Tests](Tests): the automatic tests for the desktop
