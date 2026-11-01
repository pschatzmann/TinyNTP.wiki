The [NTP Server](NTP-Server) does not have a clock of its own: it serves the time of a **time source** that you pass to `begin()`. This page describes the possible time sources and what to expect from each of them.

## The interface

A time source is any object with this method:

```cpp
uint64_t getTimeMs();  // UTC in milliseconds since 1970-01-01, 0 if not known
```
- The time must be **UTC**: no time zone and no time offset.
- Return **0** as long as the time is not known (not synchronized, no GPS fix, ...). The server doesn't answer requests while the time is 0, so the clients don't get a wrong time.
- The server calls it twice per request (when the request arrives and just before the reply is sent), so it should be fast and must not block.

```cpp
MyTimeSource source;
server.begin(source);
```

## Overview

| Time source | Accuracy (typical) | Needs | Stratum |
|---|---|---|---|
| [TinyNTPClient](#tinyntpclient-time-from-the-internet) | few ms | network, internet access | upstream + 1 |
| [System time](#system-time-esp32--esp8266) (SNTP) | few ms to some 10 ms | ESP32, ESP8266 | upstream + 1 |
| [GPS with PPS](#gps) | < 1 ms | GPS receiver with PPS output | 1 |
| [GPS without PPS](#gps) | 10 ms to some 100 ms | GPS receiver (serial) | 1 or 2 |
| [RTC](#rtc-ds3231-ds1307-pcf8523-) | 1 s, or better if aligned | RTC chip | see below |

The accuracy values are rough guides, not measurements: they depend on your hardware, network and code.

The stratum that you tell the clients with `server.setStratum()` is a statement about the quality of the time: 1 is a reference clock (GPS with PPS), a server that gets its time from another NTP server has the stratum of that server plus 1 (the default of the server is 3, which is right for most public servers). A higher stratum makes clients prefer other servers.

## TinyNTPClient: time from the internet

The easiest source. The client is already a time source:

```cpp
TinyNTPClient<WiFiUDP> ntp(NTP_IP_GOOGLE_1, 123, 1000);
TinyNTPServer<WiFiUDP> server;

ntp.setLocalPort(12300);  // the server uses port 123
ntp.begin();
server.begin(ntp);
// in loop(): server.process(); and ntp.update() from time to time
```
- Do not call `setTimeOffsetSeconds()` or `setTimeZone()` on this client: `getTimeMs()` includes the offset.
- Between two updates the client runs on `millis()` with a correction factor, so the time stays good between the updates. Update about once per hour.
- Use only one kind of upstream server: don't mix servers that smear leap seconds (Google, Meta) with others.

Complete sketch: [ntp-wifi-server](https://github.com/pschatzmann/TinyNTPClient/blob/main/examples/ntp-wifi-server/ntp-wifi-server.ino).

## System time (ESP32, ESP8266)

The ESP32 and ESP8266 cores have their own SNTP client that sets the system clock. You can serve this clock without `TinyNTPClient`:

```cpp
class SystemTimeSource {
 public:
  uint64_t getTimeMs() {
    timeval tv;
    gettimeofday(&tv, nullptr);
    if (tv.tv_sec < 1700000000) return 0;  // clock not set yet
    return tv.tv_sec * 1000ULL + tv.tv_usec / 1000;
  }
};
SystemTimeSource source;

void setup() {
  // ... connect to the network ...
  configTime(0, 0, "pool.ntp.org");  // UTC: offset 0
  server.begin(source);
}
```
This also works for any system that has a `gettimeofday()` clock set by other means (e.g. a Linux computer with the emulator). The check for a year 2023 or later detects an unset clock (which starts at 1970).

## GPS

A GPS receiver is the only source that is independent of the internet. The accuracy depends on how you read it:

- **With a PPS (pulse per second) output**: the pulse marks the start of the second within about a microsecond. Read the date and time from the serial NMEA data for the second and use the pulse interrupt to set the millisecond to 0. This can give the stratum 1 and a time that is good to well below a millisecond (the limit is then the network and `process()` timing).
- **Without PPS**: the serial data arrives some 10 to several 100 ms after the second, and the delay varies with the receiver and the baud rate. Compensate with the age of the data. Use stratum 2 to be on the safe side.

A sketch of such a source with the [TinyGPSPlus](https://github.com/mikalhart/TinyGPSPlus) and [Time](https://github.com/PaulStoffregen/Time) libraries (without PPS; not tested on hardware):

```cpp
#include <TinyGPS++.h>
#include <TimeLib.h>

TinyGPSPlus gps;

class GpsTimeSource {
 public:
  uint64_t getTimeMs() {
    if (!gps.time.isValid() || !gps.date.isValid()) return 0;  // no fix
    tmElements_t tm;
    tm.Year = gps.date.year() - 1970;
    tm.Month = gps.date.month();
    tm.Day = gps.date.day();
    tm.Hour = gps.time.hour();
    tm.Minute = gps.time.minute();
    tm.Second = gps.time.second();
    uint64_t ms = makeTime(tm) * 1000ULL + gps.time.centisecond() * 10;
    return ms + gps.time.age();  // time since the data was received
  }
};

void loop() {
  while (Serial1.available()) gps.encode(Serial1.read());  // feed the parser
  server.process();
}
```
Feed the parser often: the `age()` is only as good as the time between the data and the call of `gps.encode()`. If the fix is lost, the time source should return 0 again after a while (check `gps.time.age()`), otherwise the server serves a time that slowly drifts.

## RTC (DS3231, DS1307, PCF8523, ...)

A battery buffered RTC chip keeps the time while the device is off. The chips have only a resolution of one second, so the time source adds the milliseconds from `millis()`:

```cpp
#include <RTClib.h>
RTC_DS3231 rtc;

class RtcTimeSource {
 public:
  // read the RTC: call it at start and from time to time
  void sync() {
    _sec = rtc.now().unixtime();
    _ms = millis();
  }
  uint64_t getTimeMs() {
    if (_sec == 0) return 0;
    return _sec * 1000ULL + (millis() - _ms);
  }
 protected:
  uint32_t _sec = 0, _ms = 0;
};
```
- The time is only good to about **one second**: reading the RTC returns the whole second, but not how far we are in the second. You get a better result if you read the RTC again until the second changes and take the millis at this moment (or use the square wave output of the DS3231 as PPS).
- Call `sync()` regularly (e.g. every few minutes): `millis()` is not as exact as the RTC, and the correction factor of the `TinyNTPClient` does not apply here.
- A DS3231 is temperature compensated and is accurate to a few seconds per year. The DS1307 and similar chips can be off by minutes per month.
- An RTC is only as good as the time it was set to. Use it as a **fallback** for the time of the internet or the GPS rather than as the only source, and give it a **high stratum** (e.g. 8 to 10) so that clients prefer other servers.

## Combining sources

A time source can use several sources with a fallback, e.g. the NTP client first and the RTC if the network is down:

```cpp
class FallbackTimeSource {
 public:
  uint64_t getTimeMs() {
    uint64_t t = ntp.getTimeMs();     // 0 until the first update
    return t != 0 ? t : rtc.getTimeMs();
  }
  RtcTimeSource rtc;
};
```
Keep in mind that the stratum of the server is a single value. If the source can change, set the stratum to the worst one.

## Checking the result

Check what a client sees with an NTP tool on a computer in the same network:

```bash
sntp <ip of the device>
ntpdate -q <ip of the device>
```
The offset should be small and the same as with a public server. An offset of up to a second is normal for an RTC.
