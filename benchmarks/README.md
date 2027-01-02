# Vampiric Cloud benchmark program

We measure a complete request path and publish its workload, settings and raw observations. Start with the [performance report](https://vampiric.cloud/#performance). The [framework archive](https://github.com/VampiricHQ/vampiric.dev/tree/ef03db86fca3ae4e653245b66965fb62544f2b7b/benchmarks/http) covers minimal HTTP responses over loopback. The earlier [Blood benchmark registry](https://github.com/anomalyco/blood/blob/v0.0.30/bench/README.md), [Blood CRUD fixture](https://github.com/anomalyco/blood/tree/v0.0.30/bench/everyday/todobackend), and [Hemocortex durability experiments](https://github.com/VampiricHQ/hemocortex/tree/main/bench/commits) cover other layers. Results from those runs describe their own conditions.

## Measured locally

The [web study](web/README.md) measures six CPU and memory profiles, load at several concurrency levels, a six-window stability probe and database-backed HTTP requests. The [Hemocortex study](database/README.md) measures database operations and verifies a reopened journal after persistent writes. The website reads the published CSV results at build time. The rest of this document describes the follow-up campaign.

## What to measure

| Profile | RAM | Shared vCPU | Role |
| --- | ---: | ---: | --- |
| Micro | 512 MiB | 1 | Research |
| Starter | 1 GiB | 1 | Proposed hosting |
| Production | 2 GiB | 1 | Proposed hosting |
| Performance | 2 GiB | 2 | Proposed hosting |
| Growth | 4 GiB | 2 | Research |
| Scale | 8 GiB | 4 | Research |

- **HTTP.** Plain text, typed JSON, SSR, authentication, indexed record lookup, filtering, pagination, inserts, updates and a mixed CRUD workflow. Use the same fixtures and response validation per profile.
- **Embedded DB.** Open a read-only published snapshot. Test a small catalog and a larger CMS dataset, including detail views and paginated lists. Exercise the site's render path and measure database work separately.
- **Server backend.** Use 1, 2, 4 and 8 GiB configurations. Measure reads and transactional writes on small and growing datasets with several client counts and a mixed workload. Compare embedded and separate process placements first and repeat on distinct VMs over a private network. Record journal guarantees, sync policy, recovery checks, durable bytes and dataset size.
- **Cross-framework.** Use Rails, Laravel, Fastify, Go, Axum and Vampiric Web for the same application. Apply identical data fixtures, authentication, HTTP contract and durable database operations. Use production builds and document worker counts, library versions, compiler settings, OS, kernel, storage, connection pools, timeouts and cache settings. Measure framework dispatch and complete application workflows as separate experiments.

## Run and report

1. Use private fixtures and authorized infrastructure. Verify response status, body and database state before measuring. Record resource limits, CPU affinity and environment. Warm the server and clients before timing. Measure cold startup with a separate first valid response after a fresh process launches.
2. Test several fixed concurrency levels with at least three repetitions, alternating the run order. Record successful throughput, p50, p95 and p99, non-success responses and timeouts. Report median throughput and the range, including failed runs. Closed-loop clients can understate queueing in real traffic. Repeat important workload points with fixed arrival rates and a documented overload policy.
3. Record sampled CPU and memory (average and peak), database operations per second, and application requests per second as distinct units. Include a sustained run of at least 20 minutes for each shortlisted size to catch memory growth, throttling and stale connections. Report run length, warm-up, storage behavior and sample count.
4. Count throughput per dollar only for a configuration that meets that workload’s latency and error budget. Use full applicable monthly cost, including a separate database where needed. Publish workload, SLO, price date and headroom alongside the number. Propose a sizing tool after real server and database runs pass these checks. Use conservative headroom for peak traffic and flag workloads outside the measured dataset and concurrency ranges.
5. Commit the public fixtures, commands, build pins and results source. Link to the raw data from every chart. Use local runs to check fit and repeatability before moving to DigitalOcean.

## Proposed DigitalOcean rehearsal

Request a cost approval separately before provisioning. Use isolated Toronto Basic shared-CPU Droplets where available, same pinned Ubuntu image, workload revisions and VM types throughout. Use a separate load generator in the same region, private database access and a second traffic test with HTTPS through the Cloud proxy. Write test data only. Repeat placements during different periods to record variation on shared CPU. See [Droplet pricing](https://www.digitalocean.com/pricing/droplets) and [regional availability](https://docs.digitalocean.com/platform/regional-availability/).

One initial run with six web shapes, four database shapes and two 8 GiB load generators for up to three hours each is about **US$1.34 in listed Basic compute** before transfer, volumes or tax. Use included disks for the first run. A proposed **US$5 total cap** allows a retry and incidental traffic. A separate extended campaign with paid volumes, proxies or snapshots needs an updated estimate. Check the regional quote before starting, record resource IDs and deadlines privately, destroy each VM and remove any test volumes or snapshots after the run, and confirm usage in the provider account.

The published proposal and any local constrained runs cannot establish DigitalOcean capacity. Pricing and availability can change before a paid test.
