
By default the time is UTC (`getTimeMs()`, `getTimeSec()` and `getTm()`). To get the local time you can use a fixed offset, or a time zone with summer/winter time: a POSIX TZ string, for which the library has `TZ_*` defines for all zones.

## Fixed offset
```cpp
ntp.begin();
ntp.setTimeOffsetHours(1);   // or setTimeOffsetSeconds()
auto tm = ntp.getTm();       // UTC + 1 hour
```
The offset is added to `getTimeMs()`, `getTimeSec()` and `getTm()`. `begin()` and `end()` clear it: set it after `begin()`. There is no summer/winter time handling: you need to change the offset yourself. Don't set an offset on a client that is the time source of a [`TinyNTPServer`](NTP-Server): the server would serve the shifted time.

## POSIX TZ string
The library contains its own parser for [POSIX TZ strings](https://pubs.opengroup.org/onlinepubs/9699919799/basedefs/V1_chap08.html#tag_08_03), so it works on any platform and does not depend on `tzset()` or `localtime_r()`. Summer/winter time is switched automatically:
```cpp
ntp.setTimeZone("CET-1CEST,M3.5.0,M10.5.0/3");   // Europe/Zurich
std::tm tm = ntp.getLocalTm();                   // tm.tm_isdst is set in summer time
const char* name = ntp.getTimeZoneName();        // "CET" or "CEST"
```
The time zone does not change `getTimeMs()` and `getTm()`, which stay UTC: the local time is `getLocalTm()`. If the string is invalid, `setTimeZone()` returns false and `getLocalTm()` returns UTC. The time zone is kept by `end()` and `begin()`.

The string reads: standard time name and offset (the sign is inverted: `-1` means UTC+1), the summer time name, and the rules for the start and the end of summer time. `M3.5.0` is the last (5) Sunday (0) in March (3), `/3` is the time of day (default 02:00). Use either the fixed offset or the time zone, not both.

To find the string of a zone, or of your own computer, use the [command line tool](Command-Line-Tool#time-zones): `tinyntp tz zurich` or just `tinyntp tz`.

The strings for all zones can be found in [posix_tz_db](https://github.com/nayarsystems/posix_tz_db). A POSIX string contains only the current rules, so dates before the last rule change of a country can be wrong.

## TZ defines
`TinyTimeZones.h` (included by `TinyNTP.h`) defines the POSIX TZ string of every IANA time zone as a macro. The name is `TZ_` plus the IANA name in upper case, with all other characters replaced by `_`:

| IANA name | Define |
|---|---|
| Europe/Zurich | `TZ_EUROPE_ZURICH` |
| America/New_York | `TZ_AMERICA_NEW_YORK` |
| America/Argentina/Buenos_Aires | `TZ_AMERICA_ARGENTINA_BUENOS_AIRES` |
| Etc/GMT+5 | `TZ_ETC_GMT_PLUS_5` (UTC-5: the sign of the IANA names `Etc/GMT` is inverted) |

```cpp
ntp.setTimeZone(TZ_EUROPE_ZURICH);
```
Unused defines don't use any memory, and a misspelled name is a compile error. The list is generated from [posix_tz_db](https://github.com/nayarsystems/posix_tz_db) (MIT License) with `tools/generate_timezones.py`, which can be run again to pick up rule changes. The macro list is in [TinyTimeZones.h](https://github.com/pschatzmann/TinyNTP/blob/main/src/TinyNTP/TinyTimeZones.h).

A few zones can't be described by a POSIX string: Morocco, Western Sahara, Gaza and Hebron change their summer time every year for Ramadan. For Ireland the winter time is the "summer time" in the string, so `tm_isdst` is set in winter; the local time is correct.

## TinyTimeZone: without the client

The parser is a class of its own. Use it to convert any UTC time, e.g. from a `TinyClockTimeSource` or an RTC:

```cpp
TinyTimeZone zurich(TZ_EUROPE_ZURICH);
if (!zurich.isValid()) { /* wrong string: UTC is used */ }

time_t utc = 1782907200;                     // 2026-07-01 12:00:00 UTC
std::tm local = zurich.toLocal(utc);         // 14:00:00, tm_isdst = 1
const char* name = zurich.name(utc);         // "CEST"
int32_t offset = zurich.offsetSeconds(utc);  // 7200
bool summer = zurich.isDst(utc);
```
`setTimeZone(tz)` sets a new string and returns false if it is invalid; `hasDst()` tells if the zone has summer time. The conversion needs no `tzset()`.

## Examples

- [ntp-wifi-timezone](https://github.com/pschatzmann/TinyNTP/blob/main/examples/ntp-wifi-timezone/ntp-wifi-timezone.ino): local time for `TZ_EUROPE_ZURICH`
