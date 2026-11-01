The [NTP Server](NTP-Server) does not have a clock of its own: it serves the time of a **time source** that you pass to `begin()`. This page describes the possible time sources and what to expect from each of them.

## The interface

A time source is an object of a class that is derived from the abstract class `TinyTimeSource` (`TinyNTP/TinyTimeSource.h`, included by `TinyNTP.h`):

```cpp
class TinyTimeSource {
 public:
  virtual uint64_t getTimeMs() = 0;  // UTC in milliseconds since 1970-01-01, 0 if not known
  virtual bool setTimeMs(uint64_t unixMs) { return false; }  // optional: set the time
};
```
- The time must be **UTC**: no time zone and no time offset.
- Return **0** as long as the time is not known (not synchronized, no GPS fix, ...). The server doesn't answer requests while the time is 0, so the clients don't get a wrong time.
- `setTimeMs()` is optional. The server calls it when the time is [set over the network](NTP-Server#setting-the-time-over-the-network); the default says "not supported".
- The server calls `getTimeMs()` twice per request (when the request arrives and just before the reply is sent), so it should be fast and must not block.

```cpp
server.begin(source);  // source is a TinyTimeSource
```

To use your own source, derive from the class:

```cpp
class MyTimeSource : public TinyTimeSource {
 public:
  uint64_t getTimeMs() override { return myClock.unixMs(); }
};
```

Include `TinyNTP.h` to get all of them. The library provides these time sources:

| Class | Header | Description |
|---|---|---|
| `TinyNTPClient` | `TinyNTP/TinyNTPClient.h` | The time from an NTP server in the internet |
| `TinySystemTimeSource` | `TinyNTP/TinySystemTimeSource.h` | The system clock (`gettimeofday()`) |
| `TinyClockTimeSource` | `TinyNTP/TinyClockTimeSource.h` | A software clock that you set with `setTime()` and that keeps running with `millis()`: the building block for RTC, GPS and similar |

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
- Do not call `setTimeOffsetSeconds()` on this client: `getTimeMs()` includes the offset, so the server would serve the shifted time. `setTimeZone()` is fine: it does not change `getTimeMs()`.
- Between two updates the client runs on `millis()` with a correction factor, so the time stays good between the updates. Update about once per hour.
- Use only one kind of upstream server: don't mix servers that smear leap seconds (Google, Meta) with others.

Complete sketch: [ntp-wifi-server](https://github.com/pschatzmann/TinyNTP/blob/main/examples/ntp-wifi-server/ntp-wifi-server.ino).

## System time (ESP32, ESP8266)

The ESP32 and ESP8266 cores have their own SNTP client that sets the system clock. `TinySystemTimeSource` serves this clock, so you don't need a `TinyNTPClient`:

```cpp
#include "TinyNTP.h"

TinyNTPServer<WiFiUDP> server;
TinySystemTimeSource source;

void setup() {
  // ... connect to the network ...
  configTime(0, 0, "pool.ntp.org");  // UTC: offset 0
  server.begin(source);
}
```
- An unset system clock starts at 1970: as long as the time is before 2023-11-14 (or the time that you pass to the constructor), the time is reported as not known and the server does not answer.
- It needs `gettimeofday()`, which is available for example on the ESP32, the ESP8266 and on a computer, but not on AVR boards. `TinyNTP.h` includes `TinySystemTimeSource.h` only if `<sys/time.h>` exists; check the other boards that you use.

## GPS

A GPS receiver is the only source that is independent of the internet. The accuracy depends on how you read it:

- **With a PPS (pulse per second) output**: the pulse marks the start of the second within about a microsecond. Read the date and time from the serial NMEA data for the second and use the pulse interrupt to set the millisecond to 0. This can give the stratum 1 and a time that is good to well below a millisecond (the limit is then the network and `process()` timing).
- **Without PPS**: the serial data arrives some 10 to several 100 ms after the second, and the delay varies with the receiver and the baud rate. Compensate with the age of the data. Use stratum 2 to be on the safe side.

A sketch with the [TinyGPSPlus](https://github.com/mikalhart/TinyGPSPlus) and [Time](https://github.com/PaulStoffregen/Time) libraries that sets a `TinyClockTimeSource` (without PPS; not tested on hardware):

```cpp
#include <TinyGPS++.h>
#include <TimeLib.h>
#include "TinyNTP.h"

TinyGPSPlus gps;
TinyClockTimeSource clockSource;
uint32_t lastFix = 0;

void loop() {
  while (Serial1.available()) {
    if (gps.encode(Serial1.read()) && gps.time.isUpdated() &&
        gps.time.isValid() && gps.date.isValid()) {
      tmElements_t tm;
      tm.Year = gps.date.year() - 1970;
      tm.Month = gps.date.month();
      tm.Day = gps.date.day();
      tm.Hour = gps.time.hour();
      tm.Minute = gps.time.minute();
      tm.Second = gps.time.second();
      // add the time since the data was received
      clockSource.setTimeMs(makeTime(tm) * 1000ULL +
                            gps.time.centisecond() * 10 + gps.time.age());
      lastFix = millis();
    }
  }
  // no fix any more: do not serve a time that slowly drifts away
  if (millis() - lastFix > 60000) clockSource.clear();
  server.process();
}
```
Feed the parser often: the `age()` is only as good as the time between the data and the call of `gps.encode()`. Start the server with `server.begin(clockSource)` and `server.setStratum(2)`.

## RTC (DS3231, DS1307, PCF8523, ...)

A battery buffered RTC chip keeps the time while the device is off. Use a `TinyClockTimeSource` and set it from the RTC. The chips have a resolution of one second, so read the RTC until the second changes: then you know that you are at the start of a second.

```cpp
#include <RTClib.h>
#include "TinyNTP.h"

RTC_DS3231 rtc;                   // the RTC must be set to UTC
TinyClockTimeSource clockSource;

void syncClock() {
  uint32_t sec = rtc.now().unixtime();
  uint32_t start = millis();
  while (rtc.now().unixtime() == sec && millis() - start < 1100) {
  }
  clockSource.setTime(rtc.now().unixtime(), 0);  // start of the second
}
```
Call `syncClock()` at the start and every few minutes, then `server.begin(clockSource)`.

To set the time of such a device from your computer (`tinyntp set`), write the RTC when the time is set. The `setTimeMs()` method of the source is called for this, see [NTP Server](NTP-Server#setting-the-time-over-the-network):

```cpp
class RtcClockSource : public TinyClockTimeSource {
 public:
  bool setTimeMs(uint64_t unixMs) override {
    rtc.adjust(DateTime(static_cast<uint32_t>(unixMs / 1000)));
    return TinyClockTimeSource::setTimeMs(unixMs);
  }
};
RtcClockSource clockSource;
// ...
server.enableTimeSetting("a-long-random-secret");
``` The complete sketch is [ntp-wifi-server-rtc](https://github.com/pschatzmann/TinyNTP/blob/main/examples/ntp-wifi-server-rtc/ntp-wifi-server-rtc.ino) (not tested on hardware).

- Without the wait for the second change, the time is only good to about **one second**: the RTC returns the whole second, but not how far we are in the second.
- `millis()` is not as exact as the RTC, and the correction factor of the `TinyNTPClient` does not apply here: sync regularly.
- A DS3231 is temperature compensated and is accurate to a few seconds per year. The DS1307 and similar chips can be off by minutes per month.
- An RTC is only as good as the time it was set to. Use it as a **fallback** for the time of the internet or the GPS rather than as the only source, and give it a **high stratum** (e.g. 8 to 10) so that clients prefer other servers.

## Combining sources

A time source can use several sources with a fallback, e.g. the NTP client first and the RTC if the network is down:

```cpp
class FallbackTimeSource : public TinyTimeSource {
 public:
  FallbackTimeSource(TinyTimeSource& first, TinyTimeSource& second)
      : _first(first), _second(second) {}
  uint64_t getTimeMs() override {
    uint64_t t = _first.getTimeMs();  // 0 if not known
    return t != 0 ? t : _second.getTimeMs();
  }
 protected:
  TinyTimeSource& _first;
  TinyTimeSource& _second;
};

FallbackTimeSource source(ntp, clockSource);  // NTP first, then the RTC
server.begin(source);
```
Keep in mind that the stratum of the server is a single value. If the source can change, set the stratum to the worst one.

## Checking the result

Check what a client sees with an NTP tool on a computer in the same network:

```bash
sntp <ip of the device>
ntpdate -q <ip of the device>
```
The offset should be small and the same as with a public server. An offset of up to a second is normal for an RTC.
