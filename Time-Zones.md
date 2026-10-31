# Time Zones

By default the time is UTC. There are 3 ways to get the local time:

## Fixed offset
```cpp
ntp.setTimeOffsetHours(1);   // or setTimeOffsetSeconds()
auto tm = ntp.getTm();
```
There is no summer/winter time handling: you need to change the offset yourself.

## POSIX TZ string
The library contains its own parser for [POSIX TZ strings](https://pubs.opengroup.org/onlinepubs/9699919799/basedefs/V1_chap08.html#tag_08_03), so it works on any platform and does not depend on `tzset()` or `localtime_r()`. Summer/winter time is switched automatically:
```cpp
ntp.setTimeZone("CET-1CEST,M3.5.0,M10.5.0/3");   // Europe/Zurich
std::tm tm = ntp.getLocalTm();                   // tm.tm_isdst is set in summer time
const char* name = ntp.getTimeZoneName();        // "CET" or "CEST"
```
The string reads: standard time name and offset (the sign is inverted: `-1` means UTC+1), the summer time name, and the rules for the start and the end of summer time. `M3.5.0` is the last (5) Sunday (0) in March (3), `/3` is the time of day (default 02:00). Use either the fixed offset or the time zone, not both.

The strings for all zones can be found in [posix_tz_db](https://github.com/nayarsystems/posix_tz_db). A POSIX string contains only the current rules, so dates before the last rule change of a country can be wrong.

## City dictionary
`TinyTimeZoneDB` maps city names to POSIX TZ strings. You provide the array, so you only pay for the cities that you need:
```cpp
const TinyTimeZoneEntry cities[] = {
    {"Europe/Zurich", "CET-1CEST,M3.5.0,M10.5.0/3"},
    {"America/New_York", "EST5EDT,M3.2.0,M11.1.0"},
    {"Asia/Tokyo", "JST-9"},
};
TinyTimeZoneDB timeZones(cities);

ntp.setTimeZone(timeZones.find("Europe/Zurich"));  // "Zurich" works as well
```
`find()` ignores the case and returns `nullptr` for an unknown city.

## Examples

- [ntp-wifi-timezone](https://github.com/pschatzmann/TinyNTPClient/blob/main/examples/ntp-wifi-timezone/ntp-wifi-timezone.ino): local time for a POSIX TZ string
- [ntp-wifi-city](https://github.com/pschatzmann/TinyNTPClient/blob/main/examples/ntp-wifi-city/ntp-wifi-city.ino): local time for a city from a dictionary
