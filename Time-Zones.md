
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

## TZ defines
`TinyTimeZones.h` (included by `TinyNTPClient.h`) defines the POSIX TZ string of every IANA time zone as a macro. The name is `TZ_` plus the IANA name in upper case, with all other characters replaced by `_`:

| IANA name | Define |
|---|---|
| Europe/Zurich | `TZ_EUROPE_ZURICH` |
| America/New_York | `TZ_AMERICA_NEW_YORK` |
| America/Argentina/Buenos_Aires | `TZ_AMERICA_ARGENTINA_BUENOS_AIRES` |
| Etc/GMT+5 | `TZ_ETC_GMT_PLUS_5` |

```cpp
ntp.setTimeZone(TZ_EUROPE_ZURICH);
```
Unused defines don't use any memory, and a misspelled name is a compile error. The list is generated from [posix_tz_db](https://github.com/nayarsystems/posix_tz_db) (MIT License) with `tools/generate_timezones.py`, which can be run again to pick up rule changes. The macro list is in [TinyTimeZones.h](https://github.com/pschatzmann/TinyNTPClient/blob/main/src/TinyNTPClient/TinyTimeZones.h).

A few zones can't be described by a POSIX string: Morocco, Western Sahara, Gaza and Hebron change their summer time every year for Ramadan. For Ireland the winter time is the "summer time" in the string, so `tm_isdst` is set in winter; the local time is correct.

## Examples

- [ntp-wifi-timezone](https://github.com/pschatzmann/TinyNTPClient/blob/main/examples/ntp-wifi-timezone/ntp-wifi-timezone.ino): local time for `TZ_EUROPE_ZURICH`
