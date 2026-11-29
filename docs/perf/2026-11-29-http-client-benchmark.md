# HTTP client benchmark, 2026-11-29: the numbers blazehttp must beat

This replaces `spike/httpbench/xlang/` (removed in the same change) as the reference for G0. Those
results came from a setup where the server could be the bottleneck and where clients did different work,
so they are not trusted any more (see "Why the old benchmark is replaced").

**Your task:** beat the winner of every scenario below on speed, p99 latency and CPU per request, while
staying within the winner's memory, and scale on 2 cores. Measure blazehttp in the benchmark repository
at `~/http-bench-bc2c7c`, which already holds every competitor below: add blazehttp there as one more
client and run it with the same runner (see "Running blazehttp in the benchmark repository"). Do not
write clients in other languages (owner decision 2026-11-29). For each winner, research what makes it
fast (see "Leads to research") and try those ideas by the measure-then-keep method
(`docs/perf/journal.md`).

## Method

- **Machine:** Apple M2 Mac, OrbStack Linux VM with 4 CPUs and 8 GB. Not the 8-CPU reference host of
  design §16.1.
- **Server:** nginx 1.30.8, TLS 1.3 with an ECDSA P-256 certificate, keep-alive, access log off.
  1-core cells: server on 3 cores. 2-core cell: server on 2 cores with one worker per core, serving the
  847-byte body from memory.
- **Client:** its own container pinned to 1 core (2 cores in the 2-core cell), sharing the server's
  network namespace, 7 GB memory cap.
- **Work per request:** GET, read the whole body and check its length; the JSON cell parses every field
  into typed values and checks them.
- **Measurement:** closed loop, 2 s warm-up, 10 s measured window; only requests fully inside the window
  count. 5 rounds for the main cells, 3 for the extreme cells, cell order rotated each round; median of
  the rounds. CPU per request comes from the client process's own CPU time.
- **Validity checks:** the run waits until the Mac is under 25% busy and the VM under 10%; a run is
  discarded as BUSY if the load was higher after it, and as SERVER-BOUND if nginx used more than 90% of
  its cores. Before timing, a smoke check confirms the protocol, the connection count (HTTP/2 must use one
  connection) and that a wrong expected length is reported as errors.

## Results: requests per second (median)

"—" = the client does not support that protocol or multi-core.

| Client | HTTP/1.1 | +JSON | HTTPS | HTTP/2 | 1 conn | 256 conn | 1024 conn | 64 KB | 1 MB | 2 cores |
|---|---|---|---|---|---|---|---|---|---|---|
| c-h2o | 287,678 | 246,155 | 228,564 | 165,935 | 29,000 | 292,878 | 275,474 | 97,861 | 9,808 | 680,438 |
| rust-hyper | 266,318 | 170,751 | 255,150 | 201,751 | 29,296 | 239,361 | 196,289 | 150,437 | 4,843 | 637,534 |
| cpp-cnetmod | 258,357 | 142,856 | 240,189 | — | 28,403 | 259,190 | 197,517 | 86,591 | 5,904 | — |
| zig-std | 243,132 | 122,547 | 225,893 | — | 32,416 | 195,830 | 117,765 | 119,106 | 4,757 | server-bound (≥454k) |
| cpp-cinatra | 228,528 | 99,126 | 176,265 | — | 28,603 | 258,669 | 220,557 | 144,302 | 4,170 | 413,322 |
| rust-awc | 213,930 | 129,450 | 184,402 | 197,021 | 29,904 | 204,499 | 166,015 | 73,152 | 9,338 | — |
| rust-hyper-util | 206,902 | 148,718 | 197,328 | 201,377 | 27,101 | 197,417 | 167,402 | 133,339 | 5,511 | 416,276 |
| cpp-beast | 200,094 | 94,882 | 167,625 | — | 27,644 | 232,424 | 198,924 | 89,439 | 7,537 | 466,916 |
| js-bun-fetch | 156,189 | 134,375 | 138,882 | 126,363 | 22,830 | 26,915 | 25,584 | 75,978 | 6,762 | — |
| rust-reqwest | 153,715 | 116,925 | 152,698 | 160,832 | 25,206 | 145,700 | 120,520 | 107,303 | 5,559 | 232,318 |
| rust-wreq | 152,138 | 114,533 | 130,890 | 140,277 | 24,101 | 141,037 | 113,178 | 105,286 | 5,558 | 256,620 |
| rust-cyper | 120,058 | 97,498 | 122,243 | 156,025 | 22,694 | 119,787 | 93,111 | 39,066 | 3,172 | — |
| rust-ureq | 104,946 | 80,841 | 41,803 | — | 25,820 | 77,365 | 52,015 | 48,454 | 5,694 | 256,500 |
| rust-curl | 104,616 | 86,672 | 87,701 | 70,137 | 24,008 | 71,827 | 34,203 | 71,846 | 9,596 | — |
| c-libcurl | 101,080 | 101,691 | 89,594 | 70,431 | 23,314 | 68,020 | 25,603 | 70,628 | 9,702 | 231,142 |
| go-nethttp | 94,898 | 50,034 | 94,211 | 115,524 | 23,524 | 77,643 | 61,779 | 21,129 | 2,821 | 185,334 |
| js-node-undici | 96,948 | 74,155 | 62,267 | 50,402 | 18,119 | 63,716 | 39,364 | 23,678 | 2,123 | — |
| rust-isahc | 61,875 | 58,118 | 57,347 | 52,723 | 18,609 | 49,091 | errors | 31,030 | 4,164 | 65,285 |

## Top 3 per scenario, with latency, CPU and memory

| Scenario | # | Client | rps | p50 ms | p99 ms | CPU µs/req | Memory MB |
|---|---|---|---|---|---|---|---|
| HTTP/1.1 | 1 | c-h2o | 287,678 | 0.095 | 0.250 | 3.48 | 15 |
| | 2 | rust-hyper | 266,318 | 0.182 | 0.263 | 3.75 | 17 |
| | 3 | cpp-cnetmod | 258,357 | 0.072 | 1.246 | 3.86 | 31 |
| HTTP/1.1 + JSON | 1 | c-h2o | 246,155 | 0.108 | 0.299 | 4.06 | 14 |
| | 2 | rust-hyper | 170,751 | 0.291 | 0.375 | 5.86 | 14 |
| | 3 | rust-hyper-util | 148,718 | 0.332 | 0.424 | 6.68 | 13 |
| HTTPS | 1 | rust-hyper | 255,150 | 0.186 | 0.277 | 3.92 | 21 |
| | 2 | cpp-cnetmod | 240,189 | 0.223 | 0.644 | 4.16 | 38 |
| | 3 | c-h2o | 228,564 | 0.114 | 0.299 | 4.37 | 22 |
| HTTP/2 | 1 | rust-hyper | 201,751 | 0.233 | 0.364 | 4.71 | 17 |
| | 2 | rust-hyper-util | 201,377 | 0.236 | 0.383 | 4.79 | 16 |
| | 3 | rust-awc | 197,021 | 0.246 | 0.364 | 4.96 | 17 |
| 1 connection | 1 | zig-std | 32,416 | 0.031 | 0.040 | 9.29 | 10 |
| | 2 | rust-awc | 29,904 | 0.038 | 0.044 | 13.06 | 5 |
| | 3 | rust-hyper | 29,296 | 0.036 | 0.044 | 12.29 | 4 |
| 256 connections | 1 | c-h2o | 292,878 | 0.467 | 1.303 | 3.41 | 17 |
| | 2 | cpp-cnetmod | 259,190 | 0.075 | 6.499 | 3.85 | 44 |
| | 3 | cpp-cinatra | 258,669 | 0.975 | 1.080 | 3.87 | 24 |
| 1024 connections | 1 | c-h2o | 275,474 | 3.280 | 4.023 | 3.62 | 21 |
| | 2 | cpp-cinatra | 220,557 | 4.639 | 5.728 | 4.53 | 35 |
| | 3 | cpp-beast | 198,924 | 5.133 | 5.932 | 5.02 | 35 |
| 64 KB body | 1 | rust-hyper | 150,437 | 0.316 | 0.519 | 6.65 | 20 |
| | 2 | cpp-cinatra | 144,302 | 0.346 | 0.412 | 6.90 | 16 |
| | 3 | rust-hyper-util | 133,339 | 0.371 | 0.499 | 7.48 | 21 |
| 1 MB body | 1 | c-h2o | 9,808 | 6.022 | 7.233 | 101.56 | 58 |
| | 2 | c-libcurl | 9,702 | 5.125 | 5.726 | 103.04 | 62 |
| | 3 | rust-curl | 9,596 | 5.158 | 6.585 | 103.90 | 62 |
| 2 cores | 1 | c-h2o | 680,438 | 0.055 | 0.161 | 2.91 | 56 |
| | 2 | rust-hyper | 637,534 | 0.077 | 0.150 | 3.05 | 31 |
| | 3 | cpp-beast | 466,916 | 0.105 | 0.132 | 4.23 | 26 |

## Targets to beat

In every scenario blazehttp must have more rps than the speed winner, a p99 and CPU per request at or
below the best, and memory at or below the speed winner's. On 2 cores it must also reach at least 1.9×
its own 1-core result.

| Scenario | Speed | p99 | CPU per request | Memory ceiling |
|---|---|---|---|---|
| HTTP/1.1 | 287,678 (c-h2o) | 0.250 ms (c-h2o) | 3.48 µs (c-h2o) | 15 MB |
| HTTP/1.1 + JSON | 246,155 (c-h2o) | 0.299 ms (c-h2o) | 4.06 µs (c-h2o) | 14 MB |
| HTTPS | 255,150 (rust-hyper) | 0.277 ms (rust-hyper) | 3.92 µs (rust-hyper) | 21 MB |
| HTTP/2 | 201,751 (rust-hyper) | 0.364 ms (rust-awc) | 4.12 µs (c-h2o) | 17 MB |
| 1 connection | 32,416 (zig-std) | 0.040 ms (zig-std) | 9.29 µs (zig-std) | 10 MB |
| 256 connections | 292,878 (c-h2o) | 1.080 ms (cpp-cinatra) | 3.41 µs (c-h2o) | 17 MB |
| 1024 connections | 275,474 (c-h2o) | 4.023 ms (c-h2o) | 3.62 µs (c-h2o) | 21 MB |
| 64 KB body | 150,437 (rust-hyper) | 0.412 ms (cpp-cinatra) | 6.65 µs (rust-hyper) | 20 MB |
| 1 MB body | 9,808 (c-h2o) | 5.726 ms (c-libcurl) | 101.56 µs (c-h2o) | 58 MB |
| 2 cores | 680,438 (c-h2o) | 0.132 ms (cpp-beast) | 2.91 µs (c-h2o) | 56 MB |

## Leads to research: what makes each winner fast

These are only what we measured from outside. Research each client yourself (its documentation, design
write-ups, talks, published benchmarks), record each finding in `docs/perf/ideas.md`, and keep an idea
only if it wins in your own measurements.

- **c-h2o** (libh2o client, commit d3e43fc, OpenSSL 3.5.9). Wins plain HTTP/1.1, JSON, 256 and 1024
  connections, 1 MB bodies and 2 cores. Its CPU per request stays flat as connections grow (3.48 → 3.41 → 3.62 µs at
  50/256/1024), while hyper's rises (3.75 → 4.17 → 5.09 µs). On 1 MB bodies it makes many small reads
  (about 1 µs each) into a buffer that stays in cache, and its heap barely grows. Scales 2.37× on 2 cores.
- **rust-hyper** (hyper 1.13.0 `client::conn`, rustls 0.23.46 with aws-lc-rs). Wins HTTPS, HTTP/2 and
  64 KB, and has the most even latency. Weak on 1 MB bodies: its HTTP/1.1 read buffer grows to about
  400 KB, so it makes few large reads (about 53 µs each) into memory that is not in cache, with frequent
  heap growth; fixing the read buffer at 64 KB or reusing a body buffer made it slower, not faster.
  Scales 2.39× on 2 cores.
- **zig-std** (Zig 0.17.1 `std.http.Client`). Wins 1 connection with the lowest CPU per request there
  (9.29 µs against hyper's 12.29). Weak under many connections (360 MB at 1024 connections), and each of
  its requests costs the server more work than other clients' requests.
- **cpp-cinatra** (cinatra 1.0.0, C++20 coroutines). Best p99 at 256 connections and on 64 KB bodies;
  2nd at 1024 connections.
- **cpp-cnetmod** (cnetmod 2.2.4, io_uring). Lowest p50 in several cells but a p99 5–17× higher, so it
  serves some connections much faster than others; study its fairness, not only its speed. Its HTTP/2
  stalls after 78 requests on a connection (flow-control window), so it ran HTTP/1.1 only.
- **cpp-beast** (Boost.Beast 1.92). Best p99 on 2 cores. Its speed depends heavily on read size: with
  reads limited to about 450 bytes it was 8× slower on 1 MB bodies.
- **rust-awc** (awc 3.11.0). Best p99 on HTTP/2 (tie with hyper), close 2nd on 1 connection.
- **libcurl** (8.14.1, the C client and rust-curl). Best p99 on 1 MB bodies (5.73 ms) and close to
  H2O's speed there. A libcurl 8.22 development build (bundled by the `curl-sys` crate) reached 147,734
  requests per second at 50 connections against 106,965 for 8.14.1 in the same Rust client, so
  re-baseline libcurl on its latest release before treating its numbers as final.

## Other findings

- **attohttpc and minreq** do not keep connections alive, so they were left out.
- **Bun's HTTP/2** needs the experimental `protocol: "http2"` option in fetch.
- **libcurl** needs `CURLMOPT_MAXCONNECTS` set to the connection count, or it opens far more connections
  than requested.
- **isahc** turns on a bundled libcurl by default. That build uses `select()` instead of `poll()` (the
  `curl-sys` crate sets an outdated name for the poll option), so it fails at 1024 connections; in a Cargo
  workspace this feature also leaks into any other crate that uses `curl`.
- **H2O's HTTP/2 client** opens one connection per request unless the first request completes before the
  others start.

## Why the old benchmark is replaced

The old setup (`spike/httpbench/xlang/`) used a Go server on 2 CPUs, which design §1-F already found
saturates at about 225k requests per second, below today's fastest clients. Its clients did different
work (the C client scanned for one JSON field instead of parsing), it ran 3 rounds with no idle check,
and it had no HTTPS, HTTP/2 or large-body cells.

## Gaps against G0 (design §16.2)

This benchmark is not yet the G0 gate. Before using it as one:

1. **Work per request:** G0 uses an FNV-1a checksum over the body in cross-language cells; this run
   checked the body length (and parsed JSON in one cell).
2. **Metric:** G0's primary metric is CPU per request at a fixed offered load (open loop); this run
   measured maximum throughput in a closed loop.
3. **Rounds and statistics:** G0 uses 10 rounds with bootstrap 95% confidence intervals; this run used
   5 (3 for extreme cells) and reports min–max.
4. **Server load:** G0 requires server CPU below 60%; here the 2-core cell reached about 81% and HTTPS
   about 54%.
5. **Host:** G0's reference host is 8 CPUs with a server on at least 4; this ran on a 4-CPU VM.
6. **Competitors not built:** cpp-httplib, fasthttp, Netty, Jetty `HttpClient`, `java.net.http` and .NET
   `HttpClient` (owner decision 2026-11-29: blazehttp is compared only with the clients in the benchmark
   repository).
7. **Missing cells:** c = 500, 20 headers and chunked responses.
8. **TLS:** Rust clients here used rustls with aws-lc-rs; G0 asks for `ring` where configurable.
9. **Blocking clients:** G0 labels ureq, cpp-httplib and Zig as thread-per-request with threads = c;
   here ureq ran that way and Zig ran its `Io.Threaded` model with one task per connection.

## Running blazehttp in the benchmark repository

The repository is at `~/http-bench-bc2c7c`. Its client contract is `docs/contract.md`; its plan and every
ruling made during these runs are in `docs/plans/2026-11-29-http-client-bench.md`.

1. **Add the client.** Create a container that reads the `BENCH_*` environment variables (`BENCH_PROTO`,
   `BENCH_WORKLOAD`, `BENCH_PATH`, `BENCH_EXPECTED_BYTES`, `BENCH_CONCURRENCY`, `BENCH_THREADS`,
   `BENCH_WARMUP_S`, `BENCH_DURATION_S`, `BENCH_CA`), runs the closed loop, and prints one JSON line with
   requests, errors, rps, p50/p99, CPU time and peak memory; exit code 2 means "unsupported". Register it
   with a `bench-client.json` manifest like the existing clients.
2. **Build and smoke-check:** `python3 -m runner.bench build --client <id>` and
   `python3 -m runner.bench smoke --client <id>`.
3. **Run on an idle host:** `python3 -m runner.bench run --client <id>` (all cells), or one part with
   `--part main|concurrency|payload|threads`.
4. **Compare:** `python3 -m runner.bench report results/*.jsonl`.

The numbers in this document compare directly only on the same host (the M2 Mac's OrbStack VM with
4 CPUs). On any other host, rerun the scenario winners in the same session as blazehttp and compare
with those.
