`tinyntp` is a command line tool for the desktop (Linux, macOS) that is built on the library. It shows the time of an NTP server, can serve the time of your computer and can set the time of a device, e.g. to test a device with a `TinyNTPClient` or to check a device that runs a `TinyNTPServer`. It is also a complete example of the library on a computer: the Arduino API (`EthernetUDP`, `millis()`, `Serial`) comes from the [Arduino emulator](https://github.com/pschatzmann/arduino-emulator). IPv4 only.

## Build

```bash
git clone https://github.com/pschatzmann/TinyNTP.git
cd TinyNTP
cmake -S tools/tinyntp -B build-tinyntp
cmake --build build-tinyntp
./build-tinyntp/tinyntp -h
```
CMake downloads the Arduino emulator from GitHub for this, so you need a network connection the first time. If you build the whole project (`cmake -S . -B build && cmake --build build`), the emulator is downloaded once for the tool, the examples and the tests, and the tool is `build/tools/tinyntp/tinyntp`.
The source is [tools/tinyntp/tinyntp.cpp](https://github.com/pschatzmann/TinyNTP/blob/main/tools/tinyntp/tinyntp.cpp).

## Show the time of an NTP server

```
$ tinyntp 216.239.35.0 -z "CET-1CEST,M3.5.0,M10.5.0/3"
server:        216.239.35.0:123
UTC:           2026-11-01 05:47:20.701
local:         2026-11-01 06:47:20.701 CET
clock offset:  +0.005 s (server - this computer)
```
- The server is a host name or an IPv4 address. The default is `pool.ntp.org`.
- `-z` is a [POSIX TZ string](Time-Zones) and adds the local time, including summer time (`(summer time)` is shown while it is active).
- The clock offset compares the time from the server with the clock of your computer. It includes the network delay, so it is accurate to a few ms at best: it is a quick check, not a replacement for `chrony` or `ntpd`.
- The exit code is 0 on success, 1 if the server did not answer and 2 for wrong options.

## Serve the time of this computer

```
$ tinyntp serve -p 12345 -s 2
serving the time of this computer on UDP port 12345 (stratum 2), stop with ctrl-c
```
- The server answers with the clock of your computer (`TinySystemTimeSource`): make sure that it is synchronized.
- The default port is 123, which needs root. Use `-p` with another port, then query it with `tinyntp <ip of the computer> -p 12345`. Devices with a `TinyNTPClient` can use the port as well (`TinyNTPClient::TinyNTPClient(server, port)`).
- Stop it with ctrl-c: the number of served requests is printed.
- There is no rate limit and no access control: use it in a trusted network only.

## Set the time of a device

```
$ tinyntp set 192.168.1.50 -k a-long-random-secret
device:        192.168.1.50:123
time set:      2026-11-01 05:54:13.495 UTC
round trip:    0.8 ms (half of it is added to the time)
clock offset:  -0.002 s (device - this computer)
```
This sets the time of a device that runs a [`TinyNTPServer`](NTP-Server#setting-the-time-over-the-network) with `enableTimeSetting()`, e.g. a device with an RTC or a GPS. It sends the clock of your computer (corrected by half of the round trip time), so your computer must have the right time.
- The secret is given with `-k` or with the environment variable `TINYNTP_KEY` (the better choice: command line arguments are visible to other users with `ps`).
- The device must be given as address, with `-p` if it doesn't use port 123.
- The exit code is 0 if the time was set, 1 if the device did not answer (or does not allow it), 2 for wrong options and 3 if the device refused the request (wrong secret, or the time source cannot be set).

## Options

| Option | Description |
|---|---|
| `-p <port>` | Port of the server (default: 123) |
| `-t <ms>` | Time to wait for the response (default: 3000) |
| `-z <tz>` | POSIX TZ string to show the local time |
| `-s <stratum>` | `serve`: the stratum that is reported (default: 3) |
| `-k <secret>` | `set`: the shared secret of the device (or `TINYNTP_KEY`) |
| `-v` | Show diagnostic messages |
| `-h` | Show the help |

## How it uses the library

The messages of `set` are the `TinyTimeSetMessage` class of the library, which the device uses as well. The rest of the tool is a small program on top of the Arduino emulator, which provides `EthernetUDP`, `millis()` and `Serial` on the desktop:

```cpp
TinyNTPClient<EthernetUDP> ntp(server, port, timeoutMs);
ntp.setLocalPort(49152 + getpid() % 16000);  // port 123 is used by the system
ntp.setTimeZone(tz);
ntp.begin();
std::tm local = ntp.getLocalTm();
```
Three details of the emulator that a program for the desktop has to know:
- `Serial` writes to `std::cout`. The diagnostic messages of the library and the emulator would end up in the output of the tool, so the tool discards what is written to `std::cout` unless you use `-v`.
- `parsePacket()` does not wait. `serve` sleeps for 1 ms when there is nothing to do, so that it does not use all of the CPU.
- The Arduino API declares `main()` without arguments, so `main()` of the tool is in its own file (`main.cpp`), which does not include the Arduino headers.
