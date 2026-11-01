The library has automatic tests that run on the desktop (Linux, macOS) with CMake and CTest. Most of them need nothing but a C++17 compiler and CMake. The tests that use the [Arduino emulator](https://github.com/pschatzmann/arduino-emulator) (the real UDP classes, the command line tool, the examples) download it from GitHub, and the tool test needs Python 3.

```bash
cmake -S tests -B build-tests
cmake --build build-tests
ctest --test-dir build-tests --output-on-failure
```
The tests take about 40 seconds: most of that time the tool test waits for the 10 second lifetime of a nonce. Without it (`ctest -E test_tool`) they run in about one second. To run only the tests that need nothing but a compiler (without the download), add `-DTINYNTP_EMULATOR_TESTS=OFF`. You can also build the tests with the rest of the project: `cmake -S . -B build -DTINYNTP_BUILD_TESTS=ON`.

## What is tested

| Test | Covers |
|---|---|
| `test_sha256` | SHA-256 and HMAC-SHA256 with the official test vectors (FIPS 180-4, RFC 4231), all padding boundaries, long keys, constant time comparison |
| `test_timezone` | The POSIX TZ parser: valid and invalid strings, all rule types (`M`, `J`, plain day), times beyond 24 hours, southern hemisphere, leap years, years 1970 to 2100, and **1536 expected values of 21 zones** around every DST change from 2025 to 2035. These were calculated with the IANA data of python's `zoneinfo` (`tests/gen_timezone_cases.py`) |
| `test_defines` | All `TZ_*` defines can be parsed, are unique and well formed; the `NTP_IP_*` and `NTP_HOST_*` defines have a valid format |
| `test_timesources` | `TinyClockTimeSource` (also the overflow of `millis()`), `TinySystemTimeSource`, the base class `TinyTimeSource` |
| `test_client` | `TinyNTPClient` against a simulated network and NTP server: both exchanges, the request packets, the correction by half of the network delay, time offset, local time and the switch to summer time, timeouts and late responses, jumps of the server, short responses, the correction factor, the overflow of `millis()`, `end()`, `setServer()`, `setLocalPort()` |
| `test_server` | `TinyNTPServer`: every field of the reply, the answer address, versions 1 to 4, requests that must be ignored, a time that is not known, several requests |
| `test_timesetting` | Setting the time over the network: valid requests, wrong secret, tampering with every byte, replays, the nonce lifetime of 10 s (also at the overflow of `millis()`), times before 2020, sources that cannot be set, junk packets |
| `test_timesetmessage` | The message format and its signature |
| `test_namespace_*` | The namespace: `TinyNTP.h` uses it, also without `ARDUINO`; with `NO_TINY_NTP_NAMESPACE` it does not, your own classes with the same names do not collide, and the plain names do not compile |
| `test_tool` | The command line tool together with a device (both built with the emulator): querying, serving, setting the time, the protocol for setting the time implemented a second time in python (replay, tampering, expiry), and the time zones: lookup by name and city, the table of the tool against the `TZ_*` defines, and the detection of the time zone of the computer with different `TZ` values |
| `test_emulator` | The library with the real Arduino API of the emulator, over real sockets: `WiFiUDP`, `EthernetUDP`, `IPAddress`, host names, a server without time, setting the time. The examples are compiled for the desktop as well |

The tests of the client, the server and the time setting use a simulated environment (`tests/mock.h`): a `millis()` that the test controls and a UDP class that works on packets in memory. They are fast and deterministic, and they can look at every byte and test timeouts and the overflow of `millis()` without waiting.

## Known bugs

A test that is declared with `KNOWN_BUG` instead of `TEST` describes correct behavior that the library does not have yet. It is expected to fail and does not fail the test run; when the bug is fixed, the test reports `XPASS` and must be changed to a normal `TEST`. At the moment there are none.

These problems of `TinyNTPClient` were found by the tests, were first recorded this way and are fixed now. The tests stay as protection against their return:

1. **The clock offset was counted twice** (`update_follows_a_jump_of_the_server`, `update_follows_a_jump_back`, `correction_factor_follows_the_speed_of_millis`). The offset between the client and the server was added to the time of the server, which already is the correct time. It was only visible if the clock of the client was off by 1 second or more at the time of an update: after a jump of the server by 30 s the client was 60 s off, and a `millis()` that runs 1% slow gave a correction factor of 1.02 instead of 1.01. The time is now the transmit time of the server plus half of the network delay (without the time that the server needed).
2. **`millis() == 0` meant "never updated"** (`first_response_when_millis_is_zero`). If the first response arrived while `millis()` was still 0 (a program on a computer or in the emulator that asks for the time at once), the result was twice the correct time. The client has explicit flags now.
3. **32 bit and 64 bit mixed** (`response_can_arrive_later_after_49_days_of_uptime_on_64_bit`, `timeout_and_response_work_across_the_overflow_of_millis`). The timeout was calculated with a `uint32_t`, but `millis()` returns an `unsigned long`, which has 64 bit on a computer: after an uptime of more than 49.7 days the client gave up before the server could answer. The wait now uses 32 bit arithmetic, which is also right across the overflow of `millis()`.
