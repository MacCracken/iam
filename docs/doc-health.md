---
name: iam Documentation Health
description: Living state of doc currency in the iam repo — fresh / stale / evergreen / open-question, refreshed as docs are touched
type: state
---

# Documentation Health — iam

> **Last refresh**: 2026-12-24 (v1.3.0 cut — toolchain `6.7.18` → `6.7.24`, mihi `1.3.2` → `1.4.0`, ai-hwaccel `2.5.5` → `2.6.0`, bayan `1.11.1` → `1.11.7`, `[deps] stdlib` 21 → 7 modules, F-002 closed, new audit doc [`audit/2026-12-24-v1.3.0-audit.md`](audit/2026-12-24-v1.3.0-audit.md), ADR 0003 amended. Rows touched: `README.md` (status line only), `VERSION`, `CHANGELOG.md`, `CLAUDE.md` (roadmap pointer only), `cyrius.cyml`, `cyrius.lock`, `SECURITY.md`, `docs/benchmarks.md`, `development/state.md`, `development/roadmap.md`, `adr/0003`, Tier 5.) **Prior refresh**: 2026-10-30 (v1.2.1 cut — toolchain `6.7.9` → `6.7.18`, mihi `1.3.0` → `1.3.2`, ai-hwaccel `2.4.2` → `2.5.5`, `[deps.bayan]` bayan-json declared as mihi declares it, `cyrius.cyml` comments reduced to one-line purpose notes, `lib/` + lock regenerated from empty. Rows touched: `VERSION`, `CHANGELOG.md`, `cyrius.cyml`, `cyrius.lock`, `docs/benchmarks.md`, `development/state.md`.) **Prior refresh**: 2026-10-30 (v1.2.0 cut — toolchain `6.6.20` → `6.7.9`, mihi `1.2.8` → `1.3.0`, ai-hwaccel unchanged at `2.4.2`, `lib/` + lock regenerated from empty; phantom-TPU known issue recorded. Rows touched: `VERSION`, `CHANGELOG.md`, `cyrius.cyml`, `cyrius.lock`, `docs/benchmarks.md`, `development/state.md`.) **Prior refresh**: 2026-10-30 (v1.1.9 cut — toolchain `6.6.2` → `6.6.20`, mihi `1.2.4` → `1.2.8`, ai-hwaccel `2.3.18` → `2.4.2`, `lib/` + lock regenerated from empty. Rows touched: `VERSION`, `CHANGELOG.md`, `cyrius.cyml`, `cyrius.lock`, `docs/benchmarks.md`, `development/state.md`.) **Prior refresh**: 2026-08-23 (v1.1.7 cut — **P(-1) hardening sweep**: five findings filed and fixed, one of them (F-003) a live violation of ADR 0002's six-required-lines contract; new audit doc [`audit/2026-08-23-v1.1.7-audit.md`](audit/2026-08-23-v1.1.7-audit.md) supersedes the v1.0.0 doc; tests 122 → 141; `src/main.cyr` + `tests/iam.tcyr` normalized to canonical cyrfmt. Rows touched: `VERSION`, `CHANGELOG.md`, `docs/benchmarks.md`, `development/state.md`, and the whole Tier 5 audit table — which was itself two audits behind, having never gained a row for the v1.0.0 doc.) **Prior refresh**: 2026-08-23 (v1.1.6 cut — GPU-memory suffix (ADR 0003) + toolchain/dep-floor refresh: cyrius `6.2.37` → `6.5.35`, mihi `1.2.1` → `1.2.4`, ai-hwaccel `2.2.6` → `2.3.18`, `sakshi` added to the stdlib list, `lib/` re-vendored and ten orphans pruned). Rows touched this cut: `VERSION`, `cyrius.cyml`, `cyrius.lock`, `CHANGELOG.md`, `docs/benchmarks.md`, `development/state.md`, `development/roadmap.md`. **Note**: rows *not* listed there carry dates from the v0.9.0-era sweep and have not been re-read since — the row dates are honest, the blanket "every row reads ✅ Fresh" claim below is the stale part, and a full re-sweep is the next doc-health job. **Prior refresh**: 2026-05-19 v0.9.0 RC — F-001 sanitizer landed, follow-up audit filed. **Prior**: 2026-05-19 v0.8.0 — ADR 0002 accepted, output-shape reorder. | **Refresh cadence**: when docs are touched, update the affected row.
> **Scope**: This repo only (`iam`) — the entire `docs/` tree plus root-level files (README, CHANGELOG, CLAUDE.md, VERSION, cyrius.cyml, cyrius.lock, SECURITY.md, CONTRIBUTING.md, CODE_OF_CONDUCT.md, LICENSE). Mihi's docs live in the mihi repo and are not audited here; cross-repo dep state is captured in [`development/state.md`](development/state.md), not here.
>
> **Convention adopted from cyrius / agnosticos** (2026-05-19): same tier-table shape, scaled to iam's much smaller tree (~14 markdown docs vs cyrius's ~105). One ledger row per doc; rewrite-in-place as docs change.

This is a **ledger**, not a one-time audit. Rewrite-in-place as docs change.

---

## At a glance — 2026-05-19 inventory (v0.9.0 RC cut)

**15 markdown docs** under `docs/` (+1 since v0.8.0: the v0.9.0
audit doc) + 9 root-level files (README, CHANGELOG, CLAUDE.md,
SECURITY.md, CONTRIBUTING.md, CODE_OF_CONDUCT.md, VERSION,
cyrius.cyml, cyrius.lock). Bucket counts:

| Bucket | Count | What it means |
|---|---|---|
| ✅ **Fresh / touched in current cycle** | 20 | All operational + root docs touched across the v0.5.0 → v0.9.0 arc (state.md / roadmap.md / CHANGELOG / VERSION / three audit docs / benchmarks.md / ADR 0001 (Superseded) / ADR 0002 (Accepted) / sample-output.txt / README / CLAUDE.md / SECURITY.md / etc.). |
| 🟡 **Stale — refresh in place** | 0 | None flagged. |
| 🟠 **Read-through outstanding** | 0 | None flagged. |
| 🔵 **Probably evergreen** | 4 | `docs/adr/template.md`, `docs/adr/README.md`, `docs/architecture/README.md`, `CODE_OF_CONDUCT.md` — convention / framing docs; re-read pass at major releases, not weekly. |
| 📦 **Archive — frozen by design** | 0 | No `docs/development/archive/` directory yet; audit docs are date-stamped artifacts (not in-place refreshed) but live in their `docs/audit/` tier, not an archive. ADR 0001 stays in `docs/adr/` with `Superseded` status — same archive-in-place pattern. |
| ❓ **Open strategic question** | 0 | None outstanding. F-001 mitigation closed at v0.9.0; mihi 1.0 ship is an external dependency, not a strategic question. |

**Why now**: iam's doc tree has been actively maintained since scaffold (every release cuts a state.md refresh and a CHANGELOG entry per CLAUDE.md), but the *aggregate* currency had no surface. This file is that surface — same convention cyrius, agnosticos, and the rest of the first-party set use.

**2026-05-19 sweep notes (v0.9.0 RC cut)**: F-001 sanitizer landed in this cut — TTY-escape mitigation at the renderer boundary (`iam_copy_value` in `src/display.cyr`). Doc-side effect: new audit doc `2026-05-19-v0.9.0-audit.md` filed superseding M5.5 for the v0.8.0 reorder + v0.9.0 F-001 scope; `docs/benchmarks.md` gains a fourth trend row (1510 µs median, v0.9.0 stays inside the v0.5.0 noise floor) and bumps the toolchain row 6.0.0 → 6.0.1 (resolves the drift the v0.7.0 scaffold flagged); state.md *Version* / *Audit* / *Tests* / *Benchmarks* / *Next* sections refreshed; roadmap M6 marks v0.9.0 RC shipped, mihi 1.0 ship now the only remaining v1.0 gate. **No remaining ❓ Open strategic questions; no v1.0 blockers on the iam side.**

**Prior sweep (2026-05-19, v0.8.0)**: ADR 0002 accepted — output-shape reorder to identity → runtime → hardware spine. Closes the lone ❓ that the v0.7.0 scaffold surfaced.

**Prior sweep (2026-05-19, v0.7.0)**: initial scaffold of this file. No drift to retire — every doc was touched within the active 0.5.0 → 0.7.0 milestone-closure arc.

---

## Tier 1 — Structural docs (root + `docs/` root)

| File | Last touched | Status | Action |
|---|---|---|---|
| `README.md` | 2026-12-24 | ✅ Fresh | Top-level project README. **Was the worst drift in the tree** — the *Status* section still read "Pre-1.0 scaffold (0.1.0). Prints version and exits" six releases after v1.0.0 froze the output shape, and the *Shape* section still called mihi "scaffolded; not yet a published dep." Rewritten at v1.1.6: real status, a sample of the seven-line output, the `(unknown)`/exit-0 policy, and a build snippet that matches what CI actually runs. Prior row claimed ✅ Fresh since 2026-05-19, which is exactly the failure mode this ledger exists to catch. At v1.3.0 only the *Status* line changed: it had named 1.1.6 through five releases. |
| `CHANGELOG.md` | 2026-12-24 | ✅ Fresh | **Source of truth per CLAUDE.md.** Through v1.3.0 (toolchain 6.7.24, mihi 1.4.0, ai-hwaccel 2.6.0). Refreshed every release. |
| `CLAUDE.md` | 2026-12-24 | ✅ Fresh | Process + procedures + project-identity. Volatile state delegated to `docs/development/state.md` per its own principle. *Quick Start* corrected at v1.1.6 — it still claimed `./build/iam` prints `"iam v0.1.0 — scaffold"`, and now names `cyrius lib sync --full` (needed after any `[package].cyrius` bump) and the explicit `cyrius test tests/iam.tcyr` form CI uses. At v1.3.0 only the pointer to the roadmap changed. |
| `VERSION` | 2026-12-24 | ✅ Fresh | Single source of truth for version (`1.3.0` at last edit). `cyrius.cyml [package].version = "${file:VERSION}"` auto-tracks. |
| `cyrius.cyml` | 2026-12-24 | ✅ Fresh | Manifest only; comments are one-line purpose notes. Toolchain pin `6.7.24`; mihi `1.4.0`; ai-hwaccel `2.6.0`; bayan `1.11.7` (`dist/bayan-json.cyr`, optional, default feature); 7-module stdlib list. |
| `cyrius.lock` | 2026-12-24 | ✅ Fresh | Generated artifact. Regenerated from empty at every pin bump since v1.1.9 (cyrius ≥ 6.6.20 keeps old-tag commit lines). At v1.3.0: 127 hash entries + 3 commit pins (mihi, ai-hwaccel, bayan) + `cyrius 6.7.24` trailer. |
| `SECURITY.md` | 2026-12-24 | ✅ Fresh | Threat-surface summary + reporting address: mihi return-data abuse, TTY escape injection, and since v1.3.0 the bounded scan for a value's end (F-002) and a pointer to what mihi's probes read. |
| `CONTRIBUTING.md` | 2026-05-19 | 🔵 Evergreen | Contribution conventions; touched only when the process changes. |
| `CODE_OF_CONDUCT.md` | 2026-05-19 | 🔵 Evergreen | Standard COC; rarely changes. |
| `LICENSE` | 2026-05-19 | 🔵 Evergreen | GPL-3.0-only. Frozen by the license choice. |
| `docs/benchmarks.md` | 2026-12-24 | ✅ Fresh | Invocation-time benchmark methodology + four-point trend (v0.3.0 → M3@9df0859 → v0.5.0 → v0.9.0), plus a v1.1.6 interleaved A/B section kept deliberately *off* that table (host kernel and compiler both moved, so a fifth row would not be comparable). M5 < 10 ms gate holds — 1628 µs → 1578 µs median across the 1.1.5 → 1.1.6 dep floor, i.e. mihi 1.2.3's 126%-slower `mihi_cpu_model` is invisible at iam's scale. **Stale sub-part**: the *Reference host* table still records kernel 7.0.5 / cyrius 6.0.1, which is correct for the four-point trend and wrong for the A/B; the A/B section states its own host state inline. Refresh when a new benchmark run lands or a perf-relevant change ships. v1.1.9 adds a five-trial interleaved A/B across the toolchain move (1603 → 1624 µs, inside the noise). v1.2.0 adds a wall + CPU-time A/B against 1.1.9 on a loaded box (1586 → 1622 µs wall, noise). v1.2.1 adds a default + release-build A/B against 1.2.0 (+18–24 %, probe work). v1.3.0 adds one against 1.2.1, CPU time only, on a busier box (+2 % release, +4 % default; the binaries are 72 % and 66 % smaller). |

---

## Tier 2 — Architecture notes (`docs/architecture/`)

Non-obvious constraints not derivable from the code. iam's surface is small enough that no concrete entries exist yet.

| File | Last touched | Status | Action |
|---|---|---|---|
| `README.md` | 2026-05-19 | 🔵 Evergreen | Framing doc explaining what goes here vs ADRs vs guides. No numbered entries yet — by design (the code is small enough to read). Touch the first time a non-obvious invariant earns a numbered entry. |

---

## Tier 3 — Operational / Development (`docs/development/`)

> **Important framing**: `state.md` + `roadmap.md` form the **canonical operational surface**. CLAUDE.md delegates volatile state to `state.md`, and `roadmap.md` is the milestone-pinning artifact. Both rotate every release.

| File | Last touched | Status | Action |
|---|---|---|---|
| `state.md` | 2026-12-24 | ✅ Fresh | **Rotates every release.** v1.3.0: *Version* rotated (1.2.1 demoted), *Toolchain* pin `6.7.18` → `6.7.24`, *Dependencies* moved to mihi 1.4.0 / ai-hwaccel 2.6.0 / bayan 1.11.7 and the 7-module stdlib list, *Benchmarks* gained a relative v1.3.0 row, *Audit* names the v1.3.0 doc. |
| `roadmap.md` | 2026-12-24 | ✅ Fresh | **Open work only.** Patch work (verification on real targets, tests and tooling, audit, docs; no minor of its own), 1.3.x GPU line accuracy (upstream-gated), 1.x.x gated items. Shipped milestones (M0–M6, the v1.0 criteria, the agnosys item) removed; they are in the CHANGELOG. *Out of scope* wording updated past the v1.0 freeze; its decisions unchanged. |

---

## Tier 4 — ADRs (`docs/adr/`)

3 ADRs, 2 accepted + 1 superseded in part. ADRs document decisions; re-read pass at major releases.

| File | Last touched | Status | Notes |
|---|---|---|---|
| `README.md` | 2026-05-19 | 🔵 Evergreen | Convention doc — filename rules, status lifecycle, ADR-vs-architecture-vs-guide table. |
| `template.md` | 2026-05-19 | 🔵 Evergreen | Skeleton for new ADRs. Touch when the convention itself changes. |
| `0001-output-shape.md` | 2026-05-19 | 🔵 Frozen artifact (Superseded by 0002 at v0.8.0) | Locks label column, `(unknown)` fallback, no-color / pipe-equivalence, exit-0 contract. §1, §4, §5, §6 still canonical; §2 (line order) and §3 (optional-line policy) superseded by ADR 0002. Body left intact as historical record per ADR convention. |
| `0002-output-shape-reorder.md` | 2026-05-19 | ✅ Fresh (Accepted at v0.8.0) | Identity → runtime → hardware spine (Distro → Host → Kernel → Uptime → CPU → GPU? → Memory). Supersedes ADR 0001 §2-§3 only; §1, §4, §5, §6 of ADR 0001 carry over. **This is the v1.0 byte contract.** |
| `0003-gpu-line-memory-suffix.md` | 2026-12-24 | ✅ Fresh (Accepted at v1.1.6, amended at v1.3.0) | The `[N GiB]` suffix on the GPU line. The amendment says when the line really reached AGNOS and how the name differs there. |

---

## Tier 5 — Audits (`docs/audit/`)

Periodic audit reports; per-audit timestamped (don't refresh in place — supersede with a new audit doc per the audit-trail convention).

| File | Last touched | Status |
|---|---|---|
| `2026-05-19-audit.md` | 2026-05-19 | 🔵 Dated artifact — M5 P(-1) audit (v0.5.0 scope). Superseded; kept in-place as historical record. |
| `2026-05-19-m5.5-audit.md` | 2026-05-19 | 🔵 Dated artifact — M5.5 refreshed audit (v0.6.0/v0.7.0 scope). Superseded by the v0.9.0 doc; kept in-place. |
| `2026-05-19-v0.9.0-audit.md` | 2026-05-19 | 🔵 Dated artifact — v0.9.0 RC follow-up audit. Verdict pass; F-001 RESOLVED; F-002 carries INFO. Superseded by the v1.0.0 doc; kept in-place. |
| `2026-05-20-v1.0.0-audit.md` | 2026-05-20 | 🔵 Dated artifact — mandatory mihi-major-bump audit (0.7.0 → 1.0.0). Verdict pass, no new findings, zero `src/` changes. Superseded by the v1.1.7 doc; kept in-place. **Ledger note**: this row did not exist until 2026-08-23 — the audit shipped without a doc-health entry, which is the same drift class the v1.1.6 header note flags. |
| `2026-08-23-v1.1.7-audit.md` | 2026-08-23 | ✅ Fresh — **last full P(-1) audit.** Full P(-1) sweep; first line-by-line `src/` re-walk since v0.9.0. **Verdict: not a pass on arrival** — five findings, one (F-003, HIGH) a live violation of ADR 0002's six-required-lines contract, all fixed and regression-tested in the same cut. Section A findings + reachability, Section B verification incl. every test confirmed red against the v1.1.6 source, Section C carry-forward (F-002 INFO) + syscall surface, Section D documentation audit. |
| `2026-12-24-v1.3.0-audit.md` | 2026-12-24 | ✅ Fresh — **current audit**, of `src/` and the tests only. F-002 closed (the scan for a value's end is bounded), F-008 opened (an empty host name prints an empty value). |

Per CLAUDE.md *Process P(-1)*: next renewal trigger is any mihi major bump or any mihi cut that changes probe return shape or scratch sizing (F-003's `IAM_VALUE_MAX` is sized against today's buffers), any change to `IAM_OUT_CAP` / `IAM_VALUE_MAX` / the renderer set, or a v2.0 reconsideration of colour (ADR 0001 §5) — whichever comes first.

---

## Tier 6 — Guides + Examples (`docs/guides/`, `docs/examples/`)

| File | Last touched | Status | Notes |
|---|---|---|---|
| `guides/getting-started.md` | 2026-08-23 | ✅ Fresh | Build / layout / "adding a display line" walk-through. The flagged "Once M1+ ships" hedge is **resolved** at v1.1.6 — the layout section now describes the shipped source tree (including vendored `lib/`), the build snippet matches CI, and *Adding a display line* now states the thing it most needed to: since v1.0.0 froze the shape, adding or reordering a line is a major-version event, not an `Added` entry. |
| `examples/sample-output.txt` | 2026-05-19 | ✅ Fresh | Canonical 7-line output captured on archaemenid. Referenced from ADR 0001. Refresh whenever the output shape changes (which won't happen post-v1.0 freeze). |
| `examples/.gitkeep` | — | 📦 Trivial | Directory anchor. Not tracked here further. |

---

## Refresh procedure

When docs are touched:

1. Find the affected row in the relevant tier table.
2. Update **Last touched** to the new date.
3. Update **Status** if the bucket changed.
4. Update **Action** if the next step changed.
5. If a doc moved or was archived, update its row.
6. Re-anchor "Last refresh" date in the header.

When the bucket counts at the top drift by more than ~2 in any cell, refresh the at-a-glance table.

This file's refresh cadence is **opportunistic** (touched when other docs are touched), not periodic.

---

## What this file is NOT

- Not a substitute for [`development/state.md`](development/state.md) (which holds current-cycle version / audit / next-step state).
- Not a CHANGELOG (which records what shipped, not what's stale).
- Not a TODO list (open work for the project lives in [`development/roadmap.md`](development/roadmap.md)).
- Not a per-doc review log (this is the ledger of where each doc stands, not the per-doc reasoning).

---

## Forward doc-policy commitments

Items that are *scheduled* doc decisions, not stale state. Surfaced here so they aren't forgotten when the trigger date arrives.

| # | Commitment | Trigger | Source | Notes |
|---|---|---|---|---|
| 1 | **Per-release state refresh** — `docs/development/state.md` Version / Audit / Next sections refreshed at every release cut per the file's own *"Refreshed every release"* contract. | Every release | [`development/state.md`](development/state.md) header | Manual, alongside `VERSION` + CHANGELOG bump. |
| 2 | **Periodic audit** — full P(-1) source review + dep-tree CVE sweep before the M6 v1.0 freeze (and on any mihi / ai-hwaccel / cyrius major bump). | Before v1.0; on dep-major bump | [`CLAUDE.md`](../CLAUDE.md) *Process P(-1)* | Most recent full one: [`audit/2026-08-23-v1.1.7-audit.md`](audit/2026-08-23-v1.1.7-audit.md). The v1.3.0 audit covers `src/` and the tests only. The full one on the current pins is on the [roadmap](development/roadmap.md). |
| 3 | **F-001 mitigation** — **CLOSED at v0.9.0**. `iam_copy_value` sanitizer landed in `src/display.cyr`, wired into all three renderers, 15 byte-exact tests cover the surface, bench confirms zero measurable cost. Row kept one cycle as historical commitment. | (resolved) | [`audit/2026-05-19-v0.9.0-audit.md`](audit/2026-05-19-v0.9.0-audit.md) §A | Closed. |
| 4 | **ADR 0002 resolution** — **CLOSED at v0.8.0 (Accepted)**. Output-shape reorder landed; ADR 0001 §2-§3 superseded; tests regenerated; sample-output regenerated. Row removable at next sweep if uneventful. | (resolved) | [`adr/0002-output-shape-reorder.md`](adr/0002-output-shape-reorder.md) | Closed. |
| 5 | **Benchmark refresh** — re-run the bench harness against current `build/iam` whenever a perf-relevant change ships. | On perf-relevant change | [`benchmarks.md`](benchmarks.md) | Trend table: 4 points (v0.3.0 / M3@9df0859 / v0.5.0 / v0.9.0). Later measurements are A/B pairs of a release against the one before, most recently v1.3.0. A re-baseline on a quiet box is on the [roadmap](development/roadmap.md). |

---

*Initial scaffold: 2026-05-19 (v0.7.0 — M5.5 audit closeout). Convention pattern matches `cyrius/docs/doc-health.md` (and the broader first-party set: agnosticos / vidya / phylax / etc.), scaled to iam's ~14-doc tree. Refresh in place when docs are touched.*
