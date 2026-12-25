# iam — Roadmap

> Open work only, grouped into releases. Shipped work lives in
> [`../../CHANGELOG.md`](../../CHANGELOG.md), live state in
> [`state.md`](state.md). An item leaves this file when it ships; one
> that slips moves to a later release rather than being marked done
> here.

Every 1.x release keeps the v1.0 output contract: line order, label
width, label spelling, the `(unknown)` fallback and exit 0, per
[ADR 0002](../adr/0002-output-shape-reorder.md) and
[ADR 0003](../adr/0003-gpu-line-memory-suffix.md). A change to any of
them is a major-version bump.

## Patch work — no minor of its own

Testing, verification, audit and docs ship in patch releases on
whatever line is current.

### Verification on real targets

Several things `state.md` says about iam are true by compiling, not by
running, on the current pins.

- **AGNOS with a GPU.** Run the `--agnos` build on a machine whose GPU
  the AGNOS kernel drives, and record the `GPU:` line. 1.3.0 is the
  first release that can print it there
  ([ADR 0003](../adr/0003-gpu-line-memory-suffix.md), *Amendment*). In
  QEMU, which has no such GPU, 1.3.0 prints its six lines on AGNOS
  1.58.2.
- **arm64 hardware.** Run `iam` and `tests/iam.tcyr` on an arm64 Linux
  host with a device tree, where the `CPU:` line gets a value. So far
  both have run under `qemu-aarch64` only (1.3.0), and `CPU:` was
  `(unknown)`.
- **Accelerator hosts.** The `GPU:` line has only been seen on
  archaemenid (AMD iGPU through ROCm). Run iam on:
  - an NVIDIA or Intel GPU host (the Vulkan placeholder sizes, 1.1.9);
  - a Core Ultra or Ryzen AI host (the `/sys/class/accel` driver
    routing that replaced the phantom TPU, 1.2.1);
  - a laptop with a second GPU from AMD that is powered off, reading
    that GPU's `power_state` and `power/runtime_status` before and after
    an `iam` run, to confirm that 1.2.1 wakes it and 1.3.0 leaves it
    asleep (mihi audit U-1). Two kernels are needed, because the causes
    differ: 5.6 to 6.12 for the sensor reads, 6.18 or later for the PCIe
    link. By the kernel source 1.2.1 wakes nothing on 6.13 to 6.17.3, so
    a run there proves nothing.
- **Benchmark re-baseline.** The 1.2.0, 1.2.1 and 1.3.0 A/Bs ran on a
  busy box (load average 7 to 60), so their absolute figures are not
  comparable to the earlier rows in `docs/benchmarks.md`. Re-run on a
  quiet box and record what 1.2.1 and 1.3.0 cost over 1.2.0 (+18–24 %
  and then +2–4 % under load) as absolute numbers.
- **Acceptance**: each run recorded in `state.md` with date, host and
  pins.

### Tests and tooling

- **Fuzz harness.** `tests/iam.fcyr` is a stub. Fuzz the display path:
  `iam_copy_value` (sanitizer, `IAM_VALUE_MAX` clamp, UTF-8 back-off)
  and the four renderers, with canary bands around the output buffer,
  the way mihi 1.3.2's `tests/mihi.fcyr` does for its parsers.
- **Benchmark harness.** `tests/iam.bcyr` times a no-op. Bench the
  renderers in-process, and make a CPU-time invocation harness like
  1.3.0's the one `docs/benchmarks.md` *Reproducing* gives.
- **CI parity with mihi**: a fuzz step, `cyrius lint --strict`, a fmt
  sweep that takes in `tests/*.fcyr`, the `--agnos` and `--aarch64`
  builds, and the suite under `qemu-aarch64`.

### Audit

- **P(-1) audit on the current pins.** The last full audit is v1.1.7
  (cyrius 6.5.35, mihi 1.2.4). Since then: toolchain moves to 6.7.24,
  mihi 1.2.5–1.4.0 (including its own 14-fix sweep), and ai-hwaccel
  2.3.18 → 2.6.0. The v1.3.0 audit covers `src/` and the tests only.
  The re-audit triggers in `state.md` name major bumps, not these. File
  it in `docs/audit/`.

### Docs

- **doc-health re-sweep.** Rows not touched since the v0.9.0-era sweep
  have not been re-read; the ledger says so itself. Re-read each one
  and re-date it.
- **README.md, `docs/guides/getting-started.md` and
  `docs/examples/sample-output.txt`** checked against the current pins
  and output. Part of the sweep, called out because they are the first
  files a user reads.

## 1.3.x — GPU line accuracy

What the `GPU:` line prints and what producing it costs. Each item is
gated upstream and lands with the mihi pin that carries the fix.

- **Placeholder GPU sizes print as measured.** On Linux ai-hwaccel
  reads the size of an AMD GPU (ROCm) from the device. Its figures for
  NVIDIA / Intel GPUs (Vulkan scan: 4 / 2 GiB), Cerebras (44 GiB),
  Graphcore (900 MiB), Groq (230 MiB), Qualcomm (32 GiB), the Intel,
  AMD, Samsung and MediaTek NPUs (2 GiB) and Gaudi / Neuron / TPU (by
  generation) are fixed, and iam prints them in the ADR 0003
  `[N GiB]` suffix. ADR 0003 already prints the bare device name when
  the size is 0. *Gate: mihi / ai-hwaccel reporting an unknown size as
  0, or saying whether a size was measured. ai-hwaccel 2.6.0 and mihi
  1.4.0 do neither.* iam-side handling, by the device type that
  `mihi_gpu_type` gives, would need an ADR 0003 amendment.
- **Probe cost of ai-hwaccel's no-exec path** (+18–24 % per invocation
  at 1.2.1, and 2–4 % more at 1.3.0). *Gate: upstream ai-hwaccel /
  mihi.*

## 1.x.x — Gated, no release assigned

- **F-008**: an empty host name (`sethostname` with length 0) prints
  `Host:` with an empty value, not `(unknown)`. *Gate: a decision
  whether ADR 0001 §4 ("probe returned null") covers a value that is
  there but empty. The fallback policy is frozen, so if it does not,
  the change is a major-version bump.*

## Out of scope

The list keeps future contributors from adding to iam by accident.
Split into two honest categories: items that would make iam stop
being iam (the load-bearing non-features), and items that are
deferred for sequencing reasons and may land in a later cut.

### Not iam's job (use the right tool)

These would change iam's identity. Adding them turns iam into
something else (fastfetch, neofetch, a config dumper, a JSON probe).
If you want one of these, the linked tool already exists.

- **Theming *engine*** (iam shipping theme files, palette variants,
  per-line color rules, swappable layouts) — not iam's job. That's
  what neofetch became. iam's contract is "say what the system
  is," not "look pretty in seventeen ways." *Consuming* shell
  theming (terminal palette, `NO_COLOR`, prompt-toolkit
  conventions) is a different conversation and lives in the
  *Deferred* list below under Color / shell-theme consumption.
- **Plugin system** — iam is a thin presentation layer over mihi.
  Pluggability lives in mihi (where probes are added) or in a
  sibling tool that consumes mihi.
- **Configurable output (env vars, dotfiles, flags)** — the byte
  contract is the API. Consumers who want a different shape pipe
  iam through `awk` / `cut` / `jq` like they would `whoami`.
- **ASCII logos** (distro art, banners, decoration) — iam stays
  whoami-simple. If you want a banner, `BannerManor` is the
  sibling tool for that. If you want a distro logo next to your
  system info, `neofetch` / `fastfetch` already exist and do
  that well. If you want iam-but-with-a-logo, the GPL-3.0
  license enables a fork — that's the right release valve, not
  growing iam's surface.
- **`--json` / `--csv` output formats** — consume `mihi` directly
  for machine-readable system info. iam's display surface stays
  one-fact-per-line plain text.
- **Caching** — every invocation is a fresh mihi probe. A cache
  layer would mean iam owns staleness semantics; that complexity
  belongs in mihi if anywhere.

### Deferred (may reopen later)

These are sequencing decisions, not identity constraints. The
gating reason is named so a future reader knows when the
conversation reopens.

- **Color / shell-theme consumption** — deferred to v2.0
  conversation. The intent is *consuming* the user's existing
  shell theming (terminal palette via standard escape codes,
  `NO_COLOR` / `FORCE_COLOR` env conventions, prompt-toolkit
  semantics) — not iam shipping its own themes. The v1.0 byte
  contract froze on the no-color baseline, so color lands as
  opt-in and plain bytes stay the default pipe target.
- **Network probes** (e.g. local IP, link state) — deferred until
  kernel-side bring-up is operational. Adds a real probe surface
  to mihi first; iam adopts after.
- **Runtime state** (Battery %, Swap used, Disk used%) — a v2.0
  conversation. v1.0 froze the identity → kernel → uptime →
  hardware set; runtime-state lines would be additive on top of
  it.

## Cross-references

- [`state.md`](state.md) — live status (mihi version pin, output lines)
- [`../../CHANGELOG.md`](../../CHANGELOG.md) — release history
- [mihi roadmap](https://github.com/MacCracken/mihi/blob/main/docs/development/roadmap.md) — where most gated items here resolve
