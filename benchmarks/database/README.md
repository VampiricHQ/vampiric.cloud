# Hemocortex database benchmark

On **2027-01-01, 21:24–21:25 EST** (2027-01-02, 02:24–02:25 UTC), a Blood client ran the same queries against a local embedded journal and a separate Hemocortex server on IPv4 loopback. The [352 measured rounds](results.csv) cover 552,960 operations with zero observed errors. All 16 databases passed the reopen audit. These are local database operations per second. An HTTP request can include multiple database operations, application logic, rendering and network time. Use the [web benchmark](../web/) to investigate request throughput.

## Selected results

One client, 1 GiB memory limit. Each cell shows the median round throughput in ops/s, followed by the minimum and maximum in parentheses. Throughput is rounded to the nearest whole operation here.

| Starting posts | Operation | Embedded | Server |
| ---: | --- | ---: | ---: |
| 1,024 | Indexed lookup | 2,469,286 (1,795,025–2,492,817) | 68,686 (67,913–70,532) |
| 1,024 | Filtered page | 55,328 (44,558–55,639) | 24,692 (22,817–26,780) |
| 16,384 | Indexed lookup | 1,160,449 (1,088,470–1,248,395) | 62,720 (61,683–62,847) |
| 16,384 | Filtered page | 2,582 (2,431–2,615) | 2,217 (2,042–2,287) |
| 16,384 | Insert | 709 (635–767) | 682 (649–712) |
| 16,384 | Update | 707 (375–916) | 747 (729–769) |
| 16,384 | Mixed transaction | 941 (650–965) | 718 (690–739) |

With 16,384 posts and the same 1 GiB limit, four simultaneous server readers completed a median **105,172 lookups/s** in aggregate (103,089–109,411). Median round p95 latency rose from 20.93 µs with one client to 66.51 µs with four. Aggregate throughput and the wait for an individual result answer different questions.

The four-reader medians at 2, 4 and 8 GiB were 103,559, 108,490 and 107,763 lookups/s. Both datasets fit comfortably inside 1 GiB. Local variations across these short runs cannot establish a RAM scaling curve, paid-host capacity, pricing, latency targets or sustained throughput. The fixed workload order can affect cache and write results. A mixed transaction happened to complete faster than some individual write tests. Compare the ranges before drawing conclusions. The filtered page showed a larger slowdown with more rows than the indexed lookup.

## Workload and measurement

The [manifest](package.blood) and [lockfile](package.lock) pin [Hemocortex 92b16fa](https://github.com/VampiricHQ/hemocortex/tree/92b16fa5a6c33ba66c06e47a98cea06ddc134889). The [upstream single-client study](https://github.com/VampiricHQ/hemocortex/tree/92b16fa5a6c33ba66c06e47a98cea06ddc134889/bench/preview) inspired the deterministic key walk and restart checks. Different datasets, timing boundaries and concurrency prevent a direct comparison with that study.

- **Environment.** AMD Ryzen AI 9 HX 370, performance governor, Linux 7.3.8-4-omarchy x86_64, Btrfs, Blood 0.0.30 release build. The driver, server and all clients shared logical CPUs 8 and 9 on different physical cores. A systemd user scope limited their combined memory to 1, 2, 4 or 8 GiB and disabled swap for that scope. Other processes shared the machine. Each profile ran once in ascending order.
- **Data.** Fresh, fictional posts with an integer primary key, one of 16 sections, title, short text body and revision. A secondary index covers section and ID. A separate edit table begins empty. The [workload](workload.blood) seeds 128 posts per batch outside the timer and uses a deterministic stride of 431. It runs the small catalogue first, then the larger CMS dataset. For each size it runs embedded before server.
- **Access.** Embedded uses the engine directly in the driver. The [server](main.blood) runs the same binary in a child process serving a fresh journal on an ephemeral loopback port. The client checks the reported server PID and keeps a connection open. There is no public network, HTTP, TLS, authentication or connection establishment in the timed operations. The loopback listener assumes a trusted, isolated machine. Never forward it or use customer data.
- **Durability.** Both modes keep the engine's [default version 2 commit protocol](https://github.com/VampiricHQ/hemocortex/blob/92b16fa5a6c33ba66c06e47a98cea06ddc134889/spec/format.md). The engine syncs the journal, renames the commit marker and syncs its directory before acknowledging. The write tests use the same SQL in both modes. They measure local commits with no backup, replication or remote storage in the timing. Benchmark writes exercise the underlying engine. In a managed embedded deployment, changes are for the publisher and readers consume a published copy.
- **Verification.** The driver checks returned IDs, sections, titles, ordering, row counts and write acknowledgements. After each run it closes the embedded provider or stops the server cleanly, reopens the file locally and checks every expected edit, affected revision and total. The 544 edit rows include warmups. Any unexpected result, error or missing overlap aborts the profile and withholds its CSV. No requests are retried. A zero error count describes only completed runs. This verifies persistence across a clean reopen. It does not exercise power loss or recovery from corruption.

| Operation | Work per operation | Warmup | Per measured round |
| --- | --- | ---: | ---: |
| `lookup` | Get ID, section and title by primary key | 1,024 | 4,096 |
| `page` | Filter one section from a changing inclusive ID cursor, order by ID and return 12 titles with their IDs and sections | 64 | 256 |
| `insert` | Autocommit one new edit row | 16 | 64 |
| `update` | Autocommit one post revision increment | 16 | 64 |
| `mixed` | In one write transaction, read a revision, update the post and insert an edit | 16 | 64 |
| `lookup`, four server clients | Same primary key read, with four independent processes | 256 per client | 2,048 per client |

Each workload has four measured rounds. The single-client path warms up once before the rounds. For each concurrent round [four fresh readers](readers.blood) independently warm up, announce readiness and wait for a release byte. All four measured windows must overlap. Only server lookups have this concurrency measurement. Write contention and concurrent embedded readers remain unmeasured.

The CSV gives the configured memory limit, mode, row count, active clients, operation, round, successes, errors, elapsed nanoseconds, integer ops/s and p50, p95 and p99 nanoseconds. For one client, the elapsed interval includes the entire loop with parameter selection, typed decoding, validation, monotonic clock reads and sample collection. Latency times one validated operation. Four-client timing runs from the earliest measured start to the last completion, pooling all 8,192 individual latencies. It excludes child startup, barrier preparation and result transfer. Throughput is the integer part of `ops × 1,000,000,000 / elapsed_ns`. Percentiles use nearest rank. For each displayed median, sort the four round values and average the middle two. A p99 from 64 writes is the maximum of that round.

## Reproduce from a fresh checkout

Use a trusted Linux machine with Blood 0.0.30 and its native release toolchain. The first build needs access to the pinned public dependencies. Use the nested database workspace directly. The controlled profiles also need systemd user scopes, cgroup v2 memory limits and two eligible logical CPUs. Choose an empty private scratch directory on the filesystem being measured. The commands below run in Bash from the repository root.

```sh
set -euo pipefail
umask 077
cd benchmarks/database
export BLOOD_TOOLCHAIN=0.0.30 BLOOD_JOBS=2
work=$(mktemp -d /var/tmp/hc-benchmark.XXXXXXXX)
export TMPDIR="$work"
blood pkg fetch --frozen
blood check --frozen
blood lint
blood test
blood test --engine native
blood build --release --frozen cloud_database_bench.main -o "$work/database"
mkdir "$work"/m{1,2,4,8}
systemd-run --user -q --scope -p MemoryMax=1G -p MemorySwapMax=0 taskset -c 8,9 "$work/database" run "$work/m1" 1 > "$work/m1.csv"
systemd-run --user -q --scope -p MemoryMax=2G -p MemorySwapMax=0 taskset -c 8,9 "$work/database" run "$work/m2" 2 > "$work/m2.csv"
systemd-run --user -q --scope -p MemoryMax=4G -p MemorySwapMax=0 taskset -c 8,9 "$work/database" run "$work/m4" 4 > "$work/m4.csv"
systemd-run --user -q --scope -p MemoryMax=8G -p MemorySwapMax=0 taskset -c 8,9 "$work/database" run "$work/m8" 8 > "$work/m8.csv"
cat "$work/m1.csv" > "$work/results.csv"
tail -q -n +2 "$work"/m{2,4,8}.csv >> "$work/results.csv"
wc -l "$work/results.csv"
```

The output should have 353 lines, including the header. To run an unrestricted smoke test instead, create a separate directory with `mkdir "$work/smoke"` and run `"$work/database" run "$work/smoke" local`. Every run requires new file paths. The final argument labels the CSV. Only the external scope and affinity commands enforce limits. Record any different CPU selection, storage or execution limits with new results. Keep generated journals, their head directories and the binary out of Git. Delete only your temporary work directory after reviewing the output.
