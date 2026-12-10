# Custom Parallel CLI Downloader

**Video demo:** [Watch on YouTube](https://youtu.be/0tE4GU1ttV0)

A multithreaded HTTP/HTTPS command-line downloader written in C with POSIX sockets, OpenSSL, POSIX threads and low-level file I/O.

**Status:** Functional prototype — actively developing.

I built this project to understand the mechanisms behind file downloads without relying on high-level downloading libraries such as libcurl. The implementation handles URL parsing, HTTP requests and responses, TLS connections, parallel byte-range transfers, and positional file writes.

## Features

- HTTP and HTTPS support.
- Custom URL parsing and validation, including default and explicit ports.
- DNS resolution with `getaddrinfo()`.
- Manually constructed HTTP/1.1 HEAD and GET requests.
- Server metadata parsing, including status code, `Content-Length`, `Accept-Ranges` and `Location`.
- Parallel byte-range downloads with a dynamically selected worker count, capped at 8.
- Independent TCP connections and TLS sessions for workers.
- Response validation using `206 Partial Content`, `Content-Length` and `Content-Range`.
- Output-file preparation with `fallocate()` and an `ftruncate()` fallback.
- Positional writes with `pwrite()`.
- Handling of partial socket/TLS writes, partial file writes and interrupted system calls.
- Worker result tracking and thread joining.

## How it works

1. **Parse the URL.** Extract the protocol, hostname, port, path and output filename, then validate the result.
2. **Probe the server.** Resolve the hostname, connect, and send an HTTP HEAD request. The response provides the status, file size, advertised range support and any redirect destination.
3. **Choose and divide the work.** The worker-selection algorithm uses the file size, measured response time and bandwidth limit supplied on the command line. It selects up to 8 workers and assigns each a non-overlapping byte interval represented internally as `[start_offset, end_offset)`.
4. **Download each range.** Every worker opens its own TCP connection and, for HTTPS, its own TLS session. It sends a GET request with a `Range` header and checks that the server returns the expected partial response and range.
5. **Write the output.** The destination file is prepared for the expected size. Workers use `pwrite()` to write at their assigned offsets. Because `pwrite()` does not change the shared file descriptor's current position, workers can write to separate regions without coordinating a shared file offset.
6. **Collect results.** The main thread joins the workers and checks their result statuses. A failed worker is reported rather than treating an incomplete download as successful.

The worker limit is a design choice. Each worker creates another connection and, for HTTPS, another TLS session. More workers can add connection and handshake overhead or encounter server-side limits, so increasing the worker count does not necessarily improve throughput.

## Requirements

- Linux or WSL with a POSIX-compatible environment.
- GCC and GNU Make.
- OpenSSL development headers and libraries.
- POSIX threads.

On Ubuntu or WSL, install the required packages with:

```bash
sudo apt update
sudo apt install build-essential libssl-dev
```

## Build

Run `make` from the project directory:

```bash
make
```

This uses the included `Makefile` to build the `downloader` executable.

## Usage

```bash
./downloader <URL> <MAX_BANDWIDTH_Mbps>
```

Example:

```bash
./downloader "https://assets.mixkit.co/videos/41576/41576-1080.mp4" 40
```

The second argument is the maximum network bandwidth, in megabits per second, supplied to the worker-selection algorithm. It is an input to the algorithm, not a guarantee of the achieved download speed.

Quote URLs containing shell-sensitive characters such as parentheses or ampersands. URL paths should use valid percent-encoding where appropriate.

## Implementation

| Area | Technology or interface |
|---|---|
| Language and compiler | C, GCC |
| Networking | POSIX sockets (`send()`, `recv()`) |
| DNS | `getaddrinfo()` |
| Application protocol | HTTP/1.1 |
| Secure transport | OpenSSL (`SSL_read()`, `SSL_write()`) |
| Concurrency | POSIX threads (`pthread`) |
| Memory management | `malloc()`, `realloc()`, `free()` |
| File operations | `open()`, `fallocate()`, `ftruncate()`, `pwrite()` |

## Testing

Testing has included HTTP and HTTPS endpoints, binary and video files, different file sizes and worker counts, and concurrent HTTPS downloads over Wi-Fi and mobile 5G connections.

The current test runs have also included:

- A warning-enabled GCC build using `-Wall -Wextra -Wpedantic -Wshadow -Wformat=2` with no compiler warnings.
- Valgrind runs reporting 0 bytes definitely, indirectly or possibly lost. A small amount of memory remained reachable at process exit.
- AddressSanitizer and UndefinedBehaviorSanitizer runs, including an 8-worker HTTPS download, with no diagnostics in the tested runs.
- A ThreadSanitizer run with 8 workers and no race diagnostics in that run.

These results describe the tested executions; they do not prove that every input or execution path is free of defects.

For file-integrity checks, compare the downloaded file with a reference using SHA-256:

```bash
sha256sum downloaded_file reference_file
```

Matching hashes indicate that the file contents are identical.

## Current limitations and planned work

- **No sequential fallback:** the current download path requires the server to advertise byte-range support. If it does not, the program reports that ranged downloading is unavailable and stops.
- **No automatic redirects:** the program displays the `Location` header and asks the user to rerun it with the new URL.
- **No resume support:** interrupted downloads cannot continue from previously completed ranges; no persistent download-state file is maintained.
- **No worker retries or range reassignment:** failed ranges are reported but are not retried or assigned to another worker.
- **IPv6 is not yet supported:** IPv6 support is a planned improvement.
- **Further work:** improve timeout and connection-failure handling, benchmark performance more systematically, and refine the worker-selection algorithm.
