# Vampiric Web on Linux resource limits

This standalone Blood workspace measures local HTTP/1.1 responses from Vampiric Web. It includes a separate embedded Hemocortex workload. Everything runs on IPv4 loopback with fictional data. The numbers describe one shared development machine with CPU affinity and memory ceilings. DigitalOcean performance, Internet latency, production capacity and customer SLAs remain unmeasured.

[Summary CSV](results/summary.csv) · [HTTP server](server/main.blood) · [Database server](server/database.blood) · [Driver](driver/main.blood) · [Validation](driver/method.blood) · [Report](driver/report.blood)

## Reproduce

Use Linux x86-64, systemd with user scopes and cgroup v2 memory accounting, logical CPUs 2 through 7, Git, GNU tar, taskset, Blood 0.0.30 and oha 1.17.0. The benchmark is separate from the parent SSG site. Run from `benchmarks/web` in a clean checkout.

The Web project has its workspace under `framework/`. Stage only the pinned [Vampiric Web runtime sources](https://github.com/VampiricHQ/web/tree/7bb7b84310f59a26365c8b1b8e6678d6f0c9f2a0/framework) alongside the included production package descriptors. These match the upstream descriptors with the workspace test dependencies omitted. The pinned [Hemocortex engine](https://github.com/VampiricHQ/hemocortex/tree/92b16fa5a6c33ba66c06e47a98cea06ddc134889/engine) and Blood libraries resolve through [package.lock](package.lock).

```sh
set -euo pipefail
export BLOOD_TOOLCHAIN=0.0.30
blood --version
oha --version
mkdir -p tmp
git init --quiet tmp/web
rev=7bb7b84310f59a26365c8b1b8e6678d6f0c9f2a0
git -C tmp/web fetch -q --depth=1 https://github.com/VampiricHQ/web.git "$rev"
git -C tmp/web archive "$rev" framework/server framework/web |
  tar -xf - --wildcards --exclude='*/package.blood' --exclude='*_tests.blood' 'framework/*/*.blood'
blood check --frozen
blood lint
blood test --frozen
blood build --frozen --release web_fixture.main -o tmp/fixture
blood build --frozen --release web_fixture.db.main -o tmp/database
blood build --frozen --release web_driver.main -o tmp/driver
tmp/driver --mode report > tmp/summary.csv
cmp results/summary.csv tmp/summary.csv
tmp/driver --mode smoke
```

The report compares the archived CSV and JSON files, checks counts and response metrics and computes a median for each metric separately. Smoke runs one short JSON and HTML pair. For all four measurement series run the following commands in order. Reserve the listed CPUs for the server and load generator during timing. A full run takes approximately seven minutes.

```sh
tmp/driver --mode profiles
tmp/driver --mode sweep
tmp/driver --mode stable
tmp/driver --mode database
```

Each mode writes validated `observations.csv`, `observations.json` and individual oha outputs including warmups under `tmp/runs/<mode>/`. Rerunning a mode replaces the output in its scratch directory. A run is complete only when the command exits successfully and prints its final JSON success message. A failed server, readiness mismatch, wrong response, client error, timeout, unexpected status code or failed commit-count check stops the run. Preserve the raw files for diagnosing any failures. The published archive contains one record per measured sample, excluding warmups.

## January 1, 2027 local observations

All 108 timed samples passed with zero reported errors or timeouts. The first table shows median requests per second over three fresh processes per profile with 32 concurrent HTTP/1.1 keep-alive connections.

| Memory ceiling | Logical CPUs | JSON | Rendered HTML |
| --- | ---: | ---: | ---: |
| 512 MiB | 1 | 200,028 | 156,491 |
| 1 GiB | 1 | 181,726 | 160,630 |
| 2 GiB | 1 | 175,336 | 170,146 |
| 2 GiB | 2 | 227,997 | 237,072 |
| 4 GiB | 2 | 230,420 | 246,646 |
| 8 GiB | 4 | 279,532 | 271,021 |

These small responses use little memory. Run-to-run variation is substantial, especially when comparing profiles with equal CPU counts. The data does not establish a RAM scaling curve.

| Series | Design | Per-sample observations |
| --- | --- | --- |
| Profiles | All six configurations, JSON and SSR at 32 connections. The driver rotates profile order and reverses endpoint order in round two. | [CSV](results/profiles.csv) · [JSON](results/profiles.json) |
| Sweep | Two CPUs and 2 GiB. Text, JSON, SSR and an authenticated JSON endpoint at 1, 8, 32 and 128 connections. Three rounds. | [CSV](results/sweep.csv) · [JSON](results/sweep.json) |
| Stability | Two CPUs and 2 GiB. Six successive 10-second JSON windows on one process at 32 connections with brief checks between windows. The round column is the window number. | [CSV](results/stable.csv) · [JSON](results/stable.json) |
| Database | Two CPUs and 2 GiB with **one** HTTP reactor and an embedded Hemocortex journal. Read and transactional write endpoints at 1, 8 and 32 connections. Three fresh processes. | [CSV](results/database.csv) · [JSON](results/database.json) |

The stability run recorded 14,351,924 successful responses over six timed windows, ranging from 212,760 to 253,128 requests/s. End-of-window RSS went from 4,096 to 4,116 KiB. One minute cannot establish long-term stability.

## Response contracts

| Endpoint | Bytes | Work per HTTP request |
| --- | ---: | --- |
| GET /text | 13 | Plaintext greeting. |
| GET /json | 27 | Serialize a greeting through the JSON response helper. |
| GET /ssr | 144 | Render a small HTML template with escaping. |
| GET /auth | 22 | Parse a Vampiric session cookie, check its digest against a single public synthetic identity, then serialize the profile. |
| GET /full | 144 | Verify the same session, query a visible note for its owner, then render escaped HTML. The tiny seeded dataset includes a draft and another owner's note. |
| POST /crud | 9 | Verify the fixture session and custom write marker, insert a note, read it, update and delete it, then advance a revision counter in the same committed transaction. |

The driver checks exact body and response type before and after each window, compares aggregate payload bytes with successful response counts, and tests anonymous denial. Timed requests use the public test session directly. Login, production identity services and session rotation are outside this fixture.

At 32 connections the database series measured a median **125,506 reads/s** with a median p95 of 0.429 ms and **859 transaction requests/s** with a median p95 of 42.865 ms. Every successful write advances the revision once. The driver checks the committed count before and after every warmup and timed window, accounting for two extra validation writes. This measures in-process commit acknowledgement and visibility. Crash durability, storage failure, backups, networked databases and replication require separate experiments. The server removes each disposable journal after shutdown.

## Machine and method

- Runs took place between 02:23 and 02:32 UTC on January 2, 2027, the evening of January 1 in Toronto. The host ran Linux 7.3.8-4-omarchy x86-64 and systemd 262.2 on an AMD Ryzen AI 9 HX 370 with 12 cores, 24 logical CPUs and 82,121,208 KiB of reported RAM. Background development activity continued on the same machine.
- Blood 0.0.30 build b47e811c compiled release executables. The [framework HTTP probe](https://github.com/VampiricHQ/web/tree/7bb7b84310f59a26365c8b1b8e6678d6f0c9f2a0/framework/probes/http_bench) and [earlier benchmark harness](https://github.com/VampiricHQ/vampiric.dev/tree/main/benchmarks/http) informed this method. This series has its own workload, CPU placement and response contracts.
- The driver launches the server under a fresh systemd user scope with MemoryMax set to the profile ceiling and MemorySwapMax set to zero. It checks both limits, executable identity, CPU affinity and readiness. It checks for OOM kills before a graceful stop. Each HTTP profile runs one reactor per assigned logical CPU using CPU 2, CPUs 2–3 or CPUs 2–5. The load generator runs outside the server scope on CPUs 6–7 with two threads.
- Each sample has one second of warmup followed by two seconds of timing, except for the single warmup before the six stability windows. oha uses closed-loop HTTP/1.1, a one-second connect timeout, a three-second request timeout and waits for in-flight requests at the deadline. Results include the actual measured duration. The two-thread client can limit observed throughput.
- Per-sample p50, p95 and p99 are oha latency values in milliseconds. Summary percentiles are medians of those values across rounds. They are not pooled request percentiles. `cpu_pct` is the server cgroup CPU-time delta divided by wall time around the client command, with 100% equal to one logical CPU. `rss_kib` is server RSS after the window and `peak_kib` is the process high-water mark so far. `cold_ms` includes scope creation and startup through readiness and repeats on rows from the same fresh process. OS caches were left warm.
- The small loopback workload excludes TLS, public routing, CDN behavior, network distance, realistic data volume, mixed workloads, VM contention and billed infrastructure. Compare within a series before comparing separate runs.

The [MIT license](LICENSE) applies only to the new benchmark code in this directory. Vampiric Web and Hemocortex retain their own upstream licenses.
