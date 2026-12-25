# iam — invocation-time benchmarks

> Login-path tool. Every shell session pays this cost; the M5 gate is
> **cold-start < 10 ms** on the reference host. Methodology, four-point
> trend (v0.3.0 / M3 / v0.5.0 / v0.9.0), and the M5 verdict live here.

## Reference host

`archaemenid` — the maintainer's daily-driver laptop.

| Field          | Value                                       |
| -------------- | ------------------------------------------- |
| CPU            | AMD Ryzen 7 5800H with Radeon Graphics (8c/16t) |
| Memory         | 59 GiB                                      |
| Kernel         | Linux 7.0.5-arch1-1                         |
| Distro         | Arch Linux                                  |
| GPU            | AMD Radeon integrated (PCI 0x1002:0x1638)   |
| Toolchain      | cyrius 6.0.1                                |

All numbers below are from this host. A different machine will produce
different absolute timings; the contract is the **shape** of the cost
(probe-dominated, single-digit ms) and the **gate** (< 10 ms cold).

## Methodology

`iam` is invoked per-login, so the benchmark we care about is
**end-to-end process invocation time**, not in-process micro-bench.
That rules out the `lib/bench.cyr` framework (which measures
in-process work and excludes process startup).

The measurement is a shell loop over N separate `execve` invocations,
total wall time captured via `date +%s%N`, divided by N:

```sh
N=500
START=$(date +%s%N)
for i in $(seq 1 $N); do ./build/iam > /dev/null; done
END=$(date +%s%N)
echo "$(( (END - START) / N / 1000 )) us/invocation"
```

Three trials per build to surface jitter. Output redirected to
`/dev/null` so terminal-render cost isn't counted (we want the
program's cost, not the terminal's). Stdout `(unknown)` fallbacks
suppressed via TTY-equivalence — the work done is identical with or
without a TTY (ADR 0001 §5, carried over by ADR 0002).

**Why not `lib/bench.cyr`**: the bench library is the right tool for
in-process hot loops where `clock_gettime` overhead matters. Here the
unit of work *is* the process — fork-exec, dynamic relocation (none —
we're statically linked), page-in, run, exit. Measuring inside the
process would miss the very costs that gate the M5 < 10 ms target.

**Why batch then divide**: a single-shot `date +%s%N` around one
invocation captures ~50–500 us of shell jitter on top of the
sub-ms program work; that's the wrong order of magnitude for a
tool whose cold-start budget is single-digit milliseconds. Batching
500 invocations amortizes the jitter into noise.

## Four-point trend

Four milestone builds along the v0.1 → v0.9 line, same host, same
methodology, same N=500. Numbers are the median of three trials.

| Build                 | Per-invocation | Lines emitted | Notes                                          |
| --------------------- | --------------:| -------------:| ---------------------------------------------- |
| v0.3.0 (M1+M2)        |     **555 us** |             6 | CPU/Memory/Kernel/Host/Distro/Uptime, per-line write(2) |
| v0.4.0-eq (M3, 9df0859) |   **1514 us** |             7 | + GPU line, per-line write(2)                  |
| v0.5.0 (M4)           |    **1511 us** |             7 | + render-into-buffer, single write(2)          |
| v0.9.0 (M6 RC)        |    **1510 us** |             7 | + ADR 0002 reorder, + F-001 sanitizer (`iam_copy_value` per-byte filter on value-column bytes) |

**Verdict**: well under the 10 ms M5 gate at every measured point. The
budget is comfortable — `iam` adds about a millisecond and a half to
shell login.

### What the trend says

1. **GPU detection dominates** (M2 → M3 jump). Going from 6 lines to
   7 lines tripled per-invocation cost from ~555 us to ~1.5 ms. The
   probe (`mihi_gpu_count` + `mihi_gpu_name`) reads PCI config space
   and matches against an in-binary device table — the actual *line*
   in the output is cheap; the *probe* behind it is the M3 budget
   we paid for the GPU label.
2. **The M4 single-flush refactor didn't move the needle.** Going
   from ~14 `write(2)` syscalls to 1 saved syscall overhead but at
   this scale the writes weren't the bottleneck — the probe work
   was. The refactor is still right (testability + ADR-contract
   observability, see CHANGELOG v0.5.0), but the perf win was
   nominal, not load-bearing. Recording this honestly so future
   maintainers don't assume the refactor was speed-motivated.
3. **The trend is flat between M3, M4, and v0.9.0** — all three runs
   land in the 1490–1545 us range. That's the noise floor for this
   methodology on this host. If a future change shifts the median
   outside that band, that's a real signal worth investigating.
4. **F-001 sanitizer is free at this scale.** Adding `iam_copy_value`
   (per-byte `< 0x20 → '?'` filter on value-column bytes through
   `iam_render`, `iam_render_buf`, `iam_render_kernel`) costs one
   comparison + one possible store-overwrite per value byte.
   Real-world value lengths are ~10-50 bytes per line; the total
   added work is ~250 bytes of comparisons per invocation against
   a ~1500 µs probe budget. The median didn't move — landed
   identical to v0.5.0's 1511 µs within the noise band. F-001
   mitigation pays nothing measurable on the login hot-path.

### Implications for future cuts

- Adding more probes is the dominant cost lever. The output-shape
  contract is frozen at v1.0 (ADR 0002, which supersedes ADR 0001
  §2-§3), so this is bounded — six required lines + one optional.
  No "v1.0 perf surprise" landing here.
- If the < 10 ms gate is ever threatened, the place to look is the
  individual mihi probes, not iam's renderer or syscall pattern.
  Profile mihi, not iam.

## v1.1.6 — dependency-floor A/B (2026-08-23)

Not appended to the table above, because it does not belong on that
axis: the host has moved on (kernel 7.1.8 vs 7.0.5) and so has the
compiler (cycc 6.5.35 vs 6.0.1), so a fifth row would invite a
comparison the numbers cannot support.

The question this cut had to answer was narrower and answerable:
**mihi 1.2.3 made `mihi_cpu_model` 126% slower on purpose** — its
audit found the probe was reading 3288 of the 8192 bytes its caller
asked for, and the fix is to read all of them. Does that reach iam?

Measured as an interleaved A/B on `archaemenid` with the compiler
held constant at 6.5.35 — old tree built from `HEAD` (`git archive`
into a scratch dir, its own `cyrius deps` at the 1.1.5 pins), new
tree as shipped, alternating, three trials each of the standard
N=500 batch:

| Tree                                       | t1 | t2 | t3 | Median |
| ------------------------------------------ | ---:| ---:| ---:| ------:|
| 1.1.5 pins (mihi 1.2.1 / ai-hwaccel 2.2.6) | 1654 us | 1628 us | 1601 us | **1628 us** |
| 1.1.6 pins (mihi 1.2.4 / ai-hwaccel 2.3.18) | 1578 us | 1601 us | 1570 us | **1578 us** |

**Verdict**: no regression — the new tree is marginally *faster*, by
less than the spread within either column, so the honest reading is
"indistinguishable" rather than "faster". The `mihi_cpu_model` change
is invisible at iam's scale for the same reason finding #1 of
*What the trend says* predicts: the GPU probe still dominates the invocation, and a few
extra KB of `/proc/cpuinfo` read is not a rounding error against it.
M5's < 10 ms gate holds with ~6.3x headroom.

**Why interleave.** Running all three old trials then all three new
would confound the result with anything that drifted on the box in
between (thermal state, page cache, background load). Alternating
puts both arms through the same drift. This is also why the ~1510 us
historical figure is not used as the control — a measurement from a
different kernel and a different compiler cannot isolate a library
change.

## v1.1.7 — P(-1) hardening A/B (2026-08-23)

Same question as the 1.1.6 row, different change: the hardening sweep
added a per-value-byte comparison (the DEL check, F-005) and a clamp
test on every value column (F-003), both on the login-hot path. Does
it cost anything?

Interleaved A/B on `archaemenid`, compiler held constant at 6.5.35,
three trials each of the standard N=500 batch:

| Tree | t1 | t2 | t3 | Median |
| ------ | ---:| ---:| ---:| ------:|
| v1.1.6 | 1572 us | 1580 us | 1634 us | **1580 us** |
| v1.1.7 | 1573 us | 1575 us | 1552 us | **1573 us** |

**Verdict**: no regression. The two medians differ by less than the
spread within either column, so the honest reading is
"indistinguishable". Both added checks are a single integer comparison
per value byte, against realistic value lengths of ~10-50 bytes across
seven lines — a few hundred comparisons total, well under this
methodology's resolution. M5's < 10 ms gate holds with ~6.4x headroom.

## v1.1.9 — toolchain + dep-floor A/B (2026-10-30)

Not the same kind of A/B as the two above: the compiler is **not**
held constant, because the toolchain move (6.6.2 → 6.6.20) is the
change. Old binary is `HEAD` (1.1.8) built from `git archive` with
its own 6.6.2 pin; new is the 1.1.9 tree. The question is whether
ai-hwaccel 2.3.29's no-exec Vulkan sysfs scan, which now runs on every
invocation, costs the login path anything. On this AMD box it finds
no card to claim (it leaves `amdgpu` to ROCm), but it still walks
the DRM nodes.

Interleaved on `archaemenid` (kernel 7.2.11, load average ~2–4 during
the run), five trials of the standard N=500 batch:

| Tree | t1 | t2 | t3 | t4 | t5 | Median |
| ------ | ---:| ---:| ---:| ---:| ---:| ------:|
| v1.1.8 (cyrius 6.6.2, mihi 1.2.4)  | 1616 us | 1556 us | 1552 us | 1603 us | 1605 us | **1603 us** |
| v1.1.9 (cyrius 6.6.20, mihi 1.2.8) | 1678 us | 1670 us | 1624 us | 1596 us | 1589 us | **1624 us** |

**Verdict**: no measurable regression. The +21 µs (+1.3 %) gap is
smaller than either column's spread (64 and 89 µs). v1.1.9 was slower
in the first three pairs and level in the last two, so a small real
cost from the new scan or the larger binary (765,984 → 879,648 B) is
possible, but this method cannot resolve it. M5's < 10 ms gate holds
with ~6.2x headroom.

## v1.2.0 — cyrius 6.7.9 A/B (2026-10-30)

Same question as v1.1.9, against 1.1.9: old binary built on 6.6.20,
new on 6.7.9. mihi 1.3.0 changes no probe code and ai-hwaccel did not
move, so the toolchain and the 67 re-vendored stdlib modules are the
only variables.

The box was busy (load average ~7 from other work), so this run used
a bash script timing each N=500 batch with `time`, which reads CPU
time (user + sys) next to wall time. CPU time is far less affected by
other processes competing for the cores. Five interleaved trials:

| Tree | t1 | t2 | t3 | t4 | t5 | Median |
| ------ | ---:| ---:| ---:| ---:| ---:| ------:|
| v1.1.9 wall | 1689 us | 1582 us | 1544 us | 1640 us | 1586 us | **1586 us** |
| v1.2.0 wall | 1622 us | 1572 us | 1780 us | 1548 us | 1766 us | **1622 us** |
| v1.1.9 CPU  | 1738 us | 1614 us | 1577 us | 1679 us | 1632 us | **1632 us** |
| v1.2.0 CPU  | 1668 us | 1610 us | 1826 us | 1592 us | 1811 us | **1668 us** |

**Verdict**: no regression. v1.2.0 was faster in three of the five
pairs and slower in two, by more than the median gap. M5's < 10 ms
gate holds with ~6.2x headroom.

An earlier run the same minute, with the zsh `date +%s%N` loop, read
~2100 us for both builds as the load average climbed. It is not
recorded as a result, because the load moved more than either build did.

## v1.2.1 — cyrius 6.7.18 + ai-hwaccel 2.5.5 A/B (2026-10-30)

Against 1.2.0: old binary built on 6.7.9 (mihi 1.3.0, ai-hwaccel
2.4.2), new on 6.7.18 (mihi 1.3.2, ai-hwaccel 2.5.5). Same bash `time`
harness as v1.2.0, five interleaved N=500 trials, load average 13–15
throughout, so absolute figures sit ~400 µs above the quiet-box ones
and only the relative gap carries.

Default builds:

| Tree | t1 | t2 | t3 | t4 | t5 | Median |
| ------ | ---:| ---:| ---:| ---:| ---:| ------:|
| v1.2.0 wall | 2166 us | 2027 us | 2062 us | 2037 us | 2006 us | **2037 us** |
| v1.2.1 wall | 2570 us | 2606 us | 2480 us | 2512 us | 2508 us | **2512 us** |
| v1.2.0 CPU  | 2106 us | 2034 us | 2062 us | 2070 us | 2058 us | **2062 us** |
| v1.2.1 CPU  | 2572 us | 2581 us | 2518 us | 2548 us | 2545 us | **2548 us** |

Release builds (`CYRIUS_DCE=1`, what `release.yml` ships), with the
1.2.1 default build interleaved as a third arm, CPU time:

| Tree | t1 | t2 | t3 | t4 | t5 | Median |
| ------ | ---:| ---:| ---:| ---:| ---:| ------:|
| v1.2.0 DCE (260,576 B)   | 2027 us | 2046 us | 2058 us | 2014 us | 1764 us | **2027 us** |
| v1.2.1 DCE (611,456 B)   | 2468 us | 2424 us | 2394 us | 2324 us | 2136 us | **2394 us** |
| v1.2.1 (1,471,616 B)     | 2424 us | 2469 us | 2442 us | 2218 us | 2352 us | **2424 us** |

**Verdict**: a real regression, +18 % (release builds) to +24 %
(default builds). 1.2.1 was slower in every pair, by about three times
either column's spread. The 1.2.1 DCE and default builds time within
30 µs of each other despite a 2.4x size difference, so the cost is
probe work, not binary size. The pin moves the no-exec detection path
from ai-hwaccel 2.4.2 to 2.5.5, which runs 16 backends with
`allow_exec` 0 and adds `/dev` and `/sys/class/accel` scans and the
`max_link_*` PCIe reads. M5's < 10 ms gate holds (~4x headroom even
at this load).

## v1.3.0 — cyrius 6.7.24 + ai-hwaccel 2.6.0 A/B (2026-12-24)

Against 1.2.1: old binaries built on 6.7.18 (mihi 1.3.2, ai-hwaccel
2.5.5), new on 6.7.24 (mihi 1.4.0, ai-hwaccel 2.6.0). The box was far
busier than in the earlier runs (load average about 60 on 16 cores,
kernel 7.3.9), so wall time says nothing here and only CPU time is
given. A script started the four binaries one at a time, 3,000 rounds,
in a new random order each round, and read each process's own user +
system time when it exited (`wait4`). Output went to `/dev/null`.

| Tree | Size | Median | 10th percentile |
| ------ | ---:| ---:| ---:|
| v1.2.1 (default build) | 1,471,616 B | 2400 us | 2115 us |
| v1.3.0 (default build) |   499,904 B | 2488 us | 2172 us |
| v1.2.1 DCE (release)   |   611,456 B | 2360 us | 2059 us |
| v1.3.0 DCE (release)   |   169,568 B | 2412 us | 2106 us |

A second set of 3,000 rounds gave 2421 / 2514 us and 2379 / 2434 us.

**Verdict**: 1.3.0 takes 2 % (release builds) to 4 % (default builds)
more CPU time, in both sets. The new release build was the slower one
of its pair in 57 % of the rounds. It fits what ai-hwaccel 2.6.0
reports for its own no-exec detection (+7 %, for finding Groq cards on
the PCI bus), which is most of an `iam` run. The smaller binary does
not make up for it. The < 10 ms gate holds on CPU time; wall time was
not measured on a quiet box.

## Reproducing

From the repo root with a built binary:

```sh
cyrius build src/main.cyr build/iam
N=500
for trial in 1 2 3; do
  START=$(date +%s%N)
  for i in $(seq 1 $N); do ./build/iam > /dev/null; done
  END=$(date +%s%N)
  printf "trial=%d per=%dus\n" $trial $(( (END - START) / N / 1000 ))
done
```

Expect numbers within ~10 % of the v0.9.0 row above on comparable
hardware. Bigger deviations are worth filing.

## History

- **2026-05-19** — initial three-point capture (v0.3.0, M3@9df0859,
  v0.5.0). Methodology established. M5 < 10 ms gate verified with
  ~6.5× headroom.
- **2026-05-19** — fourth point added at v0.9.0 (M6 RC).
  Re-measurement after the ADR 0002 reorder (v0.8.0) and the F-001
  sanitizer (`iam_copy_value` at the renderer boundary). Median
  1510 us — sits inside the v0.5.0 noise floor (1490–1545 us).
  Sanitizer is invisible at this scale. Toolchain row bumped
  cyrius 6.0.0 → 6.0.1 (the active local pin).
