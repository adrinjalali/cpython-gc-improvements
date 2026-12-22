# Sets built from iterators make later full GCs ~10x slower (gh-152235)

[gh-152235](https://github.com/python/cpython/issues/152235) GC-tracks a set built from an
iterable only once it is full, so a half-built set can't be reached through
`gc.get_objects()`. With a generator, the set then sits behind its elements in the GC
list: a full collection moves them back in hash order, and every later one walks them
scattered in memory. Free-threaded builds are unaffected. The change also stopped calling
the `tp_alloc` of C subclasses of set.

```python
import gc, time

class K:
    pass

def pairs(n):
    return ((K(), i) for i in range(n))

s = set(pairs(1_000_000))
gc.collect()
t = time.perf_counter(); gc.collect(); print(f"{time.perf_counter() - t:.2f}s")
# 3.14.6: 0.12s   3.14.10: 1.50s   3.15.2: 1.44s
```

| branch | gh-152235 PRs (26 June 2026) | without → with | full GC after `set(gen)` of 1M |
|---|---|---|---|
| main | gh-152237, gh-152273, gh-152290 | `55bc3126e0a` → `908f438e198` | 0.12 s → 1.15 s |
| 3.15 | gh-152242, gh-152278, gh-152316 | 3.15.0b3 → 3.15.0b4 | 0.13 s → 1.15 s |
| 3.14 | gh-152243, gh-152279, gh-152312 | 3.14.6 → 3.14.7 | 0.12 s → 1.15 s |
| 3.13 | gh-152272, gh-152280, gh-152319 | 3.13.14 → 3.13.15 | 0.13 s → 1.28 s |

Source builds, 2nd full collection after the build (`results/the-change.txt`). Later
releases and today's main have it too; other versions and environments are in
`results/versions.txt`.

## Fixes

Each fix is a draft PR in my fork (rebased onto current main) and a patch set here.
Impact is the steady full GC after building 1M elements, against main's 0.72 s for
`set(gen)` and 0.70 s when a set becomes the only owner of a dropped list's or tuple's
elements, a case already slow in 3.10 (`results/main-gc-compare.txt`).

| fix | PR | what it does | `set(gen)` | dropped list / tuple | cost | try it |
|---|---|---|---|---|---|---|
| [revive-in-address-order](patches/main/revive-in-address-order) | [#3](https://github.com/adrinjalali/cpython/pull/3) | the GC sorts the objects it moves back by address | 0.11 s | 0.11 / 0.11 s | none per call; first GC after a big batch 0.48 s (main 0.37 s) | `pixi run build-cpython main main/revive-in-address-order` |
| [gc-api](patches/main/gc-api) | [#1](https://github.com/adrinjalali/cpython/pull/1) | an internal GC API tracks the set at a position reserved before the fill | 0.11 s | 0.69 / 0.72 s | +2-6% per call from an iterator | `pixi run build-cpython main main/gc-api` |
| [swap](patches/main/swap) | [#2](https://github.com/adrinjalali/cpython/pull/2) | fill a private set, then swap it into one tracked first | 0.11 s | 0.70 / 0.71 s | +8.5-25.5% per call from an iterator | `pixi run build-cpython main main/swap` |
| [source-hint](patches/main/source-hint) | [#5](https://github.com/adrinjalali/cpython/pull/5) | gc-api, plus tracking right after a large source container | 0.11 s | 0.11 / 0.71 s | as gc-api | `pixi run build-cpython main main/source-hint` |
| [non-moving-mark](patches/main/non-moving-mark) | [#4](https://github.com/adrinjalali/cpython/pull/4) | the GC marks in place and never reorders | 0.27 s | 0.27 / 0.27 s | GCs 6-23% slower on ordered heaps | `pixi run build-cpython main main/non-moving-mark` |
| [tp-alloc](patches/main/tp-alloc) | [#6](https://github.com/adrinjalali/cpython/pull/6) | calls C subclasses' `tp_alloc` again (the separate bug) | | | none | `pixi run build-cpython main main/tp-alloc` |

revive-in-address-order is the most general; gc-api on top of it would keep the first
collection fast as well (not measured together). gc-api, revive-in-address-order and tp-alloc are also backported, in
`patches/3.15`, `patches/3.14` and `patches/3.13` (e.g. `pixi run build-cpython v3.14.10
3.14/revive-in-address-order`), with the same effect (`results/backports-gc.txt`). Every
patch adds tests that fail without it, and passes the set/GC suites on release builds,
plus `-R 3:3` debug and free-threaded builds where they apply (`results/backports-tests*.txt`,
and each PR). Other GC
workloads: `results/main-gc-compare.txt`; per-call costs: `results/main-instructions.txt`.

## Why not revert gh-152235

It fixes two bugs. On free-threaded builds another thread can reach the half-built set
through `gc.get_objects()` and read it while it resizes (3.14.6t: every round, sometimes
a segfault; `pixi run -e ft3146 race`). With the GIL, a frozenset hashed while half-built
caches a wrong hash (76/76 broken on 3.14.6, none on 3.14.10; `pixi run -e py3146 gil`).

## Reproducing

```sh
pixi run -e py31410 perf          # stock 3.14.10: set constructors against a baseline
pixi run -e py3146 perf           # 3.14.6, before the change
pixi run -e py31410 other-types   # other containers and patterns
pixi run build-cpython v3.14.10 3.14/revive-in-address-order   # a patched build (linux-64)
.scratch/build/v3.14.10-revive-in-address-order/python repro/other_types.py
```

Each script says which interpreter and patch set it runs on, and prints each row as it
measures it, with a verdict against a baseline. Environments: py310 py312 py31314
py31318 py3146 py31410 py315, ft3146 ft31410 (free-threaded), pd3146 pd31410 (pandas).
`build-cpython REF [PATCHSET] [MODE]`: REF is `main` (commit `4497fe9889`, which
`patches/main` apply to), a tag or a commit; PATCHSET a directory under `patches/` or
`none`; MODE release, debug, ft or ft-debug.

One x86-64 machine (AMD EPYC Genoa); source builds with GCC 15.3, `-O3`, no PGO. Every
raw number is in `results/`. Prepared with help from an AI assistant (Claude).
