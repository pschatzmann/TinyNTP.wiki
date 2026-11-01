The library has automatic tests that run on the desktop (Linux, macOS) with CMake and CTest. They need a C++17 compiler, CMake and (for the tool test) Python 3. There are no other dependencies.

```bash
cmake -S tests -B build-tests
cmake --build build-tests
ctest --test-dir build-tests --output-on-failure
```
The tests take about 40 seconds: most of that time the tool test waits for the 10 second lifetime of a nonce. Without it (`ctest -E test_tool`) they run in about one second. To also run the tests with the real Arduino API of the [Arduino emulator](https://github.com/pschatzmann/arduino-emulator) (it is downloaded from GitHub), add `-DTINYNTP_EMULATOR_TESTS=ON`.

## What is tested

| Test | Covers |
|---|---|
| `test_sha256` | SHA-256 and HMAC-SHA256 with the official test vectors (FIPS 180-4, RFC 4231), all padding boundaries, long keys, constant time comparison |
| `test_timezone` | The POSIX TZ parser: valid and invalid strings, all rule types (`M`, `J`, plain day), times beyond 24 hours, southern hemisphere, leap years, years 1970 to 2100, and **1536 expected values of 21 zones** around every DST change from 2025 to 2035. These were calculated with the IANA data of python's `zoneinfo` (`tests/gen_timezone_cases.py`) |
| `test_defines` | All `TZ_*` defines can be parsed, are unique and well formed; the `NTP_IP_*` and `NTP_HOST_*` defines have a valid format |
| `test_timesources` | `TinyClockTimeSource` (also the overflow of `millis()`), `TinySystemTimeSource`, the base class `TinyTimeSource` |
| `test_client` | `TinyNTPClient` against a simulated network and NTP server: both exchanges, the request packets, time offset, local time and the switch to summer time, timeouts, short responses, the correction factor, `end()`, `setServer()`, `setLocalPort()` |
| `test_server` | `TinyNTPServer`: every field of the reply, the answer address, versions 1 to 4, requests that must be ignored, a time that is not known, several requests |
| `test_timesetting` | Setting the time over the network: valid requests, wrong secret, tampering with every byte, replays, the nonce lifetime of 10 s (also at the overflow of `millis()`), times before 2020, sources that cannot be set, junk packets |
| `test_timesetmessage` | The message format and its signature |
| `test_loopback` | Client and server over real sockets on the loopback interface |
| `test_namespace_*` | The namespace: automatic with `ARDUINO`, no collisions with your own classes without it, and an error if the namespace is needed but not used |
| `test_tool` | The command line tool together with a device, and the protocol for setting the time implemented a second time in python (replay, tampering, expiry) |
| `test_emulator` | (optional) The library with the real Arduino API of the emulator: `WiFiUDP`, `EthernetUDP`, `IPAddress` |

The tests of the client, the server and the time setting use a simulated environment (`tests/mock.h`): a `millis()` that the test controls and a UDP class that works on packets in memory. They are fast and deterministic, and they can look at every byte and test timeouts and the overflow of `millis()` without waiting.

## Known bugs

A test with `KNOWN_BUG` describes correct behavior that the library does not have yet. It is expected to fail and does not fail the test run; when the bug is fixed, the test reports `XPASS` and must be changed to a normal `TEST`. At the moment there are four tests for three problems, all in `TinyNTPClient::ntpExchange()`:

1. **The clock offset is counted twice** (`update_follows_a_jump_of_the_server`, `correction_factor_follows_the_speed_of_millis`). `newNtpTime = transmit - epoch + offset` adds the offset between the client and the server to the time of the server, which already is the correct time. This is only visible if the clock of the client is off by 1 second or more at the time of an update: after a jump of the server by 30 s the client is 60 s off, and a `millis()` that runs 1% slow gives a correction factor of 1.02 instead of 1.01.
2. **`millis() == 0` means "never updated"** (`first_response_when_millis_is_zero`). If the first response arrives while `millis()` is still 0 (a program on a computer or in the emulator that asks for the time at once), the second exchange sends the year 1900 as its own time and the result is twice the correct time. On a board this is practically impossible, because connecting to the network takes seconds.
3. **32 bit and 64 bit mixed** (`response_can_arrive_later_after_49_days_of_uptime_on_64_bit`). `timeout_ms` is a `uint32_t`, but `millis()` returns an `unsigned long`, which has 64 bit on a computer. After an uptime of more than 49.7 days the client gives up before the server could answer.
