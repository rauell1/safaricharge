# SafariCharge — Rollback Strategy & Snapshot Log

This file tracks all rollback points (branches + tags) created in the repo.
After every major change, a new snapshot is added here — **old snapshots are never deleted**.

---

## Rollback Protocol

After every major change (bug fix, feature merge, refactor), a versioned rollback branch is created:

```
rollback/<topic>-<YYYY-MM-DD>
```

Each branch is pinned to the exact commit SHA at the time of creation.
Snapshots are cumulative — restore any prior state at any time.

### How to Roll Back to Any Snapshot

#### Option 1: View / Test (Non-destructive)
```bash
git fetch origin
git checkout rollback/<name>
```
Return to main:
```bash
git checkout main
```

#### Option 2: Create a Working Branch from Snapshot
```bash
git checkout -b restore/<name> rollback/<name>
```

#### Option 3: Restore main to a Snapshot (Destructive)
⚠️ **Warning**: This rewrites `main`. Always confirm intent before running.
```bash
git fetch origin
git checkout main
git reset --hard origin/rollback/<name>
git push origin main --force
```

#### Option 4: Restore Specific Files Only
```bash
git checkout rollback/<name> -- src/path/to/file.ts
```

---

## Snapshot Log

> Snapshots are listed newest-first. Never remove entries from this table.

| # | Branch | Pinned Commit | Description | Date |
|---|--------|--------------|-------------|------|
| 521 | `rollback/docs-auto-regenerate-codebase-map-md-s-2027-01-02-f7c818d` | `f7c818d` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2027-01-02 |
| 520 | `rollback/docs-auto-regenerate-codebase-map-md-s-2027-01-01-a55e952` | `a55e952` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2027-01-01 |
| 519 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-31-eceeae0` | `eceeae0` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-12-31 |
| 518 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-30-e6db798` | `e6db798` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-12-30 |
| 517 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-29-c56ecba` | `c56ecba` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-12-29 |
| 516 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-28-8264fd8` | `8264fd8` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-12-28 |
| 515 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-27-abffb8e` | `abffb8e` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-12-27 |
| 514 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-26-49ee375` | `49ee375` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-12-26 |
| 513 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-25-5961c9f` | `5961c9f` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-12-25 |
| 512 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-24-7693cd6` | `7693cd6` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-12-24 |
| 511 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-23-fb52433` | `fb52433` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-12-23 |
| 510 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-22-66034bc` | `66034bc` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-12-22 |
| 509 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-21-c15556c` | `c15556c` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-12-21 |
| 508 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-20-9769bab` | `9769bab` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-12-20 |
| 507 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-19-d06bdd4` | `d06bdd4` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-12-19 |
| 506 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-18-63f1c92` | `63f1c92` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-12-18 |
| 505 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-17-1619658` | `1619658` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-12-17 |
| 504 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-16-1d317f9` | `1d317f9` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-12-16 |
| 503 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-15-3368829` | `3368829` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-12-15 |
| 502 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-14-5a21c81` | `5a21c81` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-12-14 |
| 501 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-13-02ba4de` | `02ba4de` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-12-13 |
| 500 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-12-aaeaa13` | `aaeaa13` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-12-12 |
| 499 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-11-4cfdd2c` | `4cfdd2c` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-12-11 |
| 498 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-10-97c7c79` | `97c7c79` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-12-10 |
| 497 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-09-ebcfbab` | `ebcfbab` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-12-09 |
| 496 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-08-70cec47` | `70cec47` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-12-08 |
| 495 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-07-163cc02` | `163cc02` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-12-07 |
| 494 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-06-4a26f29` | `4a26f29` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-12-06 |
| 493 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-05-717f511` | `717f511` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-12-05 |
| 492 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-04-f8b65c0` | `f8b65c0` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-12-04 |
| 491 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-03-4bfb7bd` | `4bfb7bd` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-12-03 |
| 490 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-01-e2adaf6` | `e2adaf6` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-12-01 |
| 489 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-30-547fe52` | `547fe52` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-11-30 |
| 488 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-29-9dfd367` | `9dfd367` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-11-29 |
| 487 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-28-458c8f3` | `458c8f3` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-11-28 |
| 486 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-27-929fdee` | `929fdee` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-11-27 |
| 485 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-26-8b558db` | `8b558db` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-11-26 |
| 484 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-25-f000cad` | `f000cad` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-11-25 |
| 483 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-24-c1a71c4` | `c1a71c4` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-11-24 |
| 482 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-23-e200840` | `e200840` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-11-23 |
| 481 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-22-54561e7` | `54561e7` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-11-22 |
| 480 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-21-7927069` | `7927069` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-11-21 |
| 479 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-20-51fd618` | `51fd618` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-11-20 |
| 478 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-19-fc6c34b` | `fc6c34b` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-11-19 |
| 477 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-18-5a1e353` | `5a1e353` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-11-18 |
| 476 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-17-3a8ac58` | `3a8ac58` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-11-17 |
| 475 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-16-43bb16c` | `43bb16c` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-11-16 |
| 474 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-15-56417c9` | `56417c9` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-11-15 |
| 473 | `rollback/feat-port-stimapulse-v2-tariffs-season-2026-11-14-ad93717` | `ad93717` | feat: port StimaPulse V2 tariffs, seasonal dispatch, sizing, reports, heatmap, scenarios, MCP & telemetry (v2.3.0) (40f +4909/-222) | 2026-11-14 |
| 472 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-14-1042ab0` | `1042ab0` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-11-14 |
| 471 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-13-07ed6a1` | `07ed6a1` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-11-13 |
| 470 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-12-ca32f34` | `ca32f34` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +380/-385) | 2026-11-12 |
| 469 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-11-9a2acd6` | `9a2acd6` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-11-11 |
| 468 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-10-279eba5` | `279eba5` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-11-10 |
| 467 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-09-8cf99c0` | `8cf99c0` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-11-09 |
| 466 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-08-4835c9e` | `4835c9e` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-11-08 |
| 465 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-07-e0845c9` | `e0845c9` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-11-07 |
| 464 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-06-6501c5f` | `6501c5f` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-11-06 |
| 463 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-05-94172c5` | `94172c5` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-11-05 |
| 462 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-04-22d565c` | `22d565c` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-11-04 |
| 461 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-03-235647d` | `235647d` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-11-03 |
| 460 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-02-dde44de` | `dde44de` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-11-02 |
| 459 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-01-948ea1f` | `948ea1f` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-11-01 |
| 458 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-31-bf1c481` | `bf1c481` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-10-31 |
| 457 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-30-5b308bd` | `5b308bd` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-10-30 |
| 456 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-29-cdb9f2a` | `cdb9f2a` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-10-29 |
| 455 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-28-d41f9b6` | `d41f9b6` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-10-28 |
| 454 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-27-77f674d` | `77f674d` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-10-27 |
| 453 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-26-96daffd` | `96daffd` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-10-26 |
| 452 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-25-7482948` | `7482948` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-10-25 |
| 451 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-24-3e40604` | `3e40604` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-10-24 |
| 450 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-23-a2de61d` | `a2de61d` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-10-23 |
| 449 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-22-a39254b` | `a39254b` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-10-22 |
| 448 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-21-96f027b` | `96f027b` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-10-21 |
| 447 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-20-1507b3f` | `1507b3f` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-10-20 |
| 446 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-19-f8ab038` | `f8ab038` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-10-19 |
| 445 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-18-464ce0b` | `464ce0b` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-10-18 |
| 444 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-17-8eb1df0` | `8eb1df0` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-10-17 |
| 443 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-16-59b714b` | `59b714b` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-10-16 |
| 442 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-15-b16c2aa` | `b16c2aa` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-10-15 |
| 441 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-14-0f34b09` | `0f34b09` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-10-14 |
| 440 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-13-77b3683` | `77b3683` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-10-13 |
| 439 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-12-883ad92` | `883ad92` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-10-12 |
| 438 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-11-e9cf10a` | `e9cf10a` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-10-11 |
| 437 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-10-3bcb0cb` | `3bcb0cb` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-10-10 |
| 436 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-09-75477f0` | `75477f0` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-10-09 |
| 435 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-08-844f077` | `844f077` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-10-08 |
| 434 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-07-85429ab` | `85429ab` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-10-07 |
| 433 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-06-4be166a` | `4be166a` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-10-06 |
| 432 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-05-5ab370d` | `5ab370d` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-10-05 |
| 431 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-04-d334e01` | `d334e01` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-10-04 |
| 430 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-03-254203d` | `254203d` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-10-03 |
| 429 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-02-b54d143` | `b54d143` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-10-02 |
| 428 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-01-f40ca5f` | `f40ca5f` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-10-01 |
| 427 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-30-f1f8f40` | `f1f8f40` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-09-30 |
| 426 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-29-5d02b48` | `5d02b48` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-09-29 |
| 425 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-28-330a2d8` | `330a2d8` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-09-28 |
| 424 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-27-06ecbef` | `06ecbef` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-09-27 |
| 423 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-26-10cca65` | `10cca65` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-09-26 |
| 422 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-25-8f9cb11` | `8f9cb11` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-09-25 |
| 421 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-24-272a74b` | `272a74b` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-09-24 |
| 420 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-23-432469b` | `432469b` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-09-23 |
| 419 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-22-9dd8548` | `9dd8548` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-09-22 |
| 418 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-21-ad366c5` | `ad366c5` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-09-21 |
| 417 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-20-eaed670` | `eaed670` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-09-20 |
| 416 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-19-9bc6129` | `9bc6129` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-09-19 |
| 415 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-18-84fe7d4` | `84fe7d4` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-09-18 |
| 414 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-17-39be550` | `39be550` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-09-17 |
| 413 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-16-5fb1035` | `5fb1035` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-09-16 |
| 412 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-15-0ca2507` | `0ca2507` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-09-15 |
| 411 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-14-27c6a2d` | `27c6a2d` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-09-14 |
| 410 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-13-b9bcae1` | `b9bcae1` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-09-13 |
| 409 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-12-01e23f6` | `01e23f6` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-09-12 |
| 408 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-11-cb51145` | `cb51145` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-09-11 |
| 407 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-10-002d9c8` | `002d9c8` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-09-10 |
| 406 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-09-d316ca2` | `d316ca2` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-09-09 |
| 405 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-08-f253c37` | `f253c37` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-09-08 |
| 404 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-07-9bbd3d7` | `9bbd3d7` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-09-07 |
| 403 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-06-de95509` | `de95509` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-09-06 |
| 402 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-05-7f74f74` | `7f74f74` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-09-05 |
| 401 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-04-680d16b` | `680d16b` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-09-04 |
| 400 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-03-395232d` | `395232d` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-09-03 |
| 399 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-02-5516e93` | `5516e93` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-09-02 |
| 398 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-01-5709263` | `5709263` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-09-01 |
| 397 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-31-2d593ca` | `2d593ca` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-08-31 |
| 396 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-30-1382fa3` | `1382fa3` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-08-30 |
| 395 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-29-e011e2c` | `e011e2c` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-08-29 |
| 394 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-28-2d512ef` | `2d512ef` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-08-28 |
| 393 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-27-cff5532` | `cff5532` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-08-27 |
| 392 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-26-fc558af` | `fc558af` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-08-26 |
| 391 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-25-bc973b6` | `bc973b6` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-08-25 |
| 390 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-24-7e22ee4` | `7e22ee4` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-08-24 |
| 389 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-23-7d88396` | `7d88396` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-08-23 |
| 388 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-22-2ab713f` | `2ab713f` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-08-22 |
| 387 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-21-5591533` | `5591533` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-08-21 |
| 386 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-20-28ceab3` | `28ceab3` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-08-20 |
| 385 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-19-1669534` | `1669534` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-08-19 |
| 384 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-18-80b3dc7` | `80b3dc7` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-08-18 |
| 383 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-17-52560b3` | `52560b3` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-08-17 |
| 382 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-16-1f07379` | `1f07379` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-08-16 |
| 381 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-15-df8534f` | `df8534f` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-08-15 |
| 380 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-14-5b6933a` | `5b6933a` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-08-14 |
| 379 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-13-60a4f33` | `60a4f33` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-08-13 |
| 378 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-12-2a05033` | `2a05033` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-08-12 |
| 377 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-11-e67cf21` | `e67cf21` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-08-11 |
| 376 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-10-ebf1375` | `ebf1375` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-08-10 |
| 375 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-09-96a6102` | `96a6102` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-08-09 |
| 374 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-08-1ef28d2` | `1ef28d2` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-08-08 |
| 373 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-07-2a3c05a` | `2a3c05a` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-08-07 |
| 372 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-06-25cd053` | `25cd053` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-08-06 |
| 371 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-05-e38ff69` | `e38ff69` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-08-05 |
| 370 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-04-c6bfe22` | `c6bfe22` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-08-04 |
| 369 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-03-bf1f5b1` | `bf1f5b1` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-08-03 |
| 368 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-02-a3d87d1` | `a3d87d1` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-08-02 |
| 367 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-01-535831c` | `535831c` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-08-01 |
| 366 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-31-1681907` | `1681907` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-07-31 |
| 365 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-30-274ae40` | `274ae40` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-07-30 |
| 364 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-29-b25192a` | `b25192a` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-07-29 |
| 363 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-28-e972918` | `e972918` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-07-28 |
| 362 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-27-ba7abf5` | `ba7abf5` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-07-27 |
| 361 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-26-044ca49` | `044ca49` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-07-26 |
| 360 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-25-d876a52` | `d876a52` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-07-25 |
| 359 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-24-60702d9` | `60702d9` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-07-24 |
| 358 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-23-3b8ba2b` | `3b8ba2b` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-07-23 |
| 357 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-22-15357c7` | `15357c7` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-07-22 |
| 356 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-21-d40fcb2` | `d40fcb2` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-07-21 |
| 355 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-20-a8bf0a1` | `a8bf0a1` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-07-20 |
| 354 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-19-bf3054b` | `bf3054b` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-07-19 |
| 353 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-18-3fc6eea` | `3fc6eea` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-07-18 |
| 352 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-17-54810b8` | `54810b8` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-07-17 |
| 351 | `rollback/fix-auth-access-and-align-africa-landi-2026-07-16-811abf4` | `811abf4` | fix auth access and align Africa landing page (13f +132/-205) | 2026-07-16 |
| 350 | `rollback/feat-ui-revamp-phase-4-sizing-onboardi-2026-07-16-d55e623` | `d55e623` | feat(ui): revamp phase 4 - sizing + onboarding/site-setup alignment (6f +78/-88) | 2026-07-16 |
| 349 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-16-3e432a5` | `3e432a5` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-07-16 |
| 348 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-15-c756c49` | `c756c49` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-07-15 |
| 347 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-14-192d292` | `192d292` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-07-14 |
| 346 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-13-bf328a7` | `bf328a7` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-07-13 |
| 345 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-12-fcd154f` | `fcd154f` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-07-12 |
| 344 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-11-c6e4a39` | `c6e4a39` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-07-11 |
| 343 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-10-b821431` | `b821431` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-07-10 |
| 342 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-09-9984e8c` | `9984e8c` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-07-09 |
| 341 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-08-48a6a3c` | `48a6a3c` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-07-08 |
| 340 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-07-26054dd` | `26054dd` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-07-07 |
| 339 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-06-0685d38` | `0685d38` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-07-06 |
| 338 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-05-454731c` | `454731c` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-07-05 |
| 337 | `rollback/feat-analytics-add-google-analytics-4-2026-07-04-3a86510` | `3a86510` | feat(analytics): add Google Analytics 4 (gtag.js) (3f +30/-3) | 2026-07-04 |
| 336 | `rollback/fix-seo-dedupe-titles-fix-demo-sub-pag-2026-07-04-c843f7f` | `c843f7f` | fix(seo): dedupe titles, fix demo sub-page canonicals, add llms.txt (8f +222/-4) | 2026-07-04 |
| 335 | `rollback/refactor-routes-remove-orphaned-energy-2026-07-04-8618f8b` | `8618f8b` | refactor(routes): remove orphaned /energy-intelligence standalone route (4f +2/-22) | 2026-07-04 |
| 334 | `rollback/feat-seo-implement-and-update-json-ld-2026-07-04-c424713` | `c424713` | feat(seo): implement and update JSON-LD structured data (7f +349/-112) | 2026-07-04 |
| 333 | `rollback/fix-demo-sync-inverter-hardware-select-2026-07-04-bd8c64e` | `bd8c64e` | fix(demo): sync inverter hardware selection live to the system diagram (3f +52/-31) | 2026-07-04 |
| 332 | `rollback/fix-seo-allow-public-crawler-unauthent-2026-07-04-a41ae5e` | `a41ae5e` | fix(seo): allow public crawler/unauthenticated access to /demo and /demo/* to resolve sitemap noindex leaks (1f +2/-1) | 2026-07-04 |
| 331 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-04-c35f380` | `c35f380` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-07-04 |
| 330 | `rollback/feat-physics-wire-real-world-sizing-en-2026-07-04-3f737d7` | `3f737d7` | feat(physics): wire real-world sizing-engine data into the live simulation (7f +146/-11) | 2026-07-04 |
| 329 | `rollback/chore-scope-dev-auth-bypass-to-localho-2026-07-04-84d7b40` | `84d7b40` | chore: scope dev auth bypass to localhost, lint script fixes (3f +8/-8) | 2026-07-04 |
| 328 | `rollback/feat-sizing-replace-direct-kw-entry-sl-2026-07-04-30d08ab` | `30d08ab` | feat(sizing): replace Direct kW Entry slider with a number input (1f +8/-8) | 2026-07-04 |
| 327 | `rollback/docs-auto-regenerate-readme-md-skip-ci-2026-07-03-969e30c` | `969e30c` | docs(auto): regenerate README.md [skip ci] (1f +2/-0) | 2026-07-03 |
| 326 | `rollback/fix-sizing-fix-real-grid-overlap-bug-i-2026-07-03-532bd66` | `532bd66` | fix(sizing): fix real grid overlap bug in Load-Based Sizing fields (1f +1/-1) | 2026-07-03 |
| 325 | `rollback/fix-mobile-prevent-ios-auto-zoom-on-fo-2026-07-03-c1a3b71` | `c1a3b71` | fix(mobile): prevent iOS auto-zoom-on-focus from scrambling layout (1f +17/-0) | 2026-07-03 |
| 324 | `rollback/fix-sizing-repair-bom-financial-formul-2026-07-03-0641eba` | `0641eba` | fix(sizing): repair BOM/financial formula parity and polish page UI (10f +443/-111) | 2026-07-03 |
| 323 | `rollback/security-restrict-auth-and-signup-to-r-2026-07-03-dde6d61` | `dde6d61` | security: restrict auth and signup to royokola3@gmail.com (6f +48/-6) | 2026-07-03 |
| 322 | `rollback/feat-sizing-migrate-catalogs-to-supaba-2026-07-03-517cab4` | `517cab4` | feat(sizing): migrate catalogs to Supabase and rebuild engine to match updated Excel model (15f +2171/-927) | 2026-07-03 |
| 321 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-03-591f26a` | `591f26a` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-07-03 |
| 320 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-02-eff04b6` | `eff04b6` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-07-02 |
| 319 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-01-5dc6e99` | `5dc6e99` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-07-01 |
| 318 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-30-d21c521` | `d21c521` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-06-30 |
| 317 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-29-3e298f6` | `3e298f6` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-06-29 |
| 316 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-28-3619900` | `3619900` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-06-28 |
| 315 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-27-141a04f` | `141a04f` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-06-27 |
| 314 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-26-5733394` | `5733394` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-06-26 |
| 313 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-25-039dfc0` | `039dfc0` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-06-25 |
| 312 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-24-60786a9` | `60786a9` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-06-24 |
| 311 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-23-1dea94a` | `1dea94a` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-06-23 |
| 310 | `rollback/merge-branch-main-of-github-com-rauell-2026-06-22-88b01f8` | `88b01f8` | Merge branch 'main' of github.com:rauell1/safaricharge (3f +18/-3) | 2026-06-22 |
| 309 | `rollback/style-brand-redesign-all-pages-for-lig-2026-06-22-50f6a08` | `50f6a08` | style(brand): redesign all pages for light-mode consistency, improve transitions, unify footer logo, and enforce dashboard auth gating (8f +169/-152) | 2026-06-22 |
| 308 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-22-9eebb41` | `9eebb41` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-06-22 |
| 307 | `rollback/fix-sizing-audit-solarcalculator-again-2026-06-22-b879d48` | `b879d48` | fix(sizing): audit solarCalculator against Excel and surface engineering warnings (2f +74/-39) | 2026-06-22 |
| 306 | `rollback/docs-add-comprehensive-readme-with-arc-2026-06-22-2db868c` | `2db868c` | docs: add comprehensive README with architecture diagrams and update CLAUDE.md (2f +426/-272) | 2026-06-22 |
| 305 | `rollback/style-brand-use-infinity-cycle-logo-co-2026-06-22-4faab22` | `4faab22` | style(brand): use infinity cycle logo consistently across website (1f +1/-1) | 2026-06-22 |
| 304 | `rollback/feat-ux-add-simple-advanced-simulation-2026-06-21-c2ddaae` | `c2ddaae` | feat(ux): add Simple/Advanced simulation mode toggle with new dashboard (3f +674/-31) | 2026-06-21 |
| 303 | `rollback/feat-simulation-add-parametric-dispatc-2026-06-21-0f95241` | `0f95241` | feat(simulation): add Parametric Dispatch Panel to simulation accordion (2f +403/-0) | 2026-06-21 |
| 302 | `rollback/feat-integrate-parametric-sizing-engin-2026-06-21-2541a3a` | `2541a3a` | feat: integrate Parametric Sizing Engine at /sizing (8f +3066/-1) | 2026-06-21 |
| 301 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-21-28f7060` | `28f7060` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-06-21 |
| 300 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-20-6de2ae7` | `6de2ae7` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-06-20 |
| 299 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-19-deaea27` | `deaea27` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-06-19 |
| 298 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-18-3f190a0` | `3f190a0` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-06-18 |
| 297 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-17-5fb16e1` | `5fb16e1` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-06-17 |
| 296 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-16-ff5f236` | `ff5f236` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-06-16 |
| 295 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-15-bdb2dea` | `bdb2dea` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-06-15 |
| 294 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-14-8ffcb90` | `8ffcb90` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-06-14 |
| 293 | `rollback/docs-auto-regenerate-readme-md-skip-ci-2026-06-13-d0b6b3c` | `d0b6b3c` | docs(auto): regenerate README.md [skip ci] (1f +2/-0) | 2026-06-13 |
| 292 | `rollback/docs-auto-regenerate-readme-md-skip-ci-2026-06-13-becfdae` | `becfdae` | docs(auto): regenerate README.md [skip ci] (1f +2/-0) | 2026-06-13 |
| 291 | `rollback/fix-seo-allow-crawlers-through-middlew-2026-06-13-5093a6f` | `5093a6f` | fix(seo): allow crawlers through middleware to sitemap, robots, and OG image (1f +12/-2) | 2026-06-13 |
| 290 | `rollback/chore-seo-add-bing-webmaster-tools-ver-2026-06-13-9abee6e` | `9abee6e` | chore(seo): add Bing Webmaster Tools verification meta tag (1f +3/-0) | 2026-06-13 |
| 289 | `rollback/chore-seo-add-google-search-console-ve-2026-06-13-003af66` | `003af66` | chore(seo): add Google Search Console verification meta tag (1f +3/-0) | 2026-06-13 |
| 288 | `rollback/feat-seo-add-sitemap-robots-txt-og-ima-2026-06-13-3c66c4d` | `3c66c4d` | feat(seo): add sitemap, robots.txt, OG image, per-page metadata, and JSON-LD (7f +580/-14) | 2026-06-13 |
| 287 | `rollback/chore-add-bing-and-google-site-verific-2026-06-13-5168d4d` | `5168d4d` | chore: add Bing and Google site verification files; fix dashboard blocking overlay (2f +5/-0) | 2026-06-13 |
| 286 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-13-988f09b` | `988f09b` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-06-13 |
| 285 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-12-23bcc0a` | `23bcc0a` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-06-12 |
| 284 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-11-1d37154` | `1d37154` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-06-11 |
| 283 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-10-e08bf3b` | `e08bf3b` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-06-10 |
| 282 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-09-2345c7a` | `2345c7a` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-06-09 |
| 281 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-08-ee6a43f` | `ee6a43f` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-06-08 |
| 280 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-07-04c235d` | `04c235d` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-06-07 |
| 279 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-06-d34fe3a` | `d34fe3a` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-06-06 |
| 278 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-05-f613ea7` | `f613ea7` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-06-05 |
| 277 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-04-14c40b2` | `14c40b2` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-06-04 |
| 276 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-03-2797d7d` | `2797d7d` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-06-03 |
| 275 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-02-9800d87` | `9800d87` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-06-02 |
| 274 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-01-ea15a9f` | `ea15a9f` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-06-01 |
| 273 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-31-88bfae2` | `88bfae2` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-05-31 |
| 272 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-30-9142b09` | `9142b09` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-05-30 |
| 271 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-29-551edee` | `551edee` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-05-29 |
| 270 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-28-6377262` | `6377262` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-05-28 |
| 269 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-27-4910114` | `4910114` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-05-27 |
| 268 | `rollback/fix-layout-correct-justifycontent-inli-2026-05-27-04b9930` | `04b9930` | fix(layout): correct justifyContent inline-style value in onboarding header and add cache-busting version query to vector logo (2f +2/-2) | 2026-05-27 |
| 267 | `rollback/fix-nav-resolve-unresponsive-admin-con-2026-05-27-0258627` | `0258627` | fix(nav): resolve unresponsive admin console button & restore activeSection highlighting on export page (2f +14/-2) | 2026-05-27 |
| 266 | `rollback/fix-restore-physical-simulation-sideba-2026-05-27-4976141` | `4976141` | fix: restore Physical Simulation sidebar navigation tab & upgrade BrandLogo with vector graphics and dynamic hover effects (2f +5/-4) | 2026-05-27 |
| 265 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-26-a2bcd0f` | `a2bcd0f` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-05-26 |
| 264 | `rollback/revert-fix-auth-whitelist-login-signup-2026-05-25-7101d2f` | `7101d2f` | Revert "fix(auth): whitelist login, signup, forgot-password, reset-password, and api optimize/forecast in middleware" (1f +1/-3) | 2026-05-25 |
| 263 | `rollback/fix-auth-whitelist-login-signup-forgot-2026-05-25-4f3e629` | `4f3e629` | fix(auth): whitelist login, signup, forgot-password, reset-password, and api optimize/forecast in middleware (1f +3/-1) | 2026-05-25 |
| 262 | `rollback/feat-implement-scientific-sizing-coinc-2026-05-25-bd01064` | `bd01064` | feat: implement scientific sizing coincidence, poisson ev queueing, rainflow lcos fatigue, and astronomical horizon shading (phase 2) (12f +438/-89) | 2026-05-25 |
| 261 | `rollback/refactor-simplify-dashboard-app-shell-2026-05-25-65fd596` | `65fd596` | refactor: simplify dashboard app shell and navigation sidebar to 5 tabs, combine sizing and financial panels, delete redundant sub-routes, and integrate onboarding tour (13f +533/-1512) | 2026-05-25 |
| 260 | `rollback/feat-enhance-powerbi-data-collection-i-2026-05-25-abde1f9` | `abde1f9` | feat: enhance PowerBI data collection & implement PVsyst-style geographical run history restoration (7f +623/-39) | 2026-05-25 |
| 259 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-25-21f2e50` | `21f2e50` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-05-25 |
| 258 | `rollback/fix-persist-microgrid-site-profile-onb-2026-05-25-c0658a2` | `c0658a2` | fix: persist microgrid site profile onboarding state in global store to prevent page resets on sidebar navigation (2f +18/-7) | 2026-05-25 |
| 257 | `rollback/fix-remove-all-pricing-sections-pages-2026-05-25-cbddaa3` | `cbddaa3` | fix: remove all pricing sections, pages, and subscription plan tiers, making the entire site 100% free (4f +16/-503) | 2026-05-25 |
| 256 | `rollback/fix-integrate-location-based-project-s-2026-05-25-ea4e4d7` | `ea4e4d7` | fix: integrate location-based project saving, dynamic solar calculations, and loading on scenarios dashboard (4f +153/-12) | 2026-05-25 |
| 255 | `rollback/fix-restore-login-signup-bypass-in-mid-2026-05-25-4c2cb8f` | `4c2cb8f` | fix: restore login/signup bypass in middleware and optimize onboarding wizard loading (2f +30/-7) | 2026-05-25 |
| 254 | `rollback/fix-eliminate-blocking-null-state-that-2026-05-24-b49e610` | `b49e610` | fix: eliminate blocking null state that made dashboard buttons unclickable (1f +6/-13) | 2026-05-24 |
| 253 | `rollback/fix-restore-semantic-max-w-widths-brok-2026-05-24-2b14c2f` | `2b14c2f` | fix: restore semantic max-w-* widths broken by Tailwind v4 + custom spacing (4f +58/-14) | 2026-05-24 |
| 252 | `rollback/fix-restore-horizontal-layout-by-follo-2026-05-24-171861d` | `171861d` | fix: restore horizontal layout by following standard shadcn sidebar pattern (1f +40/-50) | 2026-05-24 |
| 251 | `rollback/merge-pull-request-261-from-rauell1-co-2026-05-24-bf02016` | `bf02016` | Merge pull request #261 from rauell1/copilot/fix-wrapper-issue (4f +57/-3) | 2026-05-24 |
| 250 | `rollback/fix-resolve-horizontal-layout-squeezin-2026-05-24-9fb713a` | `9fb713a` | fix: resolve horizontal layout squeezing on onboarding wizard using fullscreen fixed centering layout (1f +94/-68) | 2026-05-24 |
| 249 | `rollback/feat-split-brand-logo-letters-into-hig-2026-05-24-3ab285e` | `3ab285e` | feat: split brand logo letters into highly responsive vector HTML and introduce inline dashboard site-setup location onboarding (3f +381/-37) | 2026-05-24 |
| 248 | `rollback/feat-replace-brand-logo-and-favicon-wi-2026-05-24-ebac310` | `ebac310` | feat: replace brand logo and favicon with new infinity loop assets (8f +6/-6) | 2026-05-24 |
| 247 | `rollback/feat-replace-logo-with-simplified-flat-2026-05-24-7fa8a0c` | `7fa8a0c` | feat: replace logo with simplified flat transparent SVG giraffe mark (1f +34/-51) | 2026-05-24 |
| 246 | `rollback/feat-add-configuration-and-version-fil-2026-05-24-6af4785` | `6af4785` | feat: add configuration and version files for Supabase integration (10f +15/-0) | 2026-05-24 |
| 245 | `rollback/merge-pull-request-260-from-rauell1-co-2026-05-24-1b896f5` | `1b896f5` | Merge pull request #260 from rauell1/copilot/update-logo-usage-to-brandlogo (5f +3/-4) | 2026-05-24 |
| 244 | `rollback/feat-implement-secure-client-side-sign-2026-05-24-3434083` | `3434083` | feat: implement secure client-side sign-out in both standard and admin sidebars (2f +56/-2) | 2026-05-24 |
| 243 | `rollback/feat-completely-remove-unauthenticated-2026-05-24-5b27e5b` | `5b27e5b` | feat: completely remove unauthenticated demo access and enforce login (3f +16/-36) | 2026-05-24 |
| 242 | `rollback/feat-secure-multi-admin-sidebar-consol-2026-05-24-a3218a3` | `a3218a3` | feat: secure multi-admin sidebar console toggle and seeder (5f +103/-36) | 2026-05-24 |
| 241 | `rollback/fix-resolve-login-redirect-freeze-usin-2026-05-24-d915e3b` | `d915e3b` | fix: resolve login redirect freeze using window.location.assign (1f +2/-2) | 2026-05-24 |
| 240 | `rollback/chore-remove-github-links-from-landing-2026-05-24-b24b26a` | `b24b26a` | chore: remove github links from landing page header and footer (1f +0/-12) | 2026-05-24 |
| 239 | `rollback/feat-allow-administrative-access-to-mo-2026-05-24-6e5431f` | `6e5431f` | feat: allow administrative access to monitoring dashboard and add Main Site & Monitoring Dashboard buttons to admin console (2f +13/-5) | 2026-05-24 |
| 238 | `rollback/feat-simplify-login-page-to-remove-app-2026-05-24-586078b` | `586078b` | feat: simplify login page to remove Apple/Google OAuth, integrate forgot password recovery flow, and add self-healing admin password sync (2f +145/-98) | 2026-05-24 |
| 237 | `rollback/chore-remove-temporary-database-cleari-2026-05-24-e716900` | `e716900` | chore: remove temporary database clearing endpoint for security (1f +0/-50) | 2026-05-24 |
| 236 | `rollback/feat-resolve-edge-middleware-randomuui-2026-05-24-bdbbc47` | `bdbbc47` | feat: resolve edge middleware randomUUID crash, add admin landing redirection link, implement site config loading and simulation run saving (5f +292/-9) | 2026-05-24 |
| 235 | `rollback/feat-implement-login-sign-up-and-app-l-2026-05-24-6d61176` | `6d61176` | feat: implement login, sign-up, and app links on the landing page (1f +57/-14) | 2026-05-24 |
| 234 | `rollback/feat-restore-login-and-signup-portals-2026-05-24-03e6495` | `03e6495` | feat: restore login and signup portals with admin auto-redirection (5f +738/-4) | 2026-05-24 |
| 233 | `rollback/feat-remove-login-system-redirect-unau-2026-05-24-4fee87f` | `4fee87f` | feat: remove login system; redirect unauthenticated users to /landing (18f +14/-997) | 2026-05-24 |
| 232 | `rollback/merge-pull-request-259-from-rauell1-co-2026-05-24-8e2dade` | `8e2dade` | Merge pull request #259 from rauell1/copilot/fix-middleware-proxy-issue (2f +64/-97) | 2026-05-24 |
| 231 | `rollback/feat-security-audit-log-org-scoping-au-2026-05-24-2137ca1` | `2137ca1` | feat(security): audit log, org scoping, auth middleware, and RBAC (5f +569/-2) | 2026-05-24 |
| 230 | `rollback/fix-concurrency-atomic-simulation-save-2026-05-24-b42c555` | `b42c555` | fix(concurrency): atomic simulation saves, scenario rollback, and cache race (4f +436/-221) | 2026-05-24 |
| 229 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-24-d7497cc` | `d7497cc` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] (1f +1/-1) | 2026-05-24 |
| 228 | `rollback/feat-simplify-registration-by-removing-2026-05-24-257e25b` | `257e25b` | feat: simplify registration by removing site details and enable auto-seeding of admin email (5f +121/-75) | 2026-05-24 |
| 227 | `rollback/feat-enforce-email-confirmation-checks-2026-05-24-f2ed12c` | `f2ed12c` | feat: enforce email confirmation checks for routing and authentication (4f +11/-3) | 2026-05-24 |
| 226 | `rollback/fix-add-vercel-environment-naming-fall-2026-05-24-bd70b8e` | `bd70b8e` | fix: add Vercel environment naming fallbacks for Supabase client (6f +13/-13) | 2026-05-24 |
| 225 | `rollback/fix-resolve-typescript-server-client-n-2026-05-24-7562f17` | `7562f17` | fix: resolve TypeScript server client null-safety crashes on Vercel deployment (9f +51/-23) | 2026-05-24 |
| 224 | `rollback/merge-pull-request-258-from-rauell1-co-2026-05-24-af9cd36` | `af9cd36` | Merge pull request #258 from rauell1/copilot/fix-middleware-conflict (2f +12/-33) | 2026-05-24 |
| 223 | `rollback/merge-remote-tracking-branch-origin-ma-2026-05-23-3a70a2f` | `3a70a2f` | Merge remote-tracking branch 'origin/main' (3f +14/-1) | 2026-05-23 |
| 222 | `rollback/merge-remote-tracking-branch-origin-ma-2026-05-23-f598a72` | `f598a72` | Merge remote-tracking branch 'origin/main' (3f +17/-1) | 2026-05-23 |
| 221 | `rollback/merge-remote-tracking-branch-origin-ma-2026-05-23-1638082` | `1638082` | Merge remote-tracking branch 'origin/main' (5f +420/-94) | 2026-05-23 |
| 220 | `rollback/feat-implement-advanced-operator-conso-2026-05-23-ebf24aa` | `ebf24aa` | feat: implement advanced operator console improvements: interactive SVG hovers, real-time Supabase sync logs tab, and write-back configuration override panel (1f +374/-92) | 2026-05-23 |
| 219 | `rollback/fix-make-admin-dashboard-login-credent-2026-05-23-e6e0263` | `e6e0263` | fix: make admin dashboard login credentials validation extremely robust and flexible to prevent typos or field swaps (1f +6/-1) | 2026-05-23 |
| 218 | `rollback/merge-remote-tracking-branch-origin-ma-2026-05-23-fc50ad9` | `fc50ad9` | Merge remote-tracking branch 'origin/main' (3f +37/-15) | 2026-05-23 |
| 217 | `rollback/merge-origin-main-into-feature-branch-2026-05-23-e2bca70` | `e2bca70` | Merge origin/main into feature branch; resolve conflicts (22f +2284/-810) | 2026-05-23 |
| 216 | `rollback/feat-add-real-time-supabase-connection-2026-05-23-9133f08` | `9133f08` | feat: add real-time Supabase connection status check and direct cloud portal link to admin workspace (1f +117/-4) | 2026-05-23 |
| 215 | `rollback/feat-implement-secure-beautiful-backen-2026-05-23-c1bd302` | `c1bd302` | feat: implement secure, beautiful Backend Admin Dashboard layer with microgrid topology flow maps, customizable graphs, raw logs, and A4 reports (4f +1363/-1) | 2026-05-23 |
| 214 | `rollback/refactor-overhaul-safaricharge-physics-2026-05-23-85f3943` | `85f3943` | refactor: Overhaul SafariCharge physics simulation pipeline for accuracy, dynamic soiling, grid frequency coupling, and CV tapering (12f +695/-719) | 2026-05-23 |
| 213 | `rollback/merge-pull-request-257-from-rauell1-co-2026-05-23-925f780` | `925f780` | Merge pull request #257 from rauell1/copilot/fix-invalid-version-entries (1f +17/-0) | 2026-05-23 |
| 212 | `rollback/fix-auth-ai-resolve-next-js-16-duplica-2026-05-23-fa4b668` | `fa4b668` | fix(auth,ai): resolve Next.js 16 duplicate middleware conflict and AI Assistant prerender TypeError (4f +10/-84) | 2026-05-23 |
| 211 | `rollback/fix-ci-failures-typescript-errors-lint-2026-05-23-5e70f20` | `5e70f20` | Fix CI failures: TypeScript errors, lint rules, test path alias (#256) (10f +42/-26) | 2026-05-23 |
| 210 | `rollback/production-release-hardware-specs-secu-2026-05-23-2bd2f7c` | `2bd2f7c` | Production release: hardware specs, security hardening, agent improvements (#255) (16f +1031/-250) | 2026-05-23 |
| 209 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-23-e265115` | `e265115` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] | 2026-05-23 |
| 208 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-22-330c058` | `330c058` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] | 2026-05-22 |
| 207 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-12-c8099e6` | `c8099e6` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] | 2026-05-12 |
| 206 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-11-67191a2` | `67191a2` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] | 2026-05-11 |
| 205 | `rollback/merge-pull-request-254-from-rauell1-co-2026-05-10-cdb3b7e` | `cdb3b7e` | Merge pull request #254 from rauell1/copilot/enhance-solar-simulation-engine | 2026-05-10 |
| 204 | `rollback/feat-wire-real-world-physics-from-cata-2026-05-10-900a10c` | `900a10c` | feat: wire real-world physics from catalog IDs into simulation engine | 2026-05-10 |
| 203 | `rollback/rename-system-type-installation-type-i-2026-05-10-e6e0d1d` | `e6e0d1d` | rename System Type → Installation Type in PV sizing section to reduce UI ambiguity with System Mode simulation control | 2026-05-10 |
| 202 | `rollback/add-setsystemmode-action-to-keep-ui-sy-2026-05-10-5a61fea` | `5a61fea` | Add setSystemMode action to keep UI system type and simulation mode in sync | 2026-05-10 |
| 201 | `rollback/wire-installed-catalog-ids-into-system-2026-05-10-7482d1d` | `7482d1d` | Wire installed catalog IDs into SystemConfiguration, add installed-components summary helper, and feed catalog-based physics into simulation | 2026-05-10 |
| 200 | `rollback/add-useinstalledcomponents-hook-and-ca-2026-05-10-b3c6b41` | `b3c6b41` | Add useInstalledComponents hook and catalog-driven wiring for installed components | 2026-05-10 |
| 199 | `rollback/feat-sim-wire-catalog-datasheet-specs-2026-05-10-99ab6c8` | `99ab6c8` | feat(sim): wire catalog datasheet specs into physics engine | 2026-05-10 |
| 198 | `rollback/feat-add-branddocshub-component-with-t-2026-05-10-89eebfc` | `89eebfc` | feat: add BrandDocsHub component with Tier 1 brand documentation links | 2026-05-10 |
| 197 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-10-07f7b6f` | `07f7b6f` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] | 2026-05-10 |
| 196 | `rollback/real-hardware-specs-from-deye-jinko-da-2026-05-10-909d6f8` | `909d6f8` | Real hardware specs from Deye & Jinko datasheets wired into simulation | 2026-05-10 |
| 195 | `rollback/docs-auto-regenerate-readme-md-skip-ci-2026-05-10-226a27e` | `226a27e` | docs(auto): regenerate README.md [skip ci] | 2026-05-10 |
| 194 | `rollback/africa-inverter-presets-move-config-to-2026-05-10-1849c7c` | `1849c7c` | Africa inverter presets, move config to System Config, add PDF report | 2026-05-10 |
| 193 | `rollback/improve-sld-ac-bus-visibility-configur-2026-05-10-cb1d1f1` | `cb1d1f1` | Improve SLD: AC Bus visibility, configurable EV & inverter panels (#249) | 2026-05-10 |
| 192 | `rollback/docs-auto-regenerate-readme-md-skip-ci-2026-05-09-dfbffcf` | `dfbffcf` | docs(auto): regenerate README.md [skip ci] | 2026-05-09 |
| 191 | `rollback/fix-bugs-improve-ui-location-sync-live-2026-05-10-2be6dcc` | `2be6dcc` | Fix bugs & improve UI: location sync, live nodes, dark mode (#247) | 2026-05-10 |
| 190 | `rollback/merge-pull-request-246-from-rauell1-cl-2026-05-10-889a0db` | `889a0db` | Merge pull request #246 from rauell1/claude/fix-bugs-improve-ui-G0zsr | 2026-05-10 |
| 189 | `rollback/merge-pull-request-245-from-rauell1-cl-2026-05-10-7e34dc3` | `7e34dc3` | Merge pull request #245 from rauell1/claude/fix-bugs-improve-ui-G0zsr | 2026-05-10 |
| 188 | `rollback/merge-pull-request-244-from-rauell1-cl-2026-05-09-f4b8ba5` | `f4b8ba5` | Merge pull request #244 from rauell1/claude/fix-bugs-improve-ui-G0zsr | 2026-05-09 |
| 187 | `rollback/merge-fix-bugs-improve-ui-add-logout-e-2026-05-09-aa37128` | `aa37128` | Merge: fix bugs, improve UI, add logout, enforce mandatory signup | 2026-05-09 |
| 186 | `rollback/merge-pull-request-242-from-rauell1-cl-2026-05-09-83682b1` | `83682b1` | Merge pull request #242 from rauell1/claude/fix-bugs-improve-ui-G0zsr | 2026-05-09 |
| 185 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-09-f14e5dd` | `f14e5dd` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] | 2026-05-09 |
| 184 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-08-190553a` | `190553a` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] | 2026-05-08 |
| 183 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-07-76d01a0` | `76d01a0` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] | 2026-05-07 |
| 182 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-06-610ece3` | `610ece3` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] | 2026-05-06 |
| 181 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-05-68fbdbd` | `68fbdbd` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] | 2026-05-05 |
| 180 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-04-d36adcb` | `d36adcb` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] | 2026-05-04 |
| 179 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-03-2e3d934` | `2e3d934` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] | 2026-05-03 |
| 178 | `rollback/fix-clean-dashboard-mobile-navigation-2026-05-02-d70f295` | `d70f295` | fix: clean dashboard mobile navigation and themed panels | 2026-05-02 |
| 177 | `rollback/fix-complete-pv-sizing-configuration-m-2026-05-02-58f4b1a` | `58f4b1a` | fix: complete pv sizing configuration move | 2026-05-02 |
| 176 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-02-03d0656` | `03d0656` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] | 2026-05-02 |
| 175 | `rollback/fix-normalize-lockfile-for-vercel-inst-2026-05-02-5724279` | `5724279` | fix: normalize lockfile for vercel install | 2026-05-02 |
| 174 | `rollback/fix-resolve-dependency-vulnerabilities-2026-05-02-b6dc6e0` | `b6dc6e0` | fix: resolve dependency vulnerabilities | 2026-05-02 |
| 173 | `rollback/chore-record-branch-cleanup-for-rollba-2026-04-28-bd57230` | `bd57230` | chore: record branch cleanup for rollback reference (2026-04-28) | 2026-04-28 |
| 172 | `rollback/feat-move-pv-sizing-from-navbar-into-s-2026-04-28-0c7a21c` | `0c7a21c` | feat: move PV Sizing from navbar into System Configuration page | 2026-04-28 |
| 171 | `rollback/feat-move-save-scenario-from-navbar-mo-2026-04-28-cdef08f` | `cdef08f` | feat: move Save Scenario from navbar modal into Scenarios page inline section | 2026-04-28 |
| 170 | `rollback/fix-pin-all-radix-portals-to-modal-roo-2026-04-28-43cc568` | `43cc568` | fix: pin all Radix portals to #modal-root at <body> level | 2026-04-28 |
| 169 | `rollback/fix-remove-overflow-x-hidden-and-trans-2026-04-28-52c9631` | `52c9631` | fix: remove overflow-x-hidden and transform-creating wrappers from DashboardLayout | 2026-04-28 |
| 168 | `rollback/fix-move-overflow-x-guard-off-html-bod-2026-04-28-fd45e75` | `fd45e75` | fix: move overflow-x guard off html/body to fix dialog centering | 2026-04-28 |
| 167 | `rollback/fix-resolve-dialog-modal-narrow-strip-2026-04-28-f343af3` | `f343af3` | fix: resolve dialog/modal narrow-strip rendering across all pages | 2026-04-28 |
| 166 | `rollback/fix-sidebar-ai-assistant-item-toggles-2026-04-28-d3a5cef` | `d3a5cef` | fix: sidebar AI Assistant item toggles panel instead of navigating to /ai-assistant | 2026-04-28 |
| 165 | `rollback/feat-add-persistent-floating-ai-button-2026-04-28-83a8f1e` | `83a8f1e` | feat: add persistent floating AI button (FAB) + wire mobile nav AI toggle | 2026-04-28 |
| 164 | `rollback/fix-dialog-z-index-centering-scroll-an-2026-04-28-3758ecf` | `3758ecf` | fix: dialog z-index, centering, scroll, and overflow across all pages | 2026-04-28 |
| 163 | `rollback/fix-patch-alert-dialog-sheet-globals-c-2026-04-28-8b62765` | `8b62765` | fix: patch alert-dialog + sheet + globals.css so ALL shadcn overlay components use project design tokens | 2026-04-28 |
| 162 | `rollback/fix-dialog-background-border-text-toke-2026-04-28-436c0bc` | `436c0bc` | fix: dialog background/border/text tokens — use project CSS vars not shadcn bg-background | 2026-04-28 |
| 161 | `rollback/fix-horizontal-text-alignment-in-popup-2026-04-28-4e0a0bf` | `4e0a0bf` | fix: horizontal text alignment in popups/status bars + remove long hyphens throughout | 2026-04-28 |
| 160 | `rollback/fix-export-horizontal-card-layout-remo-2026-04-28-a6928d1` | `a6928d1` | fix(export): horizontal card layout, remove all em dashes and long hyphens | 2026-04-28 |
| 159 | `rollback/fix-export-remove-pdfmake-xlsx-deps-fi-2026-04-28-1ab8c7d` | `1ab8c7d` | fix(export): remove pdfmake/xlsx deps, fix useSimulationStore 404 — use zero-dep PDF builder + jszip CSV multi-sheet | 2026-04-28 |
| 158 | `rollback/feat-export-page-clean-navbar-fix-popu-2026-04-28-c036e8c` | `c036e8c` | feat: export page, clean navbar, fix popups, graphs zip, multi-sheet CSV | 2026-04-28 |
| 157 | `rollback/feat-floating-ai-button-landing-light-2026-04-28-23140b0` | `23140b0` | feat: floating AI button, landing light mode, full color token compliance | 2026-04-28 |
| 156 | `rollback/fix-toast-only-on-site-leave-seamless-2026-04-28-65961c2` | `65961c2` | fix: toast only on site-leave, seamless nav, strip sidebar descriptions | 2026-04-28 |
| 155 | `rollback/feat-default-light-mode-strict-theme-t-2026-04-28-a144876` | `a144876` | feat: default light mode, strict theme tokens, dark/light toggle in sidebar footer | 2026-04-28 |
| 154 | `rollback/fix-mobile-sliders-icon-auto-sizing-re-2026-04-28-3f3f940` | `3f3f940` | fix: mobile sliders, icon auto-sizing, readability, persistent sim-reset toast | 2026-04-28 |
| 153 | `rollback/fix-mobile-slider-icon-sizing-readabil-2026-04-28-3b264e6` | `3b264e6` | fix: mobile slider, icon sizing, readability, simulation-reset toast notification | 2026-04-28 |
| 152 | `rollback/fix-resolve-turbopack-generic-syntax-e-2026-04-28-37dc261` | `37dc261` | fix: resolve Turbopack generic syntax error in AIAssistant useState | 2026-04-28 |
| 151 | `rollback/feat-light-dark-mode-persistent-ai-pan-2026-04-28-3b9ad56` | `3b9ad56` | feat: light/dark mode, persistent AI panel & faster page transitions | 2026-04-28 |
| 150 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-04-28-78b6c80` | `78b6c80` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] | 2026-04-28 |
| 149 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-04-27-0d642fa` | `0d642fa` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] | 2026-04-27 |
| 148 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-04-26-ebc4abc` | `ebc4abc` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] | 2026-04-26 |
| 147 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-04-25-3d81acd` | `3d81acd` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] | 2026-04-25 |
| 146 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-04-24-e660d4b` | `e660d4b` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] | 2026-04-24 |
| 145 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-04-23-0a061c6` | `0a061c6` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] | 2026-04-23 |
| 144 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-04-22-58a7b62` | `58a7b62` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] | 2026-04-22 |
| 143 | `rollback/merge-branch-main-of-https-github-com-2026-04-21-c31658f` | `c31658f` | Merge branch 'main' of https://github.com/rauell1/safaricharge | 2026-04-21 |
| 142 | `rollback/feat-implement-theme-provider-and-togg-2026-04-21-91244f6` | `91244f6` | feat: implement theme provider and toggle components; update styles for light and dark modes | 2026-04-21 |
| 141 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-04-21-928e688` | `928e688` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] | 2026-04-21 |
| 140 | `rollback/feat-implement-animatedloadingstate-co-2026-04-20-57fafc6` | `57fafc6` | feat: implement AnimatedLoadingState component and refactor loading screens to use it feat: add external upload guard with session storage management feat: enhance DashboardLayout with external upload notifications and state management fix: update DashboardSidebar logo implementation | 2026-04-20 |
| 139 | `rollback/merge-branch-main-of-https-github-com-2026-04-20-2ba304b` | `2ba304b` | Merge branch 'main' of https://github.com/rauell1/safaricharge | 2026-04-20 |
| 138 | `rollback/fix-routes-add-missing-ai-assistant-re-2026-04-20-0fa6f35` | `0fa6f35` | fix(routes): add missing ai-assistant recommendation and configuration pages | 2026-04-20 |
| 137 | `rollback/merge-branch-main-of-https-github-com-2026-04-20-4cdb3f7` | `4cdb3f7` | Merge branch 'main' of https://github.com/rauell1/safaricharge | 2026-04-20 |
| 136 | `rollback/merge-branch-main-of-https-github-com-2026-04-20-d69ba90` | `d69ba90` | Merge branch 'main' of https://github.com/rauell1/safaricharge | 2026-04-20 |
| 135 | `rollback/fix-layout-harden-hero-and-planner-col-2026-04-20-40a5c17` | `40a5c17` | fix(layout): harden hero and planner column widths to prevent text collapse | 2026-04-20 |
| 134 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-04-20-a81706d` | `a81706d` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] | 2026-04-20 |
| 133 | `rollback/merge-branch-main-of-https-github-com-2026-04-20-f6b8a09` | `f6b8a09` | Merge branch 'main' of https://github.com/rauell1/safaricharge | 2026-04-20 |
| 132 | `rollback/merge-branch-main-of-https-github-com-2026-04-20-aea790d` | `aea790d` | Merge branch 'main' of https://github.com/rauell1/safaricharge | 2026-04-20 |
| 131 | `rollback/merge-branch-main-of-https-github-com-2026-04-20-53993a8` | `53993a8` | Merge branch 'main' of https://github.com/rauell1/safaricharge | 2026-04-20 |
| 130 | `rollback/merge-branch-main-of-https-github-com-2026-04-20-b49f481` | `b49f481` | Merge branch 'main' of https://github.com/rauell1/safaricharge | 2026-04-20 |
| 129 | `rollback/feat-refactor-sizingpage-layout-and-in-2026-04-20-e479bc6` | `e479bc6` | feat: Refactor SizingPage layout and introduce new form components | 2026-04-20 |
| 128 | `rollback/docs-auto-regenerate-codebase-map-md-s-2026-04-20-33ad9ef` | `33ad9ef` | docs(auto): regenerate CODEBASE_MAP.md [skip ci] | 2026-04-20 |
| 127 | `rollback/fix-add-packagemanager-field-to-packag-2026-04-19-ad059e8` | `ad059e8` | fix: add packageManager field to package.json | 2026-04-19 |
| 126 | `rollback/refactor-code-structure-for-improved-r-2026-04-19-8c6f6f1` | `8c6f6f1` | Refactor code structure for improved readability and maintainability | 2026-04-19 |
| 125 | `rollback/feat-implement-authentication-middlewa-2026-04-19-a5a5129` | `a5a5129` | feat: implement authentication middleware for session management and user validation | 2026-04-19 |
| 124 | `rollback/fix-remove-flex-direction-column-from-2026-04-18-53841af` | `53841af` | fix: remove flex-direction column from .page-shell to restore horizontal text flow | 2026-04-18 |
| 123 | `rollback/fix-clean-magic-link-login-page-full-v-2026-04-18-9aef114` | `9aef114` | fix: clean magic-link login page — full viewport, no scroll, back-to-home link | 2026-04-18 |
| 122 | `rollback/merge-pull-request-222-from-rauell1-co-2026-04-18-baaa8f8` | `baaa8f8` | Merge pull request #222 from rauell1/copilot/refactor-authentication-system | 2026-04-18 |
| 121 | `rollback/merge-pull-request-221-from-rauell1-co-2026-04-18-d4d8504` | `d4d8504` | Merge pull request #221 from rauell1/codex/fix-sender-email-resend | 2026-04-18 |
| 120 | `rollback/merge-pull-request-220-from-rauell1-co-2026-04-18-a1e884a` | `a1e884a` | Merge pull request #220 from rauell1/codex/fix-login-page-layout-and-dropdown-visibility | 2026-04-18 |
| 119 | `rollback/merge-pull-request-219-from-rauell1-co-2026-04-18-3d6ad98` | `3d6ad98` | Merge pull request #219 from rauell1/codex/fix-ui-login-page | 2026-04-18 |
| 118 | `rollback/merge-pull-request-218-from-rauell1-co-2026-04-18-a693beb` | `a693beb` | Merge pull request #218 from rauell1/copilot/revamp-safaricharge-landing-page | 2026-04-18 |
| 117 | `rollback/merge-pull-request-194-from-rauell1-fi-2026-04-18-2eec621` | `2eec621` | Merge pull request #194 from rauell1/fix/codebase-cleanup-p0-p1 | 2026-04-18 |
| 116 | `rollback/merge-pull-request-217-from-rauell1-co-2026-04-18-2dcacf8` | `2dcacf8` | Merge pull request #217 from rauell1/copilot/fix-damaged-lockfile | 2026-04-18 |
| 115 | `rollback/merge-pull-request-216-from-rauell1-co-2026-04-18-8407f30` | `8407f30` | Merge pull request #216 from rauell1/copilot/add-energy-intelligence-page | 2026-04-18 |
| 114 | `rollback/merge-pull-request-215-from-rauell1-co-2026-04-18-64fd1b6` | `64fd1b6` | Merge pull request #215 from rauell1/copilot/add-financial-modeling-engine | 2026-04-18 |
| 113 | `rollback/merge-pull-request-214-from-rauell1-co-2026-04-18-1f1b43c` | `1f1b43c` | Merge pull request #214 from rauell1/copilot/feat-ev-mobility-simulation-engine | 2026-04-18 |
| 112 | `rollback/merge-pull-request-213-from-rauell1-co-2026-04-18-0f7355e` | `0f7355e` | Merge pull request #213 from rauell1/copilot/add-inverter-simulation-module | 2026-04-18 |
| 111 | `rollback/merge-pull-request-208-from-rauell1-co-2026-04-18-c4b35b4` | `c4b35b4` | Merge pull request #208 from rauell1/copilot/add-battery-simulation-engine | 2026-04-18 |
| 110 | `rollback/merge-pull-request-206-from-rauell1-co-2026-04-18-d27454e` | `d27454e` | Merge pull request #206 from rauell1/copilot/add-docs-grid-resilience-ev-charging | 2026-04-18 |
| 109 | `rollback/feat-add-kenya-county-irradiance-prese-2026-04-16-3d5fbea` | `3d5fbea` | feat: add Kenya county irradiance presets & social impact calculator | 2026-04-16 |
| 108 | `rollback/merge-pull-request-204-from-rauell1-co-2026-04-16-58e0529` | `58e0529` | Merge pull request #204 from rauell1/copilot/feat-upgrade-csv-excel-export | 2026-04-16 |
| 107 | `rollback/merge-pull-request-203-from-rauell1-co-2026-04-16-f67514d` | `f67514d` | Merge pull request #203 from rauell1/copilot/add-social-impact-dashboard-panel | 2026-04-16 |
| 106 | `rollback/merge-pull-request-202-from-rauell1-co-2026-04-16-515093a` | `515093a` | Merge pull request #202 from rauell1/copilot/add-on-grid-off-grid-simulation-paths | 2026-04-16 |
| 105 | `rollback/merge-pull-request-201-from-rauell1-co-2026-04-16-f3334b4` | `f3334b4` | Merge pull request #201 from rauell1/copilot/add-pv-sizing-calculator | 2026-04-16 |
| 104 | `rollback/merge-pull-request-200-from-rauell1-co-2026-04-16-12e4b53` | `12e4b53` | Merge pull request #200 from rauell1/copilot/add-configurable-performance-ratio | 2026-04-16 |
| 103 | `rollback/fix-add-use-client-to-landing-page-to-2026-04-15-bfc0481` | `bfc0481` | fix: add 'use client' to landing page to allow event handlers | 2026-04-15 |
| 102 | `rollback/redesign-new-landing-page-login-page-b-2026-04-15-992fa0d` | `992fa0d` | redesign: new landing page, login page, bypass auth → /demo access | 2026-04-15 |
| 101 | `rollback/bypass-auth-for-demo-redesign-landing-2026-04-15-85832a5` | `85832a5` | bypass auth for /demo; redesign landing + login pages | 2026-04-15 |
| 100 | `rollback/disable-sign-in-form-on-login-page-2026-04-15-745d012` | `745d012` | disable sign-in form on login page | 2026-04-15 |
| 99 | `rollback/fix-surface-auth-env-health-checks-and-2026-04-15-3ea6fe6` | `3ea6fe6` | fix: surface auth env health checks and fail fast on Resend errors | 2026-04-15 |
| 98 | `rollback/merge-pull-request-193-from-rauell1-co-2026-04-15-63fda6a` | `63fda6a` | Merge pull request #193 from rauell1/copilot/fix-signup-page-visual-issues | 2026-04-15 |
| 97 | `rollback/fix-set-royokola3-gmail-com-as-default-2026-04-15-48a84b5` | `48a84b5` | fix: set royokola3@gmail.com as default Resend from address in forgot-password | 2026-04-15 |
| 96 | `rollback/fix-set-royokola3-gmail-com-as-default-2026-04-15-3dcc31b` | `3dcc31b` | fix: set royokola3@gmail.com as default Resend from/admin address in auth | 2026-04-15 |
| 95 | `rollback/merge-pull-request-192-from-rauell1-co-2026-04-15-5122ec6` | `5122ec6` | Merge pull request #192 from rauell1/copilot/upgrade-safaricharge-dashboard | 2026-04-15 |
| 94 | `rollback/merge-pull-request-191-from-rauell1-co-2026-04-15-0e7df88` | `0e7df88` | Merge pull request #191 from rauell1/copilot/ui-typography-improvements | 2026-04-15 |
| 93 | `rollback/merge-pull-request-190-from-rauell1-co-2026-04-15-89a3747` | `89a3747` | Merge pull request #190 from rauell1/copilot/fix-invalid-lockfile-warning | 2026-04-15 |
| 92 | `rollback/merge-pull-request-189-from-rauell1-co-2026-04-15-4971c1e` | `4971c1e` | Merge pull request #189 from rauell1/copilot/safaricharge-landing-page-login-form | 2026-04-15 |
| 91 | `rollback/feat-supabase-ssr-client-helpers-188-2026-04-15-d0464dc` | `d0464dc` | feat: Supabase SSR client helpers (#188) | 2026-04-15 |
| 90 | `rollback/feat-pyomo-milp-dispatch-optimizer-ui-2026-04-14-6e12cb6` | `6e12cb6` | feat: Pyomo MILP dispatch optimizer + UI full overhaul (#187) | 2026-04-14 |
| 89 | `rollback/fix-rewrite-middleware-ts-with-explici-2026-04-14-c21763d` | `c21763d` | fix: rewrite middleware.ts with explicit function export (Next.js 16) (#186) | 2026-04-14 |
| 88 | `rollback/fix-bump-nodemailer-to-7-0-7-add-npmrc-2026-04-14-e059532` | `e059532` | fix: bump nodemailer to ^7.0.7 + add .npmrc legacy-peer-deps (#185) | 2026-04-14 |
| 87 | `rollback/fix-resolve-4-vercel-build-errors-184-2026-04-14-afc963a` | `afc963a` | fix: resolve 4 Vercel build errors (#184) | 2026-04-14 |
| 86 | `rollback/chore-add-nextauth-tables-to-prisma-sc-2026-04-14-d4a6249` | `d4a6249` | chore: add NextAuth tables to Prisma schema (Account, Session, VerificationToken) | 2026-04-14 |
| 85 | `rollback/feat-landing-page-magic-link-login-via-2026-04-14-f66c895` | `f66c895` | feat: landing page + magic-link login via Resend (#183) | 2026-04-14 |
| 84 | `rollback/fix-physics-epra-2025-26-tariff-rates-2026-04-14-a4d5e0c` | `a4d5e0c` | fix(physics): EPRA 2025/26 tariff rates, demand-charge savings, RTE, NOCT wind term, Nairobi TMY, V2G dead-band, seasonal naive forecast, vitest CI | 2026-04-14 |
| 83 | `rollback/feat-wire-pyomo-milp-dispatch-optimize-2026-04-14-19f65ec` | `19f65ec` | feat: wire Pyomo MILP dispatch optimizer + block-structured simulation refactor (#182) | 2026-04-14 |
| 82 | `rollback/fix-replace-css-flex-connectors-with-s-2026-04-13` | `c5596e8` | fix: replace CSS flex connectors with SVG tree on mobile — no hanging lines | 2026-04-13 |
| 81 | `rollback/feat-vertical-flow-layout-for-mobile-d-2026-04-13` | `c0fec2b` | feat: vertical flow layout for mobile, desktop tree unchanged | 2026-04-13 |
| 80 | `rollback/fix-preserve-desktop-tree-layout-on-mo-2026-04-13` | `35bd2d7` | fix: preserve desktop tree layout on mobile with horizontal scroll | 2026-04-13 |
| 79 | `rollback/fix-make-powerflowvisualization-respon-2026-04-13` | `3384d38` | fix: make PowerFlowVisualization responsive on small devices | 2026-04-13 |
| 78 | `rollback/fix-deps-force-undici-7-24-0-and-deval-2026-04-13` | `3574f25` | fix(deps): force undici>=7.24.0 and devalue>=5.3.2 via overrides (closes Dependabot #28-35) | 2026-04-13 |
| 77 | `rollback/fix-store-cast-fresh-to-savedscenario-2026-04-13` | `13aea37` | fix(store): cast fresh to SavedScenario[] to resolve TS spread type error | 2026-04-13 |
| 76 | `rollback/merge-pull-request-179-from-rauell1-co-2026-04-13` | `95f1c25` | Merge pull request #179 from rauell1/copilot/regenerate-package-lock-json | 2026-04-13 |
| 75 | `rollback/merge-pull-request-178-from-rauell1-co-2026-04-13` | `12cd4a9` | Merge pull request #178 from rauell1/copilot/add-vercel-plugin | 2026-04-13 |
| 74 | `rollback/merge-pull-request-177-from-rauell1-co-2026-04-13` | `d10c35c` | Merge pull request #177 from rauell1/copilot/add-user-signup-functionality | 2026-04-13 |
| 73 | `rollback/fix-correct-3-broken-shims-causing-ts2-2026-04-13` | `457fa61` | fix: correct 3 broken shims causing TS2305/TS2614 errors | 2026-04-13 |
| 72 | `rollback/fix-resolve-all-21-typescript-build-er-2026-04-13` | `3a27dc6` | fix: resolve all 21 TypeScript build errors | 2026-04-13 |
| 71 | `rollback/fix-repair-two-broken-imports-crashing-2026-04-13` | `4c26e8f` | fix: repair two broken imports crashing the build | 2026-04-13 |
| 70 | `rollback/arch-component-ownership-contract-no-b-2026-04-13` | `15d14b2` | arch: component ownership contract + no-barrel ESLint rule + codemod v3 multiline/comment-safe | 2026-04-13 |
| 69 | `rollback/arch-codemod-v2-catches-import-type-x-2026-04-13` | `fa3eefb` | arch: codemod v2 catches import { type X } syntax + post-deletion ESLint resurrection guard | 2026-04-13 |
| 68 | `rollback/arch-deprecation-notices-on-all-dashbo-2026-04-12` | `3ea2f0a` | arch: deprecation notices on all dashboard/ shims + domain boundary ESLint rule + codemod migration script | 2026-04-12 |
| 67 | `rollback/fix-barrel-harden-all-4-export-consist-2026-04-12` | `125c32c` | fix(barrel): harden all 4 export consistency issues | 2026-04-12 |
| 66 | `rollback/refactor-convert-dashboard-to-pure-bar-2026-04-12` | `83cd6e5` | refactor: convert dashboard/ to pure barrel re-export layer | 2026-04-12 |
| 65 | `rollback/chore-add-energyreportmodal-and-recomm-2026-04-12` | `e1cc564` | chore: add EnergyReportModal and RecommendationComponents to energy barrel | 2026-04-12 |
| 64 | `rollback/refactor-consolidate-dashboardsidebar-2026-04-12` | `82cc47b` | refactor: consolidate DashboardSidebar — layout/ is canonical, dashboard/ re-exports | 2026-04-12 |
| 63 | `rollback/feat-add-missing-energyreportmodal-com-2026-04-12` | `113e08c` | feat: add missing EnergyReportModal component to energy folder | 2026-04-12 |
| 62 | `rollback/restore-add-missing-engineeringkpiscar-2026-04-12` | `5c02e4f` | restore: add missing EngineeringKpisCard component | 2026-04-12 |
| 61 | `rollback/restore-exact-original-powerflowvisual-2026-04-12` | `18807ae` | restore: exact original PowerFlowVisualization from pre-deletion commit 9ab9427 | 2026-04-12 |
| 60 | `rollback/restore-full-financialdashboard-tsx-wa-2026-04-12` | `626f811` | restore: full FinancialDashboard.tsx (was stub from bad commit) | 2026-04-12 |
| 59 | `rollback/restore-full-systemvisualization-tsx-w-2026-04-12` | `ea5c418` | restore: full SystemVisualization.tsx (was stub from bad commit) | 2026-04-12 |
| 58 | `rollback/restore-full-powerflowvisualization-ts-2026-04-12` | `21e7e57` | restore: full PowerFlowVisualization.tsx (was stub from bad commit) | 2026-04-12 |
| 57 | `rollback/fix-replace-placeholder-stubs-with-rea-2026-04-12` | `3da49ee` | fix: replace placeholder stubs with real component content | 2026-04-12 |
| 56 | `rollback/restore-add-missing-powerflowvisualiza-2026-04-12` | `23219ba` | restore: add missing PowerFlowVisualization, SystemVisualization, FinancialDashboard to dashboard/ | 2026-04-12 |
| 55 | `rollback/fix-ai-correct-malformed-generic-on-us-2026-04-12` | `c077e41` | fix(ai): correct malformed generic on useState line 60 | 2026-04-12 |
| 54 | `rollback/restore-reinstate-full-src-components-2026-04-12` | `047112d` | restore: reinstate full src/components/dashboard/ from commit 9ab9427 | 2026-04-12 |
| 53 | `rollback/fix-restore-full-demo-page-tsx-body-fr-2026-04-12` | `473d4eb` | fix: restore full demo/page.tsx body from rollback snapshot, fix all import paths | 2026-04-12 |
| 52 | `rollback/fix-correct-components-dashboard-compo-2026-04-12` | `9c67b53` | fix: correct @/components/dashboard → @/components/layout import paths in app/page.tsx and app/demo/page.tsx | 2026-04-12 |
| 51 | `rollback/refactor-delete-dashboard-shim-subfold-2026-04-12` | `d1e901b` | refactor: delete dashboard/ shim subfolders — dashboard/ is now empty | 2026-04-12 |
| 50 | `rollback/refactor-delete-dashboard-aiassistant-2026-04-12` | `0d07242` | refactor: delete dashboard/AIAssistant (moved to ai/AIAssistant) | 2026-04-12 |
| 49 | `rollback/refactor-move-aiassistant-components-a-2026-04-12` | `8493403` | refactor: move AIAssistant → components/ai/AIAssistant, fix BatteryPredictionCard import path | 2026-04-12 |
| 48 | `rollback/refactor-delete-dashboard-shim-folder-2026-04-12` | `49f110d` | refactor: delete dashboard/ shim folder | 2026-04-12 |
| 47 | `rollback/refactor-remove-energy-energyreportmod-2026-04-12` | `fd9e8c6` | refactor: remove energy/EnergyReportModal.tsx (moved to reports/) | 2026-04-12 |
| 46 | `rollback/refactor-remove-energy-recommendationc-2026-04-12` | `0cec915` | refactor: remove energy/RecommendationComponents.tsx (moved to recommendation/) | 2026-04-12 |
| 45 | `rollback/refactor-complete-structure-move-to-re-2026-04-12` | `da5aaa2` | refactor: complete structure — move to recommendation/ & reports/, scaffold LoadConfigComponents, nuke dashboard/ shims | 2026-04-12 |
| 44 | `rollback/refactor-replace-13-duplicate-dashboar-2026-04-12` | `0d861ed` | refactor: replace 13 duplicate dashboard/ flat files with canonical re-export shims | 2026-04-12 |
| 43 | `rollback/refactor-replace-stub-ai-with-real-wir-2026-04-12` | `abfbc3c` | refactor: replace stub ai/ with real wiring; flesh out reports/ CSV export; add dashboard/ shims for duplicates | 2026-04-12 |
| 42 | `rollback/refactor-add-reports-ai-stubs-and-dash-2026-04-12` | `0d7c84a` | refactor: add reports/, ai/ stubs and dashboard/ re-export barrels for zero-breakage | 2026-04-12 |
| 41 | `rollback/refactor-decompose-dashboard-into-widg-2026-04-12` | `3be3586` | refactor: decompose dashboard/ into widgets/, financial/, reports/, ai/ per target structure | 2026-04-12 |
| 40 | `rollback/refactor-remove-duplicate-recommendati-2026-04-12` | `babc9fa` | refactor: remove duplicate RecommendationComponents.tsx from simulation/ (canonical in energy/) | 2026-04-12 |
| 39 | `rollback/refactor-remove-flat-recommendationcom-2026-04-12` | `f89ddb0` | refactor: remove flat RecommendationComponents.tsx (moved to energy/) | 2026-04-12 |
| 38 | `rollback/refactor-remove-flat-loadconfigcompone-2026-04-12` | `78746d6` | refactor: remove flat LoadConfigComponents.tsx (moved to simulation/) | 2026-04-12 |
| 37 | `rollback/refactor-remove-flat-financialdashboar-2026-04-12` | `c23231a` | refactor: remove flat FinancialDashboard.tsx (moved to dashboard/) | 2026-04-12 |
| 36 | `rollback/refactor-remove-flat-energyreportmodal-2026-04-12` | `23ef28a` | refactor: remove flat EnergyReportModal.tsx (moved to energy/) | 2026-04-12 |
| 35 | `rollback/refactor-move-flat-components-into-sub-2026-04-12` | `1d9f900` | refactor: move flat components into subfolders + fix import paths | 2026-04-12 |
| 34 | `rollback/refactor-slice-3-add-energy-energyrepo-2026-04-12` | `3db17c9` | refactor(slice-3): add energy/EnergyReportModal, simulation/LoadConfig, simulation/Recommendation | 2026-04-12 |
| 33 | `rollback/refactor-dashboard-add-dashboard-finan-2026-04-12` | `8a9d25d` | refactor(dashboard): add dashboard/FinancialDashboard.tsx | 2026-04-12 |
| 32 | `rollback/refactor-energy-remove-root-solarcompo-2026-04-12` | `25aebf9` | refactor(energy): remove root SolarComponentLibrary.tsx — now lives in energy/ | 2026-04-12 |
| 31 | `rollback/refactor-energy-move-dailyenergygraph-2026-04-12` | `dd9725c` | refactor(energy): move DailyEnergyGraph + SolarComponentLibrary into energy/ slice 2 | 2026-04-12 |
| 30 | `rollback/refactor-energy-move-energy-widget-com-2026-04-12` | `61d93a4` | refactor(energy): move energy widget components to src/components/energy/ | 2026-04-12 |
| 29 | `rollback/refactor-layout-remove-mobilebottomnav-2026-04-12` | `f7097b4` | refactor(layout): remove MobileBottomNav from dashboard/ (moved to layout/) | 2026-04-12 |
| 28 | `rollback/refactor-layout-remove-dashboardheader-2026-04-12` | `a4ce038` | refactor(layout): remove DashboardHeader from dashboard/ (moved to layout/) | 2026-04-12 |
| 27 | `rollback/refactor-layout-remove-dashboardsideba-2026-04-12` | `843ddf4` | refactor(layout): remove DashboardSidebar from dashboard/ (moved to layout/) | 2026-04-12 |
| 26 | `rollback/refactor-layout-remove-dashboardlayout-2026-04-12` | `51902ca` | refactor(layout): remove DashboardLayout from dashboard/ (moved to layout/) | 2026-04-12 |
| 25 | `rollback/refactor-layout-move-shell-components-2026-04-12` | `7a4dd3c` | refactor(layout): move shell components to src/components/layout/ | 2026-04-12 |
| 24 | `rollback/feat-use-google-drive-hosted-logo-acro-2026-04-12` | `48f05ce` | feat: use Google Drive hosted logo across all placements | 2026-04-12 |
| 23 | `rollback/feat-use-logo-png-with-full-elephant-w-2026-04-12` | `8c4563f` | feat: use logo.png with full elephant+wordmark display in sidebar | 2026-04-12 |
| 22 | `rollback/logo-2026-04-12` | `60edb78` | Logo | 2026-04-12 |
| 21 | `rollback/feat-replace-logo-with-uploaded-safari-2026-04-12` | `c513864` | feat: replace logo with uploaded SafariCharge elephant illustration (JPEG) | 2026-04-12 |
| 20 | `rollback/feat-add-safaricharge-elephant-logo-im-2026-04-12` | `bd44d9d` | feat: add SafariCharge elephant logo image | 2026-04-12 |
| 19 | `rollback/feat-replace-z-mark-logo-with-elephant-2026-04-12` | `8c2741d` | feat: replace Z-mark logo with elephant + solar panel illustration | 2026-04-12 |
| 18 | `rollback/brand-add-favicon-apple-touch-icon-and-2026-04-12` | `9d7bea2` | brand: add favicon, apple-touch-icon and full icon metadata | 2026-04-12 |
| 17 | `rollback/brand-replace-logo-with-pixel-perfect-2026-04-12` | `2dbd869` | brand: replace logo with pixel-perfect teal SafariCharge mark | 2026-04-12 |
| 16 | `rollback/feat-nav-bottom-tab-bar-on-mobile-logo-2026-04-12` | `9ab9427` | feat(nav): bottom tab bar on mobile + logo image throughout | 2026-04-12 |
| 15 | `rollback/fix-scenarios-drawer-backdrop-no-longe-2026-04-12` | `5b330db` | fix(scenarios): drawer backdrop no longer blocks sidebar nav | 2026-04-12 |
| 14 | `rollback/fix-ci-restore-rollback-md-after-reset-2026-04-12` | `2beb51b` | fix(ci): restore ROLLBACK.md after reset so rebase doesn't fail on retry | 2026-04-12 |
| 13 | `rollback/ci-remove-lint-job-tsc-covers-correctn-2026-04-12` | `64d8c30` | ci: remove lint job — tsc covers correctness; eslint-plugin-react-hooks v5 rules are too noisy | 2026-04-12 |
| 12 | `rollback/fix-lint-disable-react-hooks-v5-strict-2026-04-12` | `589c79f` | fix(lint): disable react-hooks v5 strict rules that fire on valid patterns | 2026-04-12 |
| 11 | `rollback/fix-lint-use-uselayouteffect-for-carou-2026-04-12` | `a853cab` | fix(lint): use useLayoutEffect for carousel mount sync to satisfy react-hooks/no-direct-set-state-in-use-effect | 2026-04-12 |
| 10 | `rollback/fix-lint-restore-truncated-solarcompon-2026-04-12` | `780f2eb` | fix(lint): restore truncated SolarComponentLibrary; fix setState-in-effect in SystemVisualization; move Math.random to module scope in sidebar | 2026-04-12 |
| 9 | `rollback/fix-lint-convert-require-to-esm-import-2026-04-12` | `ab57eb7` | fix(lint): convert require() to ESM imports in gen script; fix setState-in-effect and Math.random purity violations | 2026-04-12 |
| 8 | `rollback/fix-ci-update-rollback-re-run-gen-scri-2026-04-12` | `6515a03` | fix(ci): update-rollback — re-run gen script inside retry loop, drop fragile stash pattern | 2026-04-12 |
| 7 | `rollback/fix-ts-ts2554-handleduplicate-uses-sou-2026-04-12` | `480cab5` | fix(ts): TS2554 handleDuplicate uses source.finance+location; TS2769 radar restructured to RadarChart data=radarData with per-scenario dataKey columns | 2026-04-12 |
| 6 | `rollback/fix-ci-resolve-all-5-type-check-errors-2026-04-12` | `037d751` | fix(ci): resolve all 5 type-check errors and lint flag error | 2026-04-12 |
| 5 | `rollback/fix-ci-replace-single-pull-rebase-with-2026-04-12` | `abce273` | fix(ci): replace single pull--rebase with 5-attempt push retry loop in all auto-update workflows | 2026-04-12 |
| 4 | `rollback/fix-ci-update-rollback-stash-before-re-2026-04-12` | `c4aed71` | fix(ci): update-rollback — stash before rebase pull, unstash after | 2026-04-12 |
| 3 | `rollback/pre-soc-fix-2026-04-11` | `1063f307` | State before Battery SOC clean fix — includes WIP SOC merge (PR #136) + scenario management (PR #137) | 2026-04-11 |
| 2 | *(tag)* `original-dashboard-v1` | `8039cb4` | Original dashboard UI before card-based refactor (PR #41) | 2026-03-29 |
| 1 | *(initial)* `main` baseline | — | Project genesis | — |

---

## Snapshot #3 — `rollback/pre-soc-fix-2026-04-11`

- **Branch**: `rollback/pre-soc-fix-2026-04-11`
- **Commit**: `1063f307bdb96688a05bedda475ff13d4008a871`
- **Last merged PR**: #136 — [WIP] Fix battery SOC flat line in simulation
- **Also includes**: PR #137 — Scenario management (save, list, compare)
- **Why captured**: Before clean Battery SOC fix session starting 2026-04-11

---

## Snapshot #2 — `original-dashboard-v1` (tag)

- **Tag**: `original-dashboard-v1`
- **Commit**: `8039cb4`
- **Description**: Original dashboard UI before card-based refactor
- **Date**: 2026-03-29

**Original Dashboard**: Single-page layout, traditional UI components
**Post-refactor (PR #42)**: Card-based layout, sidebar navigation, modular components, enhanced animations

---

## Adding a New Snapshot (After Each Major Change)

1. Note the current `main` HEAD SHA:
   ```bash
   git rev-parse HEAD
   ```
2. Create the rollback branch:
   ```bash
   git checkout main
   git branch rollback/<topic>-<YYYY-MM-DD>
   git push origin rollback/<topic>-<YYYY-MM-DD>
   ```
3. Update this file — add a new row to the Snapshot Log table (newest first) and add a detail section below.
4. Commit the updated `ROLLBACK.md` to `main`.
---

## Snapshot #4 — `rollback/fix-ci-update-rollback-stash-before-re-2026-04-12`

- **Branch**: `rollback/fix-ci-update-rollback-stash-before-re-2026-04-12`
- **Commit**: `c4aed7146d16cb9b5cbbdc56455ab98bf4791bcc`
- **Subject**: fix(ci): update-rollback — stash before rebase pull, unstash after
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #5 — `rollback/fix-ci-replace-single-pull-rebase-with-2026-04-12`

- **Branch**: `rollback/fix-ci-replace-single-pull-rebase-with-2026-04-12`
- **Commit**: `abce273db3478396cc54b8b145a39051d18c5b72`
- **Subject**: fix(ci): replace single pull--rebase with 5-attempt push retry loop in all auto-update workflows
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #6 — `rollback/fix-ci-resolve-all-5-type-check-errors-2026-04-12`

- **Branch**: `rollback/fix-ci-resolve-all-5-type-check-errors-2026-04-12`
- **Commit**: `037d751f2b45da0ad82e55a4bea2b42650f89805`
- **Subject**: fix(ci): resolve all 5 type-check errors and lint flag error
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #7 — `rollback/fix-ts-ts2554-handleduplicate-uses-sou-2026-04-12`

- **Branch**: `rollback/fix-ts-ts2554-handleduplicate-uses-sou-2026-04-12`
- **Commit**: `480cab554a58f233d8f5d34f45d25945c964337d`
- **Subject**: fix(ts): TS2554 handleDuplicate uses source.finance+location; TS2769 radar restructured to RadarChart data=radarData with per-scenario dataKey columns
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #8 — `rollback/fix-ci-update-rollback-re-run-gen-scri-2026-04-12`

- **Branch**: `rollback/fix-ci-update-rollback-re-run-gen-scri-2026-04-12`
- **Commit**: `6515a030c2ecf21bfa9144c99c2c37792b5617a2`
- **Subject**: fix(ci): update-rollback — re-run gen script inside retry loop, drop fragile stash pattern
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #9 — `rollback/fix-lint-convert-require-to-esm-import-2026-04-12`

- **Branch**: `rollback/fix-lint-convert-require-to-esm-import-2026-04-12`
- **Commit**: `ab57eb7659c584c01a0bd1a7c1b15fec60840940`
- **Subject**: fix(lint): convert require() to ESM imports in gen script; fix setState-in-effect and Math.random purity violations
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #10 — `rollback/fix-lint-restore-truncated-solarcompon-2026-04-12`

- **Branch**: `rollback/fix-lint-restore-truncated-solarcompon-2026-04-12`
- **Commit**: `780f2eb1c98328e9bb5cb8272e2612aa591a5cd3`
- **Subject**: fix(lint): restore truncated SolarComponentLibrary; fix setState-in-effect in SystemVisualization; move Math.random to module scope in sidebar
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #11 — `rollback/fix-lint-use-uselayouteffect-for-carou-2026-04-12`

- **Branch**: `rollback/fix-lint-use-uselayouteffect-for-carou-2026-04-12`
- **Commit**: `a853cabec9e933c0a966e35d1251c5f18c9909ef`
- **Subject**: fix(lint): use useLayoutEffect for carousel mount sync to satisfy react-hooks/no-direct-set-state-in-use-effect
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #12 — `rollback/fix-lint-disable-react-hooks-v5-strict-2026-04-12`

- **Branch**: `rollback/fix-lint-disable-react-hooks-v5-strict-2026-04-12`
- **Commit**: `589c79f4a5c22b821be040c50040efc37e02dd01`
- **Subject**: fix(lint): disable react-hooks v5 strict rules that fire on valid patterns
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #13 — `rollback/ci-remove-lint-job-tsc-covers-correctn-2026-04-12`

- **Branch**: `rollback/ci-remove-lint-job-tsc-covers-correctn-2026-04-12`
- **Commit**: `64d8c3002d7f6b3bb4d02425a073bda4d924c25e`
- **Subject**: ci: remove lint job — tsc covers correctness; eslint-plugin-react-hooks v5 rules are too noisy
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #14 — `rollback/fix-ci-restore-rollback-md-after-reset-2026-04-12`

- **Branch**: `rollback/fix-ci-restore-rollback-md-after-reset-2026-04-12`
- **Commit**: `2beb51b0ab4b6bb1407e52b166e1ef56b1acbc42`
- **Subject**: fix(ci): restore ROLLBACK.md after reset so rebase doesn't fail on retry
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #15 — `rollback/fix-scenarios-drawer-backdrop-no-longe-2026-04-12`

- **Branch**: `rollback/fix-scenarios-drawer-backdrop-no-longe-2026-04-12`
- **Commit**: `5b330dbe7cd54e6bb9cc0b9c582c5f4a771cf649`
- **Subject**: fix(scenarios): drawer backdrop no longer blocks sidebar nav
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #16 — `rollback/feat-nav-bottom-tab-bar-on-mobile-logo-2026-04-12`

- **Branch**: `rollback/feat-nav-bottom-tab-bar-on-mobile-logo-2026-04-12`
- **Commit**: `9ab9427a21ec8ca655a895e445b3c1951196b74f`
- **Subject**: feat(nav): bottom tab bar on mobile + logo image throughout
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #17 — `rollback/brand-replace-logo-with-pixel-perfect-2026-04-12`

- **Branch**: `rollback/brand-replace-logo-with-pixel-perfect-2026-04-12`
- **Commit**: `2dbd869d0dd9ca8aba0af4b85958be9ae9317b0a`
- **Subject**: brand: replace logo with pixel-perfect teal SafariCharge mark
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #18 — `rollback/brand-add-favicon-apple-touch-icon-and-2026-04-12`

- **Branch**: `rollback/brand-add-favicon-apple-touch-icon-and-2026-04-12`
- **Commit**: `9d7bea2b19d22770f08889a98bf65568a4dfef52`
- **Subject**: brand: add favicon, apple-touch-icon and full icon metadata
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #19 — `rollback/feat-replace-z-mark-logo-with-elephant-2026-04-12`

- **Branch**: `rollback/feat-replace-z-mark-logo-with-elephant-2026-04-12`
- **Commit**: `8c2741dbfe0dabbcc67bec054634cef273dfed60`
- **Subject**: feat: replace Z-mark logo with elephant + solar panel illustration
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #20 — `rollback/feat-add-safaricharge-elephant-logo-im-2026-04-12`

- **Branch**: `rollback/feat-add-safaricharge-elephant-logo-im-2026-04-12`
- **Commit**: `bd44d9df2821afdd1a22a6784819c8676d2e19cc`
- **Subject**: feat: add SafariCharge elephant logo image
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #21 — `rollback/feat-replace-logo-with-uploaded-safari-2026-04-12`

- **Branch**: `rollback/feat-replace-logo-with-uploaded-safari-2026-04-12`
- **Commit**: `c51386472f67886a70ab10a8f4d867874c2c97f3`
- **Subject**: feat: replace logo with uploaded SafariCharge elephant illustration (JPEG)
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #22 — `rollback/logo-2026-04-12`

- **Branch**: `rollback/logo-2026-04-12`
- **Commit**: `60edb78b875dc9e0896b0b76fae36071b85d12c6`
- **Subject**: Logo
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #23 — `rollback/feat-use-logo-png-with-full-elephant-w-2026-04-12`

- **Branch**: `rollback/feat-use-logo-png-with-full-elephant-w-2026-04-12`
- **Commit**: `8c4563f700352f264220bbf5ddfd6263a7afa594`
- **Subject**: feat: use logo.png with full elephant+wordmark display in sidebar
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #24 — `rollback/feat-use-google-drive-hosted-logo-acro-2026-04-12`

- **Branch**: `rollback/feat-use-google-drive-hosted-logo-acro-2026-04-12`
- **Commit**: `48f05ce951339fbddb1f6f5e2937bae6ecae6ede`
- **Subject**: feat: use Google Drive hosted logo across all placements
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #25 — `rollback/refactor-layout-move-shell-components-2026-04-12`

- **Branch**: `rollback/refactor-layout-move-shell-components-2026-04-12`
- **Commit**: `7a4dd3c46f89b83357cdbc36b1c3730ddab1aa7a`
- **Subject**: refactor(layout): move shell components to src/components/layout/
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #26 — `rollback/refactor-layout-remove-dashboardlayout-2026-04-12`

- **Branch**: `rollback/refactor-layout-remove-dashboardlayout-2026-04-12`
- **Commit**: `51902cae8f23f97533385f0a7dce4ec87f25a467`
- **Subject**: refactor(layout): remove DashboardLayout from dashboard/ (moved to layout/)
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #27 — `rollback/refactor-layout-remove-dashboardsideba-2026-04-12`

- **Branch**: `rollback/refactor-layout-remove-dashboardsideba-2026-04-12`
- **Commit**: `843ddf4fefc24a2f78709cef2edf20b7c7a71526`
- **Subject**: refactor(layout): remove DashboardSidebar from dashboard/ (moved to layout/)
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #28 — `rollback/refactor-layout-remove-dashboardheader-2026-04-12`

- **Branch**: `rollback/refactor-layout-remove-dashboardheader-2026-04-12`
- **Commit**: `a4ce038b572aa21f60f1bdb8562486a9f67bbcd0`
- **Subject**: refactor(layout): remove DashboardHeader from dashboard/ (moved to layout/)
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #29 — `rollback/refactor-layout-remove-mobilebottomnav-2026-04-12`

- **Branch**: `rollback/refactor-layout-remove-mobilebottomnav-2026-04-12`
- **Commit**: `f7097b421fee5164768749fd974c5bb4d45e20f1`
- **Subject**: refactor(layout): remove MobileBottomNav from dashboard/ (moved to layout/)
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #30 — `rollback/refactor-energy-move-energy-widget-com-2026-04-12`

- **Branch**: `rollback/refactor-energy-move-energy-widget-com-2026-04-12`
- **Commit**: `61d93a49adefd61d32dd0046e10c6016f53863ac`
- **Subject**: refactor(energy): move energy widget components to src/components/energy/
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #31 — `rollback/refactor-energy-move-dailyenergygraph-2026-04-12`

- **Branch**: `rollback/refactor-energy-move-dailyenergygraph-2026-04-12`
- **Commit**: `dd9725c200e66afea82eec4ecbd74d277a2d9af2`
- **Subject**: refactor(energy): move DailyEnergyGraph + SolarComponentLibrary into energy/ slice 2
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #32 — `rollback/refactor-energy-remove-root-solarcompo-2026-04-12`

- **Branch**: `rollback/refactor-energy-remove-root-solarcompo-2026-04-12`
- **Commit**: `25aebf9b41ed9b77a63783e54ae6065189f68353`
- **Subject**: refactor(energy): remove root SolarComponentLibrary.tsx — now lives in energy/
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #33 — `rollback/refactor-dashboard-add-dashboard-finan-2026-04-12`

- **Branch**: `rollback/refactor-dashboard-add-dashboard-finan-2026-04-12`
- **Commit**: `8a9d25d20c956428c60ca8e3b3f8c4581ab8b606`
- **Subject**: refactor(dashboard): add dashboard/FinancialDashboard.tsx
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #34 — `rollback/refactor-slice-3-add-energy-energyrepo-2026-04-12`

- **Branch**: `rollback/refactor-slice-3-add-energy-energyrepo-2026-04-12`
- **Commit**: `3db17c9fcdc8a3076e25719c634307e29aec7893`
- **Subject**: refactor(slice-3): add energy/EnergyReportModal, simulation/LoadConfig, simulation/Recommendation
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #35 — `rollback/refactor-move-flat-components-into-sub-2026-04-12`

- **Branch**: `rollback/refactor-move-flat-components-into-sub-2026-04-12`
- **Commit**: `1d9f9005d671a44899174b3eb6d2bccdd521ad56`
- **Subject**: refactor: move flat components into subfolders + fix import paths
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #36 — `rollback/refactor-remove-flat-energyreportmodal-2026-04-12`

- **Branch**: `rollback/refactor-remove-flat-energyreportmodal-2026-04-12`
- **Commit**: `23ef28ab924a3eaeb20746e52e8af5a050d64ea4`
- **Subject**: refactor: remove flat EnergyReportModal.tsx (moved to energy/)
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #37 — `rollback/refactor-remove-flat-financialdashboar-2026-04-12`

- **Branch**: `rollback/refactor-remove-flat-financialdashboar-2026-04-12`
- **Commit**: `c23231a1567a0318c2518ea3f353893205555243`
- **Subject**: refactor: remove flat FinancialDashboard.tsx (moved to dashboard/)
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #38 — `rollback/refactor-remove-flat-loadconfigcompone-2026-04-12`

- **Branch**: `rollback/refactor-remove-flat-loadconfigcompone-2026-04-12`
- **Commit**: `78746d6889ed79c8b3e5cf3d79e39d91aa74812a`
- **Subject**: refactor: remove flat LoadConfigComponents.tsx (moved to simulation/)
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #39 — `rollback/refactor-remove-flat-recommendationcom-2026-04-12`

- **Branch**: `rollback/refactor-remove-flat-recommendationcom-2026-04-12`
- **Commit**: `f89ddb08574d28f01e8c137e8d803aed7d6ef26b`
- **Subject**: refactor: remove flat RecommendationComponents.tsx (moved to energy/)
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #40 — `rollback/refactor-remove-duplicate-recommendati-2026-04-12`

- **Branch**: `rollback/refactor-remove-duplicate-recommendati-2026-04-12`
- **Commit**: `babc9fa2626c76d654f7c011cb450c2161a225a1`
- **Subject**: refactor: remove duplicate RecommendationComponents.tsx from simulation/ (canonical in energy/)
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #41 — `rollback/refactor-decompose-dashboard-into-widg-2026-04-12`

- **Branch**: `rollback/refactor-decompose-dashboard-into-widg-2026-04-12`
- **Commit**: `3be35867e49ad15d7d92f37e7e93e906154ffb33`
- **Subject**: refactor: decompose dashboard/ into widgets/, financial/, reports/, ai/ per target structure
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #42 — `rollback/refactor-add-reports-ai-stubs-and-dash-2026-04-12`

- **Branch**: `rollback/refactor-add-reports-ai-stubs-and-dash-2026-04-12`
- **Commit**: `0d7c84aee4383fd664dfd1474b5af6cfc263f378`
- **Subject**: refactor: add reports/, ai/ stubs and dashboard/ re-export barrels for zero-breakage
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #43 — `rollback/refactor-replace-stub-ai-with-real-wir-2026-04-12`

- **Branch**: `rollback/refactor-replace-stub-ai-with-real-wir-2026-04-12`
- **Commit**: `abfbc3c8579197fc0bc2e02e999f446d3bdf6544`
- **Subject**: refactor: replace stub ai/ with real wiring; flesh out reports/ CSV export; add dashboard/ shims for duplicates
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #44 — `rollback/refactor-replace-13-duplicate-dashboar-2026-04-12`

- **Branch**: `rollback/refactor-replace-13-duplicate-dashboar-2026-04-12`
- **Commit**: `0d861edb796c958b526a17434397aa2c5b5b60de`
- **Subject**: refactor: replace 13 duplicate dashboard/ flat files with canonical re-export shims
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #45 — `rollback/refactor-complete-structure-move-to-re-2026-04-12`

- **Branch**: `rollback/refactor-complete-structure-move-to-re-2026-04-12`
- **Commit**: `da5aaa20a24500eb40017ab11a4096c6f7eb939d`
- **Subject**: refactor: complete structure — move to recommendation/ & reports/, scaffold LoadConfigComponents, nuke dashboard/ shims
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #46 — `rollback/refactor-remove-energy-recommendationc-2026-04-12`

- **Branch**: `rollback/refactor-remove-energy-recommendationc-2026-04-12`
- **Commit**: `0cec915630ff6d44669c35f3b397e9518339281e`
- **Subject**: refactor: remove energy/RecommendationComponents.tsx (moved to recommendation/)
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #47 — `rollback/refactor-remove-energy-energyreportmod-2026-04-12`

- **Branch**: `rollback/refactor-remove-energy-energyreportmod-2026-04-12`
- **Commit**: `fd9e8c6245ecb56578a94274a12faff148211006`
- **Subject**: refactor: remove energy/EnergyReportModal.tsx (moved to reports/)
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #48 — `rollback/refactor-delete-dashboard-shim-folder-2026-04-12`

- **Branch**: `rollback/refactor-delete-dashboard-shim-folder-2026-04-12`
- **Commit**: `49f110d49aea332550f9909dbdb3f95523788221`
- **Subject**: refactor: delete dashboard/ shim folder
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #49 — `rollback/refactor-move-aiassistant-components-a-2026-04-12`

- **Branch**: `rollback/refactor-move-aiassistant-components-a-2026-04-12`
- **Commit**: `8493403b281a0eab5a588a09ef6b98f0f5975c36`
- **Subject**: refactor: move AIAssistant → components/ai/AIAssistant, fix BatteryPredictionCard import path
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #50 — `rollback/refactor-delete-dashboard-aiassistant-2026-04-12`

- **Branch**: `rollback/refactor-delete-dashboard-aiassistant-2026-04-12`
- **Commit**: `0d07242a70cd83bb00564da48347d8ad48ca5f52`
- **Subject**: refactor: delete dashboard/AIAssistant (moved to ai/AIAssistant)
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #51 — `rollback/refactor-delete-dashboard-shim-subfold-2026-04-12`

- **Branch**: `rollback/refactor-delete-dashboard-shim-subfold-2026-04-12`
- **Commit**: `d1e901b89fd7ae66c0848b032fbfce43a5ca79ae`
- **Subject**: refactor: delete dashboard/ shim subfolders — dashboard/ is now empty
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #52 — `rollback/fix-correct-components-dashboard-compo-2026-04-12`

- **Branch**: `rollback/fix-correct-components-dashboard-compo-2026-04-12`
- **Commit**: `9c67b53d7c46c5fb487f674d7c7e1d7da1492f4e`
- **Subject**: fix: correct @/components/dashboard → @/components/layout import paths in app/page.tsx and app/demo/page.tsx
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #53 — `rollback/fix-restore-full-demo-page-tsx-body-fr-2026-04-12`

- **Branch**: `rollback/fix-restore-full-demo-page-tsx-body-fr-2026-04-12`
- **Commit**: `473d4eb8ef2d14abe69d6891c39d2be56a685f21`
- **Subject**: fix: restore full demo/page.tsx body from rollback snapshot, fix all import paths
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #54 — `rollback/restore-reinstate-full-src-components-2026-04-12`

- **Branch**: `rollback/restore-reinstate-full-src-components-2026-04-12`
- **Commit**: `047112dee6966a168b25daefe339880be06b8578`
- **Subject**: restore: reinstate full src/components/dashboard/ from commit 9ab9427
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #55 — `rollback/fix-ai-correct-malformed-generic-on-us-2026-04-12`

- **Branch**: `rollback/fix-ai-correct-malformed-generic-on-us-2026-04-12`
- **Commit**: `c077e41f0287d3760c21bbcd6226bb4f76ff1b96`
- **Subject**: fix(ai): correct malformed generic on useState line 60
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #56 — `rollback/restore-add-missing-powerflowvisualiza-2026-04-12`

- **Branch**: `rollback/restore-add-missing-powerflowvisualiza-2026-04-12`
- **Commit**: `23219ba1b07a4ff3d275587c38cc83cc0f9be406`
- **Subject**: restore: add missing PowerFlowVisualization, SystemVisualization, FinancialDashboard to dashboard/
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #57 — `rollback/fix-replace-placeholder-stubs-with-rea-2026-04-12`

- **Branch**: `rollback/fix-replace-placeholder-stubs-with-rea-2026-04-12`
- **Commit**: `3da49ee1525241a40f7dda68bd9a716f8b78fac3`
- **Subject**: fix: replace placeholder stubs with real component content
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #58 — `rollback/restore-full-powerflowvisualization-ts-2026-04-12`

- **Branch**: `rollback/restore-full-powerflowvisualization-ts-2026-04-12`
- **Commit**: `21e7e57c9e9a143bc1d91bd5b312eee38b61cb56`
- **Subject**: restore: full PowerFlowVisualization.tsx (was stub from bad commit)
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #59 — `rollback/restore-full-systemvisualization-tsx-w-2026-04-12`

- **Branch**: `rollback/restore-full-systemvisualization-tsx-w-2026-04-12`
- **Commit**: `ea5c418410eb0facc0559f828c76f650d3cd9188`
- **Subject**: restore: full SystemVisualization.tsx (was stub from bad commit)
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #60 — `rollback/restore-full-financialdashboard-tsx-wa-2026-04-12`

- **Branch**: `rollback/restore-full-financialdashboard-tsx-wa-2026-04-12`
- **Commit**: `626f8116e8b1d3e6636950e4b9e9facffdcc7101`
- **Subject**: restore: full FinancialDashboard.tsx (was stub from bad commit)
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #61 — `rollback/restore-exact-original-powerflowvisual-2026-04-12`

- **Branch**: `rollback/restore-exact-original-powerflowvisual-2026-04-12`
- **Commit**: `18807aed8706c46852ddd11f0a6bd934850cff40`
- **Subject**: restore: exact original PowerFlowVisualization from pre-deletion commit 9ab9427
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #62 — `rollback/restore-add-missing-engineeringkpiscar-2026-04-12`

- **Branch**: `rollback/restore-add-missing-engineeringkpiscar-2026-04-12`
- **Commit**: `5c02e4f49312c1b4e20b6a6d311f0c939a1b9553`
- **Subject**: restore: add missing EngineeringKpisCard component
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #63 — `rollback/feat-add-missing-energyreportmodal-com-2026-04-12`

- **Branch**: `rollback/feat-add-missing-energyreportmodal-com-2026-04-12`
- **Commit**: `113e08c9c7c6695483bf9ecb9e02173d3efaea31`
- **Subject**: feat: add missing EnergyReportModal component to energy folder
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #64 — `rollback/refactor-consolidate-dashboardsidebar-2026-04-12`

- **Branch**: `rollback/refactor-consolidate-dashboardsidebar-2026-04-12`
- **Commit**: `82cc47b28972d9f31ef43a7606732429b5541c20`
- **Subject**: refactor: consolidate DashboardSidebar — layout/ is canonical, dashboard/ re-exports
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #65 — `rollback/chore-add-energyreportmodal-and-recomm-2026-04-12`

- **Branch**: `rollback/chore-add-energyreportmodal-and-recomm-2026-04-12`
- **Commit**: `e1cc564bc96d8d128dd079500a9e2ac28d626fdb`
- **Subject**: chore: add EnergyReportModal and RecommendationComponents to energy barrel
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #66 — `rollback/refactor-convert-dashboard-to-pure-bar-2026-04-12`

- **Branch**: `rollback/refactor-convert-dashboard-to-pure-bar-2026-04-12`
- **Commit**: `83cd6e540f4a084a735f1e8245526c1e7c0127df`
- **Subject**: refactor: convert dashboard/ to pure barrel re-export layer
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #67 — `rollback/fix-barrel-harden-all-4-export-consist-2026-04-12`

- **Branch**: `rollback/fix-barrel-harden-all-4-export-consist-2026-04-12`
- **Commit**: `125c32c05810b24b5d0cdcca9e1b6a72ed0451ef`
- **Subject**: fix(barrel): harden all 4 export consistency issues
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #68 — `rollback/arch-deprecation-notices-on-all-dashbo-2026-04-12`

- **Branch**: `rollback/arch-deprecation-notices-on-all-dashbo-2026-04-12`
- **Commit**: `3ea2f0ab8ccd10b2c3d0be39f74d374131f71c21`
- **Subject**: arch: deprecation notices on all dashboard/ shims + domain boundary ESLint rule + codemod migration script
- **Date**: 2026-04-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #69 — `rollback/arch-codemod-v2-catches-import-type-x-2026-04-13`

- **Branch**: `rollback/arch-codemod-v2-catches-import-type-x-2026-04-13`
- **Commit**: `fa3eefb2b7c6b04259a5d1dfb2a37c42f38d1e25`
- **Subject**: arch: codemod v2 catches import { type X } syntax + post-deletion ESLint resurrection guard
- **Date**: 2026-04-13
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #70 — `rollback/arch-component-ownership-contract-no-b-2026-04-13`

- **Branch**: `rollback/arch-component-ownership-contract-no-b-2026-04-13`
- **Commit**: `15d14b2e23082971db8fb1cbe1f7f5ff25d9af73`
- **Subject**: arch: component ownership contract + no-barrel ESLint rule + codemod v3 multiline/comment-safe
- **Date**: 2026-04-13
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #71 — `rollback/fix-repair-two-broken-imports-crashing-2026-04-13`

- **Branch**: `rollback/fix-repair-two-broken-imports-crashing-2026-04-13`
- **Commit**: `4c26e8f9552cb3f96a574b955a147adcb895dd5b`
- **Subject**: fix: repair two broken imports crashing the build
- **Date**: 2026-04-13
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #72 — `rollback/fix-resolve-all-21-typescript-build-er-2026-04-13`

- **Branch**: `rollback/fix-resolve-all-21-typescript-build-er-2026-04-13`
- **Commit**: `3a27dc6602fdc8d7b00958a49a225f9e0dd67b1f`
- **Subject**: fix: resolve all 21 TypeScript build errors
- **Date**: 2026-04-13
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #73 — `rollback/fix-correct-3-broken-shims-causing-ts2-2026-04-13`

- **Branch**: `rollback/fix-correct-3-broken-shims-causing-ts2-2026-04-13`
- **Commit**: `457fa6156deee4d63ad7dbca79d176c3172838ad`
- **Subject**: fix: correct 3 broken shims causing TS2305/TS2614 errors
- **Date**: 2026-04-13
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #74 — `rollback/merge-pull-request-177-from-rauell1-co-2026-04-13`

- **Branch**: `rollback/merge-pull-request-177-from-rauell1-co-2026-04-13`
- **Commit**: `d10c35c72081caa1c0482d6c2e13dfdd8bfaa5a8`
- **Subject**: Merge pull request #177 from rauell1/copilot/add-user-signup-functionality
- **Date**: 2026-04-13
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #75 — `rollback/merge-pull-request-178-from-rauell1-co-2026-04-13`

- **Branch**: `rollback/merge-pull-request-178-from-rauell1-co-2026-04-13`
- **Commit**: `12cd4a92b575d1f5be0a865c870d347271afbada`
- **Subject**: Merge pull request #178 from rauell1/copilot/add-vercel-plugin
- **Date**: 2026-04-13
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #76 — `rollback/merge-pull-request-179-from-rauell1-co-2026-04-13`

- **Branch**: `rollback/merge-pull-request-179-from-rauell1-co-2026-04-13`
- **Commit**: `95f1c25645973311c89fb846565abd01f1e13959`
- **Subject**: Merge pull request #179 from rauell1/copilot/regenerate-package-lock-json
- **Date**: 2026-04-13
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #77 — `rollback/fix-store-cast-fresh-to-savedscenario-2026-04-13`

- **Branch**: `rollback/fix-store-cast-fresh-to-savedscenario-2026-04-13`
- **Commit**: `13aea37c77a84d54f081f53c2943bb89072209f6`
- **Subject**: fix(store): cast fresh to SavedScenario[] to resolve TS spread type error
- **Date**: 2026-04-13
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #78 — `rollback/fix-deps-force-undici-7-24-0-and-deval-2026-04-13`

- **Branch**: `rollback/fix-deps-force-undici-7-24-0-and-deval-2026-04-13`
- **Commit**: `3574f257dfc92acdad0c4e113529dcf8401cc7d8`
- **Subject**: fix(deps): force undici>=7.24.0 and devalue>=5.3.2 via overrides (closes Dependabot #28-35)
- **Date**: 2026-04-13
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #79 — `rollback/fix-make-powerflowvisualization-respon-2026-04-13`

- **Branch**: `rollback/fix-make-powerflowvisualization-respon-2026-04-13`
- **Commit**: `3384d3890e51a8d65ed228753710343081be6388`
- **Subject**: fix: make PowerFlowVisualization responsive on small devices
- **Date**: 2026-04-13
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #80 — `rollback/fix-preserve-desktop-tree-layout-on-mo-2026-04-13`

- **Branch**: `rollback/fix-preserve-desktop-tree-layout-on-mo-2026-04-13`
- **Commit**: `35bd2d7ee5e41f0c7781e30ac434a0fe39740d62`
- **Subject**: fix: preserve desktop tree layout on mobile with horizontal scroll
- **Date**: 2026-04-13
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #81 — `rollback/feat-vertical-flow-layout-for-mobile-d-2026-04-13`

- **Branch**: `rollback/feat-vertical-flow-layout-for-mobile-d-2026-04-13`
- **Commit**: `c0fec2bf828d4ea90d6ed494e0099b38bcbb119e`
- **Subject**: feat: vertical flow layout for mobile, desktop tree unchanged
- **Date**: 2026-04-13
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #82 — `rollback/fix-replace-css-flex-connectors-with-s-2026-04-13`

- **Branch**: `rollback/fix-replace-css-flex-connectors-with-s-2026-04-13`
- **Commit**: `c5596e88bc5b084da7eb74d5b38b9f7c8c885598`
- **Subject**: fix: replace CSS flex connectors with SVG tree on mobile — no hanging lines
- **Date**: 2026-04-13
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #83 — `rollback/feat-wire-pyomo-milp-dispatch-optimize-2026-04-14-19f65ec`

- **Branch**: `rollback/feat-wire-pyomo-milp-dispatch-optimize-2026-04-14-19f65ec`
- **Commit**: `19f65ec45cd9e2df3aae5a720ef332b8fa27120f`
- **Subject**: feat: wire Pyomo MILP dispatch optimizer + block-structured simulation refactor (#182)
- **Date**: 2026-04-14
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #84 — `rollback/fix-physics-epra-2025-26-tariff-rates-2026-04-14-a4d5e0c`

- **Branch**: `rollback/fix-physics-epra-2025-26-tariff-rates-2026-04-14-a4d5e0c`
- **Commit**: `a4d5e0c96f335bacfca3c5997c4a5934b6bb4fa4`
- **Subject**: fix(physics): EPRA 2025/26 tariff rates, demand-charge savings, RTE, NOCT wind term, Nairobi TMY, V2G dead-band, seasonal naive forecast, vitest CI
- **Date**: 2026-04-14
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #85 — `rollback/feat-landing-page-magic-link-login-via-2026-04-14-f66c895`

- **Branch**: `rollback/feat-landing-page-magic-link-login-via-2026-04-14-f66c895`
- **Commit**: `f66c895cffb3fd02f072fed108334dfc2fb30355`
- **Subject**: feat: landing page + magic-link login via Resend (#183)
- **Date**: 2026-04-14
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #86 — `rollback/chore-add-nextauth-tables-to-prisma-sc-2026-04-14-d4a6249`

- **Branch**: `rollback/chore-add-nextauth-tables-to-prisma-sc-2026-04-14-d4a6249`
- **Commit**: `d4a62493b17c7010b40d48cc4aaf204d2a64d6f1`
- **Subject**: chore: add NextAuth tables to Prisma schema (Account, Session, VerificationToken)
- **Date**: 2026-04-14
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #87 — `rollback/fix-resolve-4-vercel-build-errors-184-2026-04-14-afc963a`

- **Branch**: `rollback/fix-resolve-4-vercel-build-errors-184-2026-04-14-afc963a`
- **Commit**: `afc963a4b008a8b82109f174ba5aeebcb11df273`
- **Subject**: fix: resolve 4 Vercel build errors (#184)
- **Date**: 2026-04-14
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #88 — `rollback/fix-bump-nodemailer-to-7-0-7-add-npmrc-2026-04-14-e059532`

- **Branch**: `rollback/fix-bump-nodemailer-to-7-0-7-add-npmrc-2026-04-14-e059532`
- **Commit**: `e0595320d0be4e277891ad7420a171feaafe1854`
- **Subject**: fix: bump nodemailer to ^7.0.7 + add .npmrc legacy-peer-deps (#185)
- **Date**: 2026-04-14
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #89 — `rollback/fix-rewrite-middleware-ts-with-explici-2026-04-14-c21763d`

- **Branch**: `rollback/fix-rewrite-middleware-ts-with-explici-2026-04-14-c21763d`
- **Commit**: `c21763d74ec91c8b2bb0e8915748c661df053fa9`
- **Subject**: fix: rewrite middleware.ts with explicit function export (Next.js 16) (#186)
- **Date**: 2026-04-14
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #90 — `rollback/feat-pyomo-milp-dispatch-optimizer-ui-2026-04-14-6e12cb6`

- **Branch**: `rollback/feat-pyomo-milp-dispatch-optimizer-ui-2026-04-14-6e12cb6`
- **Commit**: `6e12cb620c0429f1e3c3b5223ff3ad2e728004c1`
- **Subject**: feat: Pyomo MILP dispatch optimizer + UI full overhaul (#187)
- **Date**: 2026-04-14
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #91 — `rollback/feat-supabase-ssr-client-helpers-188-2026-04-15-d0464dc`

- **Branch**: `rollback/feat-supabase-ssr-client-helpers-188-2026-04-15-d0464dc`
- **Commit**: `d0464dcf4fc526f6b728d3087c7284a99f56e6fe`
- **Subject**: feat: Supabase SSR client helpers (#188)
- **Date**: 2026-04-15
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #92 — `rollback/merge-pull-request-189-from-rauell1-co-2026-04-15-4971c1e`

- **Branch**: `rollback/merge-pull-request-189-from-rauell1-co-2026-04-15-4971c1e`
- **Commit**: `4971c1ee4f0a6961c17c306d5a78d46d813d98dd`
- **Subject**: Merge pull request #189 from rauell1/copilot/safaricharge-landing-page-login-form
- **Date**: 2026-04-15
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #93 — `rollback/merge-pull-request-190-from-rauell1-co-2026-04-15-89a3747`

- **Branch**: `rollback/merge-pull-request-190-from-rauell1-co-2026-04-15-89a3747`
- **Commit**: `89a374712232239e79c37ef40d295abfbb278465`
- **Subject**: Merge pull request #190 from rauell1/copilot/fix-invalid-lockfile-warning
- **Date**: 2026-04-15
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #94 — `rollback/merge-pull-request-191-from-rauell1-co-2026-04-15-0e7df88`

- **Branch**: `rollback/merge-pull-request-191-from-rauell1-co-2026-04-15-0e7df88`
- **Commit**: `0e7df8810bd7d42b6669e8eb4e128c5cd45962d6`
- **Subject**: Merge pull request #191 from rauell1/copilot/ui-typography-improvements
- **Date**: 2026-04-15
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #95 — `rollback/merge-pull-request-192-from-rauell1-co-2026-04-15-5122ec6`

- **Branch**: `rollback/merge-pull-request-192-from-rauell1-co-2026-04-15-5122ec6`
- **Commit**: `5122ec689b462ea03e658adb9bd2698b59f9b392`
- **Subject**: Merge pull request #192 from rauell1/copilot/upgrade-safaricharge-dashboard
- **Date**: 2026-04-15
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #96 — `rollback/fix-set-royokola3-gmail-com-as-default-2026-04-15-3dcc31b`

- **Branch**: `rollback/fix-set-royokola3-gmail-com-as-default-2026-04-15-3dcc31b`
- **Commit**: `3dcc31b80323c1274edc60f6bb6f857252abd464`
- **Subject**: fix: set royokola3@gmail.com as default Resend from/admin address in auth
- **Date**: 2026-04-15
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #97 — `rollback/fix-set-royokola3-gmail-com-as-default-2026-04-15-48a84b5`

- **Branch**: `rollback/fix-set-royokola3-gmail-com-as-default-2026-04-15-48a84b5`
- **Commit**: `48a84b548d93432417cf1506bd3cb6ccffe5c014`
- **Subject**: fix: set royokola3@gmail.com as default Resend from address in forgot-password
- **Date**: 2026-04-15
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #98 — `rollback/merge-pull-request-193-from-rauell1-co-2026-04-15-63fda6a`

- **Branch**: `rollback/merge-pull-request-193-from-rauell1-co-2026-04-15-63fda6a`
- **Commit**: `63fda6addafdd06abb61eea9477524e6502666a0`
- **Subject**: Merge pull request #193 from rauell1/copilot/fix-signup-page-visual-issues
- **Date**: 2026-04-15
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #99 — `rollback/fix-surface-auth-env-health-checks-and-2026-04-15-3ea6fe6`

- **Branch**: `rollback/fix-surface-auth-env-health-checks-and-2026-04-15-3ea6fe6`
- **Commit**: `3ea6fe6a7d28a6e0ed28564883339420822a7ef4`
- **Subject**: fix: surface auth env health checks and fail fast on Resend errors
- **Date**: 2026-04-15
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #100 — `rollback/disable-sign-in-form-on-login-page-2026-04-15-745d012`

- **Branch**: `rollback/disable-sign-in-form-on-login-page-2026-04-15-745d012`
- **Commit**: `745d0127b05a48f647ec9a208055f110a6835608`
- **Subject**: disable sign-in form on login page
- **Date**: 2026-04-15
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #101 — `rollback/bypass-auth-for-demo-redesign-landing-2026-04-15-85832a5`

- **Branch**: `rollback/bypass-auth-for-demo-redesign-landing-2026-04-15-85832a5`
- **Commit**: `85832a5f79a6c9796515bce279a5a0295dd90956`
- **Subject**: bypass auth for /demo; redesign landing + login pages
- **Date**: 2026-04-15
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #102 — `rollback/redesign-new-landing-page-login-page-b-2026-04-15-992fa0d`

- **Branch**: `rollback/redesign-new-landing-page-login-page-b-2026-04-15-992fa0d`
- **Commit**: `992fa0db90517648084145812f9965ceba1f98eb`
- **Subject**: redesign: new landing page, login page, bypass auth → /demo access
- **Date**: 2026-04-15
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #103 — `rollback/fix-add-use-client-to-landing-page-to-2026-04-15-bfc0481`

- **Branch**: `rollback/fix-add-use-client-to-landing-page-to-2026-04-15-bfc0481`
- **Commit**: `bfc04814b8fd8330fb87ac30f0f683bd61022a89`
- **Subject**: fix: add 'use client' to landing page to allow event handlers
- **Date**: 2026-04-15
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #104 — `rollback/merge-pull-request-200-from-rauell1-co-2026-04-16-12e4b53`

- **Branch**: `rollback/merge-pull-request-200-from-rauell1-co-2026-04-16-12e4b53`
- **Commit**: `12e4b53417a1e503bc997ee853d6203b7e1a13d4`
- **Subject**: Merge pull request #200 from rauell1/copilot/add-configurable-performance-ratio
- **Date**: 2026-04-16
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #105 — `rollback/merge-pull-request-201-from-rauell1-co-2026-04-16-f3334b4`

- **Branch**: `rollback/merge-pull-request-201-from-rauell1-co-2026-04-16-f3334b4`
- **Commit**: `f3334b48e71c97d92bc15820c2788de36a87a574`
- **Subject**: Merge pull request #201 from rauell1/copilot/add-pv-sizing-calculator
- **Date**: 2026-04-16
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #106 — `rollback/merge-pull-request-202-from-rauell1-co-2026-04-16-515093a`

- **Branch**: `rollback/merge-pull-request-202-from-rauell1-co-2026-04-16-515093a`
- **Commit**: `515093a1d137b2382fa16237a0599bc7431e9eec`
- **Subject**: Merge pull request #202 from rauell1/copilot/add-on-grid-off-grid-simulation-paths
- **Date**: 2026-04-16
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #107 — `rollback/merge-pull-request-203-from-rauell1-co-2026-04-16-f67514d`

- **Branch**: `rollback/merge-pull-request-203-from-rauell1-co-2026-04-16-f67514d`
- **Commit**: `f67514d8ec36b111886425e71fb6b4807409d1a7`
- **Subject**: Merge pull request #203 from rauell1/copilot/add-social-impact-dashboard-panel
- **Date**: 2026-04-16
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #108 — `rollback/merge-pull-request-204-from-rauell1-co-2026-04-16-58e0529`

- **Branch**: `rollback/merge-pull-request-204-from-rauell1-co-2026-04-16-58e0529`
- **Commit**: `58e0529a71298d5cea99db38078b8a72bf516804`
- **Subject**: Merge pull request #204 from rauell1/copilot/feat-upgrade-csv-excel-export
- **Date**: 2026-04-16
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #109 — `rollback/feat-add-kenya-county-irradiance-prese-2026-04-16-3d5fbea`

- **Branch**: `rollback/feat-add-kenya-county-irradiance-prese-2026-04-16-3d5fbea`
- **Commit**: `3d5fbea4ac183c61a5ee06ac27d8e745836a3fec`
- **Subject**: feat: add Kenya county irradiance presets & social impact calculator
- **Date**: 2026-04-16
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #110 — `rollback/merge-pull-request-206-from-rauell1-co-2026-04-18-d27454e`

- **Branch**: `rollback/merge-pull-request-206-from-rauell1-co-2026-04-18-d27454e`
- **Commit**: `d27454e23be3aecadeda1bf5b81ad3f5bf337df6`
- **Subject**: Merge pull request #206 from rauell1/copilot/add-docs-grid-resilience-ev-charging
- **Date**: 2026-04-18
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #111 — `rollback/merge-pull-request-208-from-rauell1-co-2026-04-18-c4b35b4`

- **Branch**: `rollback/merge-pull-request-208-from-rauell1-co-2026-04-18-c4b35b4`
- **Commit**: `c4b35b4211a1755cc006853bcecb50b96e4730e7`
- **Subject**: Merge pull request #208 from rauell1/copilot/add-battery-simulation-engine
- **Date**: 2026-04-18
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #112 — `rollback/merge-pull-request-213-from-rauell1-co-2026-04-18-0f7355e`

- **Branch**: `rollback/merge-pull-request-213-from-rauell1-co-2026-04-18-0f7355e`
- **Commit**: `0f7355e3ffdc9dda4ea65b932808ce983fe45ca6`
- **Subject**: Merge pull request #213 from rauell1/copilot/add-inverter-simulation-module
- **Date**: 2026-04-18
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #113 — `rollback/merge-pull-request-214-from-rauell1-co-2026-04-18-1f1b43c`

- **Branch**: `rollback/merge-pull-request-214-from-rauell1-co-2026-04-18-1f1b43c`
- **Commit**: `1f1b43c2b5154ed1ddd9ebe25a685cb7e10581c5`
- **Subject**: Merge pull request #214 from rauell1/copilot/feat-ev-mobility-simulation-engine
- **Date**: 2026-04-18
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #114 — `rollback/merge-pull-request-215-from-rauell1-co-2026-04-18-64fd1b6`

- **Branch**: `rollback/merge-pull-request-215-from-rauell1-co-2026-04-18-64fd1b6`
- **Commit**: `64fd1b6c078b785219121dc34528ba984e1a05f2`
- **Subject**: Merge pull request #215 from rauell1/copilot/add-financial-modeling-engine
- **Date**: 2026-04-18
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #115 — `rollback/merge-pull-request-216-from-rauell1-co-2026-04-18-8407f30`

- **Branch**: `rollback/merge-pull-request-216-from-rauell1-co-2026-04-18-8407f30`
- **Commit**: `8407f30f414cc3757241baf0e85b4b3562497c0a`
- **Subject**: Merge pull request #216 from rauell1/copilot/add-energy-intelligence-page
- **Date**: 2026-04-18
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #116 — `rollback/merge-pull-request-217-from-rauell1-co-2026-04-18-2dcacf8`

- **Branch**: `rollback/merge-pull-request-217-from-rauell1-co-2026-04-18-2dcacf8`
- **Commit**: `2dcacf801117e3518a82f1042054eef3cba96e65`
- **Subject**: Merge pull request #217 from rauell1/copilot/fix-damaged-lockfile
- **Date**: 2026-04-18
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #117 — `rollback/merge-pull-request-194-from-rauell1-fi-2026-04-18-2eec621`

- **Branch**: `rollback/merge-pull-request-194-from-rauell1-fi-2026-04-18-2eec621`
- **Commit**: `2eec6211b2dc994f187761986cb4fd90f6ff5204`
- **Subject**: Merge pull request #194 from rauell1/fix/codebase-cleanup-p0-p1
- **Date**: 2026-04-18
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #118 — `rollback/merge-pull-request-218-from-rauell1-co-2026-04-18-a693beb`

- **Branch**: `rollback/merge-pull-request-218-from-rauell1-co-2026-04-18-a693beb`
- **Commit**: `a693bebe5e985a520c1b3739628a9e768b6a238b`
- **Subject**: Merge pull request #218 from rauell1/copilot/revamp-safaricharge-landing-page
- **Date**: 2026-04-18
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #119 — `rollback/merge-pull-request-219-from-rauell1-co-2026-04-18-3d6ad98`

- **Branch**: `rollback/merge-pull-request-219-from-rauell1-co-2026-04-18-3d6ad98`
- **Commit**: `3d6ad985891cb1d4d6c7115508c0c19e29534aa5`
- **Subject**: Merge pull request #219 from rauell1/codex/fix-ui-login-page
- **Date**: 2026-04-18
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #120 — `rollback/merge-pull-request-220-from-rauell1-co-2026-04-18-a1e884a`

- **Branch**: `rollback/merge-pull-request-220-from-rauell1-co-2026-04-18-a1e884a`
- **Commit**: `a1e884a15985eee7037cf21604acbe91889d8d20`
- **Subject**: Merge pull request #220 from rauell1/codex/fix-login-page-layout-and-dropdown-visibility
- **Date**: 2026-04-18
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #121 — `rollback/merge-pull-request-221-from-rauell1-co-2026-04-18-d4d8504`

- **Branch**: `rollback/merge-pull-request-221-from-rauell1-co-2026-04-18-d4d8504`
- **Commit**: `d4d85047e46d798093c76fb7e269f7e9741e8757`
- **Subject**: Merge pull request #221 from rauell1/codex/fix-sender-email-resend
- **Date**: 2026-04-18
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #122 — `rollback/merge-pull-request-222-from-rauell1-co-2026-04-18-baaa8f8`

- **Branch**: `rollback/merge-pull-request-222-from-rauell1-co-2026-04-18-baaa8f8`
- **Commit**: `baaa8f81ef84a8a340d84689aaf46a5d266ca843`
- **Subject**: Merge pull request #222 from rauell1/copilot/refactor-authentication-system
- **Date**: 2026-04-18
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #123 — `rollback/fix-clean-magic-link-login-page-full-v-2026-04-18-9aef114`

- **Branch**: `rollback/fix-clean-magic-link-login-page-full-v-2026-04-18-9aef114`
- **Commit**: `9aef114402e2c36e80e3c2a2a0edba2e5e8a1063`
- **Subject**: fix: clean magic-link login page — full viewport, no scroll, back-to-home link
- **Date**: 2026-04-18
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #124 — `rollback/fix-remove-flex-direction-column-from-2026-04-18-53841af`

- **Branch**: `rollback/fix-remove-flex-direction-column-from-2026-04-18-53841af`
- **Commit**: `53841af523e2f42fb7dbc94efaa16f9914a4e0a5`
- **Subject**: fix: remove flex-direction column from .page-shell to restore horizontal text flow
- **Date**: 2026-04-18
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #125 — `rollback/feat-implement-authentication-middlewa-2026-04-19-a5a5129`

- **Branch**: `rollback/feat-implement-authentication-middlewa-2026-04-19-a5a5129`
- **Commit**: `a5a512995c47528202e8ae42c8b85b8e3891cc1e`
- **Subject**: feat: implement authentication middleware for session management and user validation
- **Date**: 2026-04-19
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #126 — `rollback/refactor-code-structure-for-improved-r-2026-04-19-8c6f6f1`

- **Branch**: `rollback/refactor-code-structure-for-improved-r-2026-04-19-8c6f6f1`
- **Commit**: `8c6f6f15de5f44d5a9dc070102e5e121c4d2ced1`
- **Subject**: Refactor code structure for improved readability and maintainability
- **Date**: 2026-04-19
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #127 — `rollback/fix-add-packagemanager-field-to-packag-2026-04-19-ad059e8`

- **Branch**: `rollback/fix-add-packagemanager-field-to-packag-2026-04-19-ad059e8`
- **Commit**: `ad059e83361a62537b46b1ec4779b8facff78492`
- **Subject**: fix: add packageManager field to package.json
- **Date**: 2026-04-19
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #128 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-04-20-33ad9ef`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-04-20-33ad9ef`
- **Commit**: `33ad9efa563841aeaa85b14b9200a2d39ee5231e`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-04-20
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #129 — `rollback/feat-refactor-sizingpage-layout-and-in-2026-04-20-e479bc6`

- **Branch**: `rollback/feat-refactor-sizingpage-layout-and-in-2026-04-20-e479bc6`
- **Commit**: `e479bc6ac1163a17586fbb733f198af9ea7860d0`
- **Subject**: feat: Refactor SizingPage layout and introduce new form components
- **Date**: 2026-04-20
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #130 — `rollback/merge-branch-main-of-https-github-com-2026-04-20-b49f481`

- **Branch**: `rollback/merge-branch-main-of-https-github-com-2026-04-20-b49f481`
- **Commit**: `b49f481a6823aeb55cc5a6755d3a5cde559e7177`
- **Subject**: Merge branch 'main' of https://github.com/rauell1/safaricharge
- **Date**: 2026-04-20
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #131 — `rollback/merge-branch-main-of-https-github-com-2026-04-20-53993a8`

- **Branch**: `rollback/merge-branch-main-of-https-github-com-2026-04-20-53993a8`
- **Commit**: `53993a8ba053dac28d16007807bbcbf05c86d601`
- **Subject**: Merge branch 'main' of https://github.com/rauell1/safaricharge
- **Date**: 2026-04-20
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #132 — `rollback/merge-branch-main-of-https-github-com-2026-04-20-aea790d`

- **Branch**: `rollback/merge-branch-main-of-https-github-com-2026-04-20-aea790d`
- **Commit**: `aea790dced89aa58b17fae4b1684dc10ee1077cc`
- **Subject**: Merge branch 'main' of https://github.com/rauell1/safaricharge
- **Date**: 2026-04-20
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #133 — `rollback/merge-branch-main-of-https-github-com-2026-04-20-f6b8a09`

- **Branch**: `rollback/merge-branch-main-of-https-github-com-2026-04-20-f6b8a09`
- **Commit**: `f6b8a0936136194313debf373a3e5621af8219fd`
- **Subject**: Merge branch 'main' of https://github.com/rauell1/safaricharge
- **Date**: 2026-04-20
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #134 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-04-20-a81706d`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-04-20-a81706d`
- **Commit**: `a81706d01bad85de8819bf4bc5e50635508a845b`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-04-20
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #135 — `rollback/fix-layout-harden-hero-and-planner-col-2026-04-20-40a5c17`

- **Branch**: `rollback/fix-layout-harden-hero-and-planner-col-2026-04-20-40a5c17`
- **Commit**: `40a5c17b1a264aedd8cc67f05a324b8271c97b11`
- **Subject**: fix(layout): harden hero and planner column widths to prevent text collapse
- **Date**: 2026-04-20
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #136 — `rollback/merge-branch-main-of-https-github-com-2026-04-20-d69ba90`

- **Branch**: `rollback/merge-branch-main-of-https-github-com-2026-04-20-d69ba90`
- **Commit**: `d69ba90caf66483829cd5aa997967b807196b275`
- **Subject**: Merge branch 'main' of https://github.com/rauell1/safaricharge
- **Date**: 2026-04-20
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #137 — `rollback/merge-branch-main-of-https-github-com-2026-04-20-4cdb3f7`

- **Branch**: `rollback/merge-branch-main-of-https-github-com-2026-04-20-4cdb3f7`
- **Commit**: `4cdb3f7dfa9eeba19c6a55446e12df326decc2a5`
- **Subject**: Merge branch 'main' of https://github.com/rauell1/safaricharge
- **Date**: 2026-04-20
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #138 — `rollback/fix-routes-add-missing-ai-assistant-re-2026-04-20-0fa6f35`

- **Branch**: `rollback/fix-routes-add-missing-ai-assistant-re-2026-04-20-0fa6f35`
- **Commit**: `0fa6f351ca0caf9bd8fb881c9196bb97ad5cdf8f`
- **Subject**: fix(routes): add missing ai-assistant recommendation and configuration pages
- **Date**: 2026-04-20
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #139 — `rollback/merge-branch-main-of-https-github-com-2026-04-20-2ba304b`

- **Branch**: `rollback/merge-branch-main-of-https-github-com-2026-04-20-2ba304b`
- **Commit**: `2ba304bc258f06f61c8693ace82badbf7808ce57`
- **Subject**: Merge branch 'main' of https://github.com/rauell1/safaricharge
- **Date**: 2026-04-20
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #140 — `rollback/feat-implement-animatedloadingstate-co-2026-04-20-57fafc6`

- **Branch**: `rollback/feat-implement-animatedloadingstate-co-2026-04-20-57fafc6`
- **Commit**: `57fafc649e333a93437dc12534df7d0564bf59cd`
- **Subject**: feat: implement AnimatedLoadingState component and refactor loading screens to use it feat: add external upload guard with session storage management feat: enhance DashboardLayout with external upload notifications and state management fix: update DashboardSidebar logo implementation
- **Date**: 2026-04-20
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #141 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-04-21-928e688`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-04-21-928e688`
- **Commit**: `928e6886483b25b40b559a6f25223edf942fd1a1`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-04-21
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #142 — `rollback/feat-implement-theme-provider-and-togg-2026-04-21-91244f6`

- **Branch**: `rollback/feat-implement-theme-provider-and-togg-2026-04-21-91244f6`
- **Commit**: `91244f682d7ef2e798874ff85cee4cbb2f4fbf94`
- **Subject**: feat: implement theme provider and toggle components; update styles for light and dark modes
- **Date**: 2026-04-21
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #143 — `rollback/merge-branch-main-of-https-github-com-2026-04-21-c31658f`

- **Branch**: `rollback/merge-branch-main-of-https-github-com-2026-04-21-c31658f`
- **Commit**: `c31658f913088920dd96f6e2afe587fba65ededf`
- **Subject**: Merge branch 'main' of https://github.com/rauell1/safaricharge
- **Date**: 2026-04-21
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #144 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-04-22-58a7b62`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-04-22-58a7b62`
- **Commit**: `58a7b62a3525b1d75ca8c7466ef03be0415de55a`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-04-22
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #145 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-04-23-0a061c6`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-04-23-0a061c6`
- **Commit**: `0a061c6d5a10430ed251f55c6d0dab13107372c2`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-04-23
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #146 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-04-24-e660d4b`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-04-24-e660d4b`
- **Commit**: `e660d4b114d6a22ff942136fc206b399a32d4b63`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-04-24
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #147 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-04-25-3d81acd`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-04-25-3d81acd`
- **Commit**: `3d81acd00398ea4838420048bfe7a99002eae4c7`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-04-25
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #148 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-04-26-ebc4abc`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-04-26-ebc4abc`
- **Commit**: `ebc4abc905779f71b62a044d2a890b1c883e5c09`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-04-26
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #149 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-04-27-0d642fa`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-04-27-0d642fa`
- **Commit**: `0d642fa83d533f246bdfef3544a3f7d70b7709e8`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-04-27
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #150 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-04-28-78b6c80`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-04-28-78b6c80`
- **Commit**: `78b6c80804d484e7a2ecf6d2aac57eb6174430f2`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-04-28
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #151 — `rollback/feat-light-dark-mode-persistent-ai-pan-2026-04-28-3b9ad56`

- **Branch**: `rollback/feat-light-dark-mode-persistent-ai-pan-2026-04-28-3b9ad56`
- **Commit**: `3b9ad5676c4f0968254e746959736efbc5f3f12b`
- **Subject**: feat: light/dark mode, persistent AI panel & faster page transitions
- **Date**: 2026-04-28
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #152 — `rollback/fix-resolve-turbopack-generic-syntax-e-2026-04-28-37dc261`

- **Branch**: `rollback/fix-resolve-turbopack-generic-syntax-e-2026-04-28-37dc261`
- **Commit**: `37dc261267d56c184a63a0302f84448789bcf716`
- **Subject**: fix: resolve Turbopack generic syntax error in AIAssistant useState
- **Date**: 2026-04-28
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #153 — `rollback/fix-mobile-slider-icon-sizing-readabil-2026-04-28-3b264e6`

- **Branch**: `rollback/fix-mobile-slider-icon-sizing-readabil-2026-04-28-3b264e6`
- **Commit**: `3b264e60ed91a05573abcd943c631fb1d91f65c9`
- **Subject**: fix: mobile slider, icon sizing, readability, simulation-reset toast notification
- **Date**: 2026-04-28
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #154 — `rollback/fix-mobile-sliders-icon-auto-sizing-re-2026-04-28-3f3f940`

- **Branch**: `rollback/fix-mobile-sliders-icon-auto-sizing-re-2026-04-28-3f3f940`
- **Commit**: `3f3f940c1b0240e81e753aea3db01c69aa6c9c58`
- **Subject**: fix: mobile sliders, icon auto-sizing, readability, persistent sim-reset toast
- **Date**: 2026-04-28
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #155 — `rollback/feat-default-light-mode-strict-theme-t-2026-04-28-a144876`

- **Branch**: `rollback/feat-default-light-mode-strict-theme-t-2026-04-28-a144876`
- **Commit**: `a144876e3fe7225c6e6f05b5705b0b76e0b01de0`
- **Subject**: feat: default light mode, strict theme tokens, dark/light toggle in sidebar footer
- **Date**: 2026-04-28
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #156 — `rollback/fix-toast-only-on-site-leave-seamless-2026-04-28-65961c2`

- **Branch**: `rollback/fix-toast-only-on-site-leave-seamless-2026-04-28-65961c2`
- **Commit**: `65961c222f4a8db6f9eeacc5a4ee8080380b5d9b`
- **Subject**: fix: toast only on site-leave, seamless nav, strip sidebar descriptions
- **Date**: 2026-04-28
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #157 — `rollback/feat-floating-ai-button-landing-light-2026-04-28-23140b0`

- **Branch**: `rollback/feat-floating-ai-button-landing-light-2026-04-28-23140b0`
- **Commit**: `23140b05fb1f6c8d505784b266da8189bff70b20`
- **Subject**: feat: floating AI button, landing light mode, full color token compliance
- **Date**: 2026-04-28
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #158 — `rollback/feat-export-page-clean-navbar-fix-popu-2026-04-28-c036e8c`

- **Branch**: `rollback/feat-export-page-clean-navbar-fix-popu-2026-04-28-c036e8c`
- **Commit**: `c036e8c0255dc7400690ba4e439f6f2c3bd95fa1`
- **Subject**: feat: export page, clean navbar, fix popups, graphs zip, multi-sheet CSV
- **Date**: 2026-04-28
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #159 — `rollback/fix-export-remove-pdfmake-xlsx-deps-fi-2026-04-28-1ab8c7d`

- **Branch**: `rollback/fix-export-remove-pdfmake-xlsx-deps-fi-2026-04-28-1ab8c7d`
- **Commit**: `1ab8c7deabe19556d1e6e64751cd39e144f30f9d`
- **Subject**: fix(export): remove pdfmake/xlsx deps, fix useSimulationStore 404 — use zero-dep PDF builder + jszip CSV multi-sheet
- **Date**: 2026-04-28
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #160 — `rollback/fix-export-horizontal-card-layout-remo-2026-04-28-a6928d1`

- **Branch**: `rollback/fix-export-horizontal-card-layout-remo-2026-04-28-a6928d1`
- **Commit**: `a6928d1249dd1faffed8cef0fe5b779a2d742e2a`
- **Subject**: fix(export): horizontal card layout, remove all em dashes and long hyphens
- **Date**: 2026-04-28
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #161 — `rollback/fix-horizontal-text-alignment-in-popup-2026-04-28-4e0a0bf`

- **Branch**: `rollback/fix-horizontal-text-alignment-in-popup-2026-04-28-4e0a0bf`
- **Commit**: `4e0a0bf7888a02dd464b8501e04e78b877fe08f7`
- **Subject**: fix: horizontal text alignment in popups/status bars + remove long hyphens throughout
- **Date**: 2026-04-28
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #162 — `rollback/fix-dialog-background-border-text-toke-2026-04-28-436c0bc`

- **Branch**: `rollback/fix-dialog-background-border-text-toke-2026-04-28-436c0bc`
- **Commit**: `436c0bcb58aed3775779a2c6716659170317b470`
- **Subject**: fix: dialog background/border/text tokens — use project CSS vars not shadcn bg-background
- **Date**: 2026-04-28
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #163 — `rollback/fix-patch-alert-dialog-sheet-globals-c-2026-04-28-8b62765`

- **Branch**: `rollback/fix-patch-alert-dialog-sheet-globals-c-2026-04-28-8b62765`
- **Commit**: `8b62765a0f19274a7bc0898d30c86742f3a5da1d`
- **Subject**: fix: patch alert-dialog + sheet + globals.css so ALL shadcn overlay components use project design tokens
- **Date**: 2026-04-28
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #164 — `rollback/fix-dialog-z-index-centering-scroll-an-2026-04-28-3758ecf`

- **Branch**: `rollback/fix-dialog-z-index-centering-scroll-an-2026-04-28-3758ecf`
- **Commit**: `3758ecf1d400c7001471f563234bc12b03c1d644`
- **Subject**: fix: dialog z-index, centering, scroll, and overflow across all pages
- **Date**: 2026-04-28
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #165 — `rollback/feat-add-persistent-floating-ai-button-2026-04-28-83a8f1e`

- **Branch**: `rollback/feat-add-persistent-floating-ai-button-2026-04-28-83a8f1e`
- **Commit**: `83a8f1e430a33bc399761f453f4d015c2398c9d8`
- **Subject**: feat: add persistent floating AI button (FAB) + wire mobile nav AI toggle
- **Date**: 2026-04-28
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #166 — `rollback/fix-sidebar-ai-assistant-item-toggles-2026-04-28-d3a5cef`

- **Branch**: `rollback/fix-sidebar-ai-assistant-item-toggles-2026-04-28-d3a5cef`
- **Commit**: `d3a5cef9b107db36285303654f4c1c40ffca0333`
- **Subject**: fix: sidebar AI Assistant item toggles panel instead of navigating to /ai-assistant
- **Date**: 2026-04-28
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #167 — `rollback/fix-resolve-dialog-modal-narrow-strip-2026-04-28-f343af3`

- **Branch**: `rollback/fix-resolve-dialog-modal-narrow-strip-2026-04-28-f343af3`
- **Commit**: `f343af3686433eb60b7787409949986824e395cc`
- **Subject**: fix: resolve dialog/modal narrow-strip rendering across all pages
- **Date**: 2026-04-28
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #168 — `rollback/fix-move-overflow-x-guard-off-html-bod-2026-04-28-fd45e75`

- **Branch**: `rollback/fix-move-overflow-x-guard-off-html-bod-2026-04-28-fd45e75`
- **Commit**: `fd45e75e049535273721a11f467898770ffd7e47`
- **Subject**: fix: move overflow-x guard off html/body to fix dialog centering
- **Date**: 2026-04-28
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #169 — `rollback/fix-remove-overflow-x-hidden-and-trans-2026-04-28-52c9631`

- **Branch**: `rollback/fix-remove-overflow-x-hidden-and-trans-2026-04-28-52c9631`
- **Commit**: `52c9631e4ed9383cf5014a327a2d20bb84204984`
- **Subject**: fix: remove overflow-x-hidden and transform-creating wrappers from DashboardLayout
- **Date**: 2026-04-28
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #170 — `rollback/fix-pin-all-radix-portals-to-modal-roo-2026-04-28-43cc568`

- **Branch**: `rollback/fix-pin-all-radix-portals-to-modal-roo-2026-04-28-43cc568`
- **Commit**: `43cc568c837f63825f2ad8b54b382609e7f98f28`
- **Subject**: fix: pin all Radix portals to #modal-root at <body> level
- **Date**: 2026-04-28
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #171 — `rollback/feat-move-save-scenario-from-navbar-mo-2026-04-28-cdef08f`

- **Branch**: `rollback/feat-move-save-scenario-from-navbar-mo-2026-04-28-cdef08f`
- **Commit**: `cdef08f6eee0bfe72ed19087cdfe71392dd49cf5`
- **Subject**: feat: move Save Scenario from navbar modal into Scenarios page inline section
- **Date**: 2026-04-28
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #172 — `rollback/feat-move-pv-sizing-from-navbar-into-s-2026-04-28-0c7a21c`

- **Branch**: `rollback/feat-move-pv-sizing-from-navbar-into-s-2026-04-28-0c7a21c`
- **Commit**: `0c7a21c536f459cef61a50321444f9808396f359`
- **Subject**: feat: move PV Sizing from navbar into System Configuration page
- **Date**: 2026-04-28
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #173 — `rollback/chore-record-branch-cleanup-for-rollba-2026-04-28-bd57230`

- **Branch**: `rollback/chore-record-branch-cleanup-for-rollba-2026-04-28-bd57230`
- **Commit**: `bd57230f9f8750f86436a84511e194745bcdde87`
- **Subject**: chore: record branch cleanup for rollback reference (2026-04-28)
- **Date**: 2026-04-28
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #174 — `rollback/fix-resolve-dependency-vulnerabilities-2026-05-02-b6dc6e0`

- **Branch**: `rollback/fix-resolve-dependency-vulnerabilities-2026-05-02-b6dc6e0`
- **Commit**: `b6dc6e0a8e41f6c1aa3ba9e3b85034bfbdba5429`
- **Subject**: fix: resolve dependency vulnerabilities
- **Date**: 2026-05-02
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #175 — `rollback/fix-normalize-lockfile-for-vercel-inst-2026-05-02-5724279`

- **Branch**: `rollback/fix-normalize-lockfile-for-vercel-inst-2026-05-02-5724279`
- **Commit**: `5724279d493acdafd2c0316034f38469865b8927`
- **Subject**: fix: normalize lockfile for vercel install
- **Date**: 2026-05-02
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #176 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-02-03d0656`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-02-03d0656`
- **Commit**: `03d06568172f56e7035b4507e45c5abeadb21bf0`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-05-02
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #177 — `rollback/fix-complete-pv-sizing-configuration-m-2026-05-02-58f4b1a`

- **Branch**: `rollback/fix-complete-pv-sizing-configuration-m-2026-05-02-58f4b1a`
- **Commit**: `58f4b1a561f4d7561dea4823bff9701d9d852169`
- **Subject**: fix: complete pv sizing configuration move
- **Date**: 2026-05-02
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #178 — `rollback/fix-clean-dashboard-mobile-navigation-2026-05-02-d70f295`

- **Branch**: `rollback/fix-clean-dashboard-mobile-navigation-2026-05-02-d70f295`
- **Commit**: `d70f2956d82aacd61debb7cdbe0020dd6d00a420`
- **Subject**: fix: clean dashboard mobile navigation and themed panels
- **Date**: 2026-05-02
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #179 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-03-2e3d934`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-03-2e3d934`
- **Commit**: `2e3d934d18dc09b89af8f5a247418711c20e9e70`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-05-03
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #180 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-04-d36adcb`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-04-d36adcb`
- **Commit**: `d36adcb2315920138f67bf03e24966ab26a905f0`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-05-04
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #181 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-05-68fbdbd`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-05-68fbdbd`
- **Commit**: `68fbdbd38451c6c5973bac4c3eb09d8201582a5d`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-05-05
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #182 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-06-610ece3`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-06-610ece3`
- **Commit**: `610ece3a8a3e4ed8c0820d2b5d780ee274519984`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-05-06
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #183 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-07-76d01a0`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-07-76d01a0`
- **Commit**: `76d01a051f5f7b18529ee10f057133ac66206ab7`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-05-07
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #184 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-08-190553a`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-08-190553a`
- **Commit**: `190553a1997734c80ecb929bff8ab787a6f94361`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-05-08
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #185 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-09-f14e5dd`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-09-f14e5dd`
- **Commit**: `f14e5dd749923cf3884cc5a23705d18dc85a2c4f`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-05-09
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #186 — `rollback/merge-pull-request-242-from-rauell1-cl-2026-05-09-83682b1`

- **Branch**: `rollback/merge-pull-request-242-from-rauell1-cl-2026-05-09-83682b1`
- **Commit**: `83682b1645d63b1296174c06044265e8cb1c931b`
- **Subject**: Merge pull request #242 from rauell1/claude/fix-bugs-improve-ui-G0zsr
- **Date**: 2026-05-09
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #187 — `rollback/merge-fix-bugs-improve-ui-add-logout-e-2026-05-09-aa37128`

- **Branch**: `rollback/merge-fix-bugs-improve-ui-add-logout-e-2026-05-09-aa37128`
- **Commit**: `aa3712880e16f3c166d8a14a9a8b2e1f55f83dc6`
- **Subject**: Merge: fix bugs, improve UI, add logout, enforce mandatory signup
- **Date**: 2026-05-09
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #188 — `rollback/merge-pull-request-244-from-rauell1-cl-2026-05-09-f4b8ba5`

- **Branch**: `rollback/merge-pull-request-244-from-rauell1-cl-2026-05-09-f4b8ba5`
- **Commit**: `f4b8ba5b62d0dcce7a49f9130dd71bfd5fe122aa`
- **Subject**: Merge pull request #244 from rauell1/claude/fix-bugs-improve-ui-G0zsr
- **Date**: 2026-05-09
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #189 — `rollback/merge-pull-request-245-from-rauell1-cl-2026-05-10-7e34dc3`

- **Branch**: `rollback/merge-pull-request-245-from-rauell1-cl-2026-05-10-7e34dc3`
- **Commit**: `7e34dc336f0e3f66b2d93c0509b5ad268a62eee2`
- **Subject**: Merge pull request #245 from rauell1/claude/fix-bugs-improve-ui-G0zsr
- **Date**: 2026-05-10
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #190 — `rollback/merge-pull-request-246-from-rauell1-cl-2026-05-10-889a0db`

- **Branch**: `rollback/merge-pull-request-246-from-rauell1-cl-2026-05-10-889a0db`
- **Commit**: `889a0db976b302ad24343e020dbb878e316a280b`
- **Subject**: Merge pull request #246 from rauell1/claude/fix-bugs-improve-ui-G0zsr
- **Date**: 2026-05-10
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #191 — `rollback/fix-bugs-improve-ui-location-sync-live-2026-05-10-2be6dcc`

- **Branch**: `rollback/fix-bugs-improve-ui-location-sync-live-2026-05-10-2be6dcc`
- **Commit**: `2be6dccdb95159eac01a2b036b4aee1c4903ba05`
- **Subject**: Fix bugs & improve UI: location sync, live nodes, dark mode (#247)
- **Date**: 2026-05-10
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #192 — `rollback/docs-auto-regenerate-readme-md-skip-ci-2026-05-09-dfbffcf`

- **Branch**: `rollback/docs-auto-regenerate-readme-md-skip-ci-2026-05-09-dfbffcf`
- **Commit**: `dfbffcf5f4f05d7bdf3ef2bea2709962ca49c77e`
- **Subject**: docs(auto): regenerate README.md [skip ci]
- **Date**: 2026-05-09
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #193 — `rollback/improve-sld-ac-bus-visibility-configur-2026-05-10-cb1d1f1`

- **Branch**: `rollback/improve-sld-ac-bus-visibility-configur-2026-05-10-cb1d1f1`
- **Commit**: `cb1d1f1af1410b0a91174774a7a000ca619ddc24`
- **Subject**: Improve SLD: AC Bus visibility, configurable EV & inverter panels (#249)
- **Date**: 2026-05-10
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #194 — `rollback/africa-inverter-presets-move-config-to-2026-05-10-1849c7c`

- **Branch**: `rollback/africa-inverter-presets-move-config-to-2026-05-10-1849c7c`
- **Commit**: `1849c7c8ac8c0d99dbb650cb9524ae0a422e36d7`
- **Subject**: Africa inverter presets, move config to System Config, add PDF report
- **Date**: 2026-05-10
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #195 — `rollback/docs-auto-regenerate-readme-md-skip-ci-2026-05-10-226a27e`

- **Branch**: `rollback/docs-auto-regenerate-readme-md-skip-ci-2026-05-10-226a27e`
- **Commit**: `226a27e8d07cabfb0ae95035b74aa51c415142dd`
- **Subject**: docs(auto): regenerate README.md [skip ci]
- **Date**: 2026-05-10
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #196 — `rollback/real-hardware-specs-from-deye-jinko-da-2026-05-10-909d6f8`

- **Branch**: `rollback/real-hardware-specs-from-deye-jinko-da-2026-05-10-909d6f8`
- **Commit**: `909d6f81b15934f1c6d033c0306708d54aeb8ee9`
- **Subject**: Real hardware specs from Deye & Jinko datasheets wired into simulation
- **Date**: 2026-05-10
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #197 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-10-07f7b6f`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-10-07f7b6f`
- **Commit**: `07f7b6f36d3b942d8406f62efbe53c4e77c022e6`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-05-10
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #198 — `rollback/feat-add-branddocshub-component-with-t-2026-05-10-89eebfc`

- **Branch**: `rollback/feat-add-branddocshub-component-with-t-2026-05-10-89eebfc`
- **Commit**: `89eebfca76db306ef79146825d41d861be90d6bf`
- **Subject**: feat: add BrandDocsHub component with Tier 1 brand documentation links
- **Date**: 2026-05-10
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #199 — `rollback/feat-sim-wire-catalog-datasheet-specs-2026-05-10-99ab6c8`

- **Branch**: `rollback/feat-sim-wire-catalog-datasheet-specs-2026-05-10-99ab6c8`
- **Commit**: `99ab6c8a2bbbd913a67fcb6eba3de45695c8e404`
- **Subject**: feat(sim): wire catalog datasheet specs into physics engine
- **Date**: 2026-05-10
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #200 — `rollback/add-useinstalledcomponents-hook-and-ca-2026-05-10-b3c6b41`

- **Branch**: `rollback/add-useinstalledcomponents-hook-and-ca-2026-05-10-b3c6b41`
- **Commit**: `b3c6b414db55e9095ef2e1c2e58a0631f9376641`
- **Subject**: Add useInstalledComponents hook and catalog-driven wiring for installed components
- **Date**: 2026-05-10
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #201 — `rollback/wire-installed-catalog-ids-into-system-2026-05-10-7482d1d`

- **Branch**: `rollback/wire-installed-catalog-ids-into-system-2026-05-10-7482d1d`
- **Commit**: `7482d1da8c83c694d6773c9404752db6732354a0`
- **Subject**: Wire installed catalog IDs into SystemConfiguration, add installed-components summary helper, and feed catalog-based physics into simulation
- **Date**: 2026-05-10
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #202 — `rollback/add-setsystemmode-action-to-keep-ui-sy-2026-05-10-5a61fea`

- **Branch**: `rollback/add-setsystemmode-action-to-keep-ui-sy-2026-05-10-5a61fea`
- **Commit**: `5a61fea9a0020cd351876be26a41e67e6b3ac2b3`
- **Subject**: Add setSystemMode action to keep UI system type and simulation mode in sync
- **Date**: 2026-05-10
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #203 — `rollback/rename-system-type-installation-type-i-2026-05-10-e6e0d1d`

- **Branch**: `rollback/rename-system-type-installation-type-i-2026-05-10-e6e0d1d`
- **Commit**: `e6e0d1de7941526325171eb67e0f229d2a59016b`
- **Subject**: rename System Type → Installation Type in PV sizing section to reduce UI ambiguity with System Mode simulation control
- **Date**: 2026-05-10
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #204 — `rollback/feat-wire-real-world-physics-from-cata-2026-05-10-900a10c`

- **Branch**: `rollback/feat-wire-real-world-physics-from-cata-2026-05-10-900a10c`
- **Commit**: `900a10c106ea3600126c92c4786c2b5e1d55270f`
- **Subject**: feat: wire real-world physics from catalog IDs into simulation engine
- **Date**: 2026-05-10
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #205 — `rollback/merge-pull-request-254-from-rauell1-co-2026-05-10-cdb3b7e`

- **Branch**: `rollback/merge-pull-request-254-from-rauell1-co-2026-05-10-cdb3b7e`
- **Commit**: `cdb3b7eaf6340452f3e82e0e66e81f19b1abc39c`
- **Subject**: Merge pull request #254 from rauell1/copilot/enhance-solar-simulation-engine
- **Date**: 2026-05-10
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #206 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-11-67191a2`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-11-67191a2`
- **Commit**: `67191a2c02414f1876ad9d7d91ada77eecba0937`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-05-11
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #207 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-12-c8099e6`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-12-c8099e6`
- **Commit**: `c8099e62025c92f9fc34a4eb6df64d27ead078a1`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-05-12
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #208 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-22-330c058`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-22-330c058`
- **Commit**: `330c05862324b8a79e16fad7d14dff39e9085ff3`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-05-22
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #209 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-23-e265115`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-23-e265115`
- **Commit**: `e2651152b0448d8d92e484188425a8258b12d61b`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-05-23
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #210 — `rollback/production-release-hardware-specs-secu-2026-05-23-2bd2f7c`

- **Branch**: `rollback/production-release-hardware-specs-secu-2026-05-23-2bd2f7c`
- **Commit**: `2bd2f7c5fcca0211af42065c0b617e29ba3f5431`
- **Subject**: Production release: hardware specs, security hardening, agent improvements (#255)
- **Date**: 2026-05-23
- **Changed**: 16 file(s), +1031/-250 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #211 — `rollback/fix-ci-failures-typescript-errors-lint-2026-05-23-5e70f20`

- **Branch**: `rollback/fix-ci-failures-typescript-errors-lint-2026-05-23-5e70f20`
- **Commit**: `5e70f20230c7c8e3b7850deb34a67825f7bdcbe5`
- **Subject**: Fix CI failures: TypeScript errors, lint rules, test path alias (#256)
- **Date**: 2026-05-23
- **Changed**: 10 file(s), +42/-26 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #212 — `rollback/fix-auth-ai-resolve-next-js-16-duplica-2026-05-23-fa4b668`

- **Branch**: `rollback/fix-auth-ai-resolve-next-js-16-duplica-2026-05-23-fa4b668`
- **Commit**: `fa4b668b73f2eb49f272704ab07a4f0483cefb9a`
- **Subject**: fix(auth,ai): resolve Next.js 16 duplicate middleware conflict and AI Assistant prerender TypeError
- **Date**: 2026-05-23
- **Changed**: 4 file(s), +10/-84 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #213 — `rollback/merge-pull-request-257-from-rauell1-co-2026-05-23-925f780`

- **Branch**: `rollback/merge-pull-request-257-from-rauell1-co-2026-05-23-925f780`
- **Commit**: `925f780040bfcc25bad65d479b56f6b2e232b8ac`
- **Subject**: Merge pull request #257 from rauell1/copilot/fix-invalid-version-entries
- **Date**: 2026-05-23
- **Changed**: 1 file(s), +17/-0 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #214 — `rollback/refactor-overhaul-safaricharge-physics-2026-05-23-85f3943`

- **Branch**: `rollback/refactor-overhaul-safaricharge-physics-2026-05-23-85f3943`
- **Commit**: `85f3943d64be897e792d827185c02d2019a8d0b2`
- **Subject**: refactor: Overhaul SafariCharge physics simulation pipeline for accuracy, dynamic soiling, grid frequency coupling, and CV tapering
- **Date**: 2026-05-23
- **Changed**: 12 file(s), +695/-719 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #215 — `rollback/feat-implement-secure-beautiful-backen-2026-05-23-c1bd302`

- **Branch**: `rollback/feat-implement-secure-beautiful-backen-2026-05-23-c1bd302`
- **Commit**: `c1bd3027ca3118891068703ac9adff456f8bf070`
- **Subject**: feat: implement secure, beautiful Backend Admin Dashboard layer with microgrid topology flow maps, customizable graphs, raw logs, and A4 reports
- **Date**: 2026-05-23
- **Changed**: 4 file(s), +1363/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #216 — `rollback/feat-add-real-time-supabase-connection-2026-05-23-9133f08`

- **Branch**: `rollback/feat-add-real-time-supabase-connection-2026-05-23-9133f08`
- **Commit**: `9133f08deae0e8db5437d24b32547c46d75b4548`
- **Subject**: feat: add real-time Supabase connection status check and direct cloud portal link to admin workspace
- **Date**: 2026-05-23
- **Changed**: 1 file(s), +117/-4 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #217 — `rollback/merge-origin-main-into-feature-branch-2026-05-23-e2bca70`

- **Branch**: `rollback/merge-origin-main-into-feature-branch-2026-05-23-e2bca70`
- **Commit**: `e2bca702db783b53657554dcf582e301786d26a7`
- **Subject**: Merge origin/main into feature branch; resolve conflicts
- **Date**: 2026-05-23
- **Changed**: 22 file(s), +2284/-810 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #218 — `rollback/merge-remote-tracking-branch-origin-ma-2026-05-23-fc50ad9`

- **Branch**: `rollback/merge-remote-tracking-branch-origin-ma-2026-05-23-fc50ad9`
- **Commit**: `fc50ad9b3e8b12da20b0372340a1b387f34ede4b`
- **Subject**: Merge remote-tracking branch 'origin/main'
- **Date**: 2026-05-23
- **Changed**: 3 file(s), +37/-15 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #219 — `rollback/fix-make-admin-dashboard-login-credent-2026-05-23-e6e0263`

- **Branch**: `rollback/fix-make-admin-dashboard-login-credent-2026-05-23-e6e0263`
- **Commit**: `e6e0263557de81a1cd71c9c1b96f746a5b0d71cd`
- **Subject**: fix: make admin dashboard login credentials validation extremely robust and flexible to prevent typos or field swaps
- **Date**: 2026-05-23
- **Changed**: 1 file(s), +6/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #220 — `rollback/feat-implement-advanced-operator-conso-2026-05-23-ebf24aa`

- **Branch**: `rollback/feat-implement-advanced-operator-conso-2026-05-23-ebf24aa`
- **Commit**: `ebf24aa143d2413d5fde563d75a95707b6c579fc`
- **Subject**: feat: implement advanced operator console improvements: interactive SVG hovers, real-time Supabase sync logs tab, and write-back configuration override panel
- **Date**: 2026-05-23
- **Changed**: 1 file(s), +374/-92 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #221 — `rollback/merge-remote-tracking-branch-origin-ma-2026-05-23-1638082`

- **Branch**: `rollback/merge-remote-tracking-branch-origin-ma-2026-05-23-1638082`
- **Commit**: `16380826147dfb86a8dc9712ee6a2b19665f9f01`
- **Subject**: Merge remote-tracking branch 'origin/main'
- **Date**: 2026-05-23
- **Changed**: 5 file(s), +420/-94 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #222 — `rollback/merge-remote-tracking-branch-origin-ma-2026-05-23-f598a72`

- **Branch**: `rollback/merge-remote-tracking-branch-origin-ma-2026-05-23-f598a72`
- **Commit**: `f598a72767bf9cb8d7ec291c474a3f4af5478476`
- **Subject**: Merge remote-tracking branch 'origin/main'
- **Date**: 2026-05-23
- **Changed**: 3 file(s), +17/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #223 — `rollback/merge-remote-tracking-branch-origin-ma-2026-05-23-3a70a2f`

- **Branch**: `rollback/merge-remote-tracking-branch-origin-ma-2026-05-23-3a70a2f`
- **Commit**: `3a70a2f68e7941461f0c04716399506d972f7a40`
- **Subject**: Merge remote-tracking branch 'origin/main'
- **Date**: 2026-05-23
- **Changed**: 3 file(s), +14/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #224 — `rollback/merge-pull-request-258-from-rauell1-co-2026-05-24-af9cd36`

- **Branch**: `rollback/merge-pull-request-258-from-rauell1-co-2026-05-24-af9cd36`
- **Commit**: `af9cd36250aca9fa73866f226e819cd4c6541b14`
- **Subject**: Merge pull request #258 from rauell1/copilot/fix-middleware-conflict
- **Date**: 2026-05-24
- **Changed**: 2 file(s), +12/-33 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #225 — `rollback/fix-resolve-typescript-server-client-n-2026-05-24-7562f17`

- **Branch**: `rollback/fix-resolve-typescript-server-client-n-2026-05-24-7562f17`
- **Commit**: `7562f17825524b7eb13bfd698d0cd567201b8bbd`
- **Subject**: fix: resolve TypeScript server client null-safety crashes on Vercel deployment
- **Date**: 2026-05-24
- **Changed**: 9 file(s), +51/-23 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #226 — `rollback/fix-add-vercel-environment-naming-fall-2026-05-24-bd70b8e`

- **Branch**: `rollback/fix-add-vercel-environment-naming-fall-2026-05-24-bd70b8e`
- **Commit**: `bd70b8e1f427975a6be76e0475343575d7ee16e3`
- **Subject**: fix: add Vercel environment naming fallbacks for Supabase client
- **Date**: 2026-05-24
- **Changed**: 6 file(s), +13/-13 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #227 — `rollback/feat-enforce-email-confirmation-checks-2026-05-24-f2ed12c`

- **Branch**: `rollback/feat-enforce-email-confirmation-checks-2026-05-24-f2ed12c`
- **Commit**: `f2ed12cb82cd13b420f383d5fef00f800559bd83`
- **Subject**: feat: enforce email confirmation checks for routing and authentication
- **Date**: 2026-05-24
- **Changed**: 4 file(s), +11/-3 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #228 — `rollback/feat-simplify-registration-by-removing-2026-05-24-257e25b`

- **Branch**: `rollback/feat-simplify-registration-by-removing-2026-05-24-257e25b`
- **Commit**: `257e25bb5976d6cab82970e8dec263e5872b340c`
- **Subject**: feat: simplify registration by removing site details and enable auto-seeding of admin email
- **Date**: 2026-05-24
- **Changed**: 5 file(s), +121/-75 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #229 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-24-d7497cc`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-24-d7497cc`
- **Commit**: `d7497ccd01823e27d706ba2262e1eb196939e7a9`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-05-24
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #230 — `rollback/fix-concurrency-atomic-simulation-save-2026-05-24-b42c555`

- **Branch**: `rollback/fix-concurrency-atomic-simulation-save-2026-05-24-b42c555`
- **Commit**: `b42c5552555407af0cb8ba280f0fc196dcc2121f`
- **Subject**: fix(concurrency): atomic simulation saves, scenario rollback, and cache race
- **Date**: 2026-05-24
- **Changed**: 4 file(s), +436/-221 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #231 — `rollback/feat-security-audit-log-org-scoping-au-2026-05-24-2137ca1`

- **Branch**: `rollback/feat-security-audit-log-org-scoping-au-2026-05-24-2137ca1`
- **Commit**: `2137ca1ccb298c53f066d5db3ec61997718756e9`
- **Subject**: feat(security): audit log, org scoping, auth middleware, and RBAC
- **Date**: 2026-05-24
- **Changed**: 5 file(s), +569/-2 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #232 — `rollback/merge-pull-request-259-from-rauell1-co-2026-05-24-8e2dade`

- **Branch**: `rollback/merge-pull-request-259-from-rauell1-co-2026-05-24-8e2dade`
- **Commit**: `8e2dade4fcbca74ac1a605b2ee0a1b85e3ebac24`
- **Subject**: Merge pull request #259 from rauell1/copilot/fix-middleware-proxy-issue
- **Date**: 2026-05-24
- **Changed**: 2 file(s), +64/-97 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #233 — `rollback/feat-remove-login-system-redirect-unau-2026-05-24-4fee87f`

- **Branch**: `rollback/feat-remove-login-system-redirect-unau-2026-05-24-4fee87f`
- **Commit**: `4fee87f7c0ae4b132c8f1a1344723c11cfcdaf5d`
- **Subject**: feat: remove login system; redirect unauthenticated users to /landing
- **Date**: 2026-05-24
- **Changed**: 18 file(s), +14/-997 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #234 — `rollback/feat-restore-login-and-signup-portals-2026-05-24-03e6495`

- **Branch**: `rollback/feat-restore-login-and-signup-portals-2026-05-24-03e6495`
- **Commit**: `03e6495b5ce8cbd0c5190038bea95bca2c55be0f`
- **Subject**: feat: restore login and signup portals with admin auto-redirection
- **Date**: 2026-05-24
- **Changed**: 5 file(s), +738/-4 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #235 — `rollback/feat-implement-login-sign-up-and-app-l-2026-05-24-6d61176`

- **Branch**: `rollback/feat-implement-login-sign-up-and-app-l-2026-05-24-6d61176`
- **Commit**: `6d61176ed9edddad2b169c89931444c83719eba6`
- **Subject**: feat: implement login, sign-up, and app links on the landing page
- **Date**: 2026-05-24
- **Changed**: 1 file(s), +57/-14 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #236 — `rollback/feat-resolve-edge-middleware-randomuui-2026-05-24-bdbbc47`

- **Branch**: `rollback/feat-resolve-edge-middleware-randomuui-2026-05-24-bdbbc47`
- **Commit**: `bdbbc4791c0e3ead0336250e54e1728e0c1834a9`
- **Subject**: feat: resolve edge middleware randomUUID crash, add admin landing redirection link, implement site config loading and simulation run saving
- **Date**: 2026-05-24
- **Changed**: 5 file(s), +292/-9 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #237 — `rollback/chore-remove-temporary-database-cleari-2026-05-24-e716900`

- **Branch**: `rollback/chore-remove-temporary-database-cleari-2026-05-24-e716900`
- **Commit**: `e7169000a8b4aeb826009537d3b567b6bd6f563c`
- **Subject**: chore: remove temporary database clearing endpoint for security
- **Date**: 2026-05-24
- **Changed**: 1 file(s), +0/-50 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #238 — `rollback/feat-simplify-login-page-to-remove-app-2026-05-24-586078b`

- **Branch**: `rollback/feat-simplify-login-page-to-remove-app-2026-05-24-586078b`
- **Commit**: `586078b337e26c37548ba08f0cf33fa111f4cbcd`
- **Subject**: feat: simplify login page to remove Apple/Google OAuth, integrate forgot password recovery flow, and add self-healing admin password sync
- **Date**: 2026-05-24
- **Changed**: 2 file(s), +145/-98 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #239 — `rollback/feat-allow-administrative-access-to-mo-2026-05-24-6e5431f`

- **Branch**: `rollback/feat-allow-administrative-access-to-mo-2026-05-24-6e5431f`
- **Commit**: `6e5431f20c29e86e5cf774cd1ce39bfe7c5e351a`
- **Subject**: feat: allow administrative access to monitoring dashboard and add Main Site & Monitoring Dashboard buttons to admin console
- **Date**: 2026-05-24
- **Changed**: 2 file(s), +13/-5 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #240 — `rollback/chore-remove-github-links-from-landing-2026-05-24-b24b26a`

- **Branch**: `rollback/chore-remove-github-links-from-landing-2026-05-24-b24b26a`
- **Commit**: `b24b26a8a7c8bb37bec21ee6a6ccf90d7d8b7673`
- **Subject**: chore: remove github links from landing page header and footer
- **Date**: 2026-05-24
- **Changed**: 1 file(s), +0/-12 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #241 — `rollback/fix-resolve-login-redirect-freeze-usin-2026-05-24-d915e3b`

- **Branch**: `rollback/fix-resolve-login-redirect-freeze-usin-2026-05-24-d915e3b`
- **Commit**: `d915e3b1b030dd51da6fce376caa73993891c0d7`
- **Subject**: fix: resolve login redirect freeze using window.location.assign
- **Date**: 2026-05-24
- **Changed**: 1 file(s), +2/-2 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #242 — `rollback/feat-secure-multi-admin-sidebar-consol-2026-05-24-a3218a3`

- **Branch**: `rollback/feat-secure-multi-admin-sidebar-consol-2026-05-24-a3218a3`
- **Commit**: `a3218a3dd9fba6d01aa3d51d1da7612039e1f85e`
- **Subject**: feat: secure multi-admin sidebar console toggle and seeder
- **Date**: 2026-05-24
- **Changed**: 5 file(s), +103/-36 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #243 — `rollback/feat-completely-remove-unauthenticated-2026-05-24-5b27e5b`

- **Branch**: `rollback/feat-completely-remove-unauthenticated-2026-05-24-5b27e5b`
- **Commit**: `5b27e5b2b5a8fc72c8a109961d60831b87c895fa`
- **Subject**: feat: completely remove unauthenticated demo access and enforce login
- **Date**: 2026-05-24
- **Changed**: 3 file(s), +16/-36 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #244 — `rollback/feat-implement-secure-client-side-sign-2026-05-24-3434083`

- **Branch**: `rollback/feat-implement-secure-client-side-sign-2026-05-24-3434083`
- **Commit**: `34340832b03ce23565be7cd7d272d35394e65bee`
- **Subject**: feat: implement secure client-side sign-out in both standard and admin sidebars
- **Date**: 2026-05-24
- **Changed**: 2 file(s), +56/-2 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #245 — `rollback/merge-pull-request-260-from-rauell1-co-2026-05-24-1b896f5`

- **Branch**: `rollback/merge-pull-request-260-from-rauell1-co-2026-05-24-1b896f5`
- **Commit**: `1b896f55a334da8f3c7737bb16d531b5cee61f9e`
- **Subject**: Merge pull request #260 from rauell1/copilot/update-logo-usage-to-brandlogo
- **Date**: 2026-05-24
- **Changed**: 5 file(s), +3/-4 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #246 — `rollback/feat-add-configuration-and-version-fil-2026-05-24-6af4785`

- **Branch**: `rollback/feat-add-configuration-and-version-fil-2026-05-24-6af4785`
- **Commit**: `6af47853a54d187a0b7d9b02ced614b8335838a2`
- **Subject**: feat: add configuration and version files for Supabase integration
- **Date**: 2026-05-24
- **Changed**: 10 file(s), +15/-0 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #247 — `rollback/feat-replace-logo-with-simplified-flat-2026-05-24-7fa8a0c`

- **Branch**: `rollback/feat-replace-logo-with-simplified-flat-2026-05-24-7fa8a0c`
- **Commit**: `7fa8a0c0b08f9e1de78837e30c87ee634ad1a982`
- **Subject**: feat: replace logo with simplified flat transparent SVG giraffe mark
- **Date**: 2026-05-24
- **Changed**: 1 file(s), +34/-51 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #248 — `rollback/feat-replace-brand-logo-and-favicon-wi-2026-05-24-ebac310`

- **Branch**: `rollback/feat-replace-brand-logo-and-favicon-wi-2026-05-24-ebac310`
- **Commit**: `ebac31035561acd0213b862d31ab5de6bf49f7e9`
- **Subject**: feat: replace brand logo and favicon with new infinity loop assets
- **Date**: 2026-05-24
- **Changed**: 8 file(s), +6/-6 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #249 — `rollback/feat-split-brand-logo-letters-into-hig-2026-05-24-3ab285e`

- **Branch**: `rollback/feat-split-brand-logo-letters-into-hig-2026-05-24-3ab285e`
- **Commit**: `3ab285e8ac4ccbee825288e69ef378945c8c7318`
- **Subject**: feat: split brand logo letters into highly responsive vector HTML and introduce inline dashboard site-setup location onboarding
- **Date**: 2026-05-24
- **Changed**: 3 file(s), +381/-37 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #250 — `rollback/fix-resolve-horizontal-layout-squeezin-2026-05-24-9fb713a`

- **Branch**: `rollback/fix-resolve-horizontal-layout-squeezin-2026-05-24-9fb713a`
- **Commit**: `9fb713a0f699d8863ec71d11f2a6f90493833e5e`
- **Subject**: fix: resolve horizontal layout squeezing on onboarding wizard using fullscreen fixed centering layout
- **Date**: 2026-05-24
- **Changed**: 1 file(s), +94/-68 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #251 — `rollback/merge-pull-request-261-from-rauell1-co-2026-05-24-bf02016`

- **Branch**: `rollback/merge-pull-request-261-from-rauell1-co-2026-05-24-bf02016`
- **Commit**: `bf02016b46ea8fdfc86fc82e4255d9cc7f9c0441`
- **Subject**: Merge pull request #261 from rauell1/copilot/fix-wrapper-issue
- **Date**: 2026-05-24
- **Changed**: 4 file(s), +57/-3 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #252 — `rollback/fix-restore-horizontal-layout-by-follo-2026-05-24-171861d`

- **Branch**: `rollback/fix-restore-horizontal-layout-by-follo-2026-05-24-171861d`
- **Commit**: `171861de73938d65d99b5a119c7150620a882db3`
- **Subject**: fix: restore horizontal layout by following standard shadcn sidebar pattern
- **Date**: 2026-05-24
- **Changed**: 1 file(s), +40/-50 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #253 — `rollback/fix-restore-semantic-max-w-widths-brok-2026-05-24-2b14c2f`

- **Branch**: `rollback/fix-restore-semantic-max-w-widths-brok-2026-05-24-2b14c2f`
- **Commit**: `2b14c2faa5bbd1967b7cecbc9fc078df4192670c`
- **Subject**: fix: restore semantic max-w-* widths broken by Tailwind v4 + custom spacing
- **Date**: 2026-05-24
- **Changed**: 4 file(s), +58/-14 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #254 — `rollback/fix-eliminate-blocking-null-state-that-2026-05-24-b49e610`

- **Branch**: `rollback/fix-eliminate-blocking-null-state-that-2026-05-24-b49e610`
- **Commit**: `b49e61018574189b07746b9189e1df33819db480`
- **Subject**: fix: eliminate blocking null state that made dashboard buttons unclickable
- **Date**: 2026-05-24
- **Changed**: 1 file(s), +6/-13 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #255 — `rollback/fix-restore-login-signup-bypass-in-mid-2026-05-25-4c2cb8f`

- **Branch**: `rollback/fix-restore-login-signup-bypass-in-mid-2026-05-25-4c2cb8f`
- **Commit**: `4c2cb8f4a14e2ad1b652d6cb7f87a446f35332f1`
- **Subject**: fix: restore login/signup bypass in middleware and optimize onboarding wizard loading
- **Date**: 2026-05-25
- **Changed**: 2 file(s), +30/-7 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #256 — `rollback/fix-integrate-location-based-project-s-2026-05-25-ea4e4d7`

- **Branch**: `rollback/fix-integrate-location-based-project-s-2026-05-25-ea4e4d7`
- **Commit**: `ea4e4d7dd816f3d776d69eec5d84a597c4e38629`
- **Subject**: fix: integrate location-based project saving, dynamic solar calculations, and loading on scenarios dashboard
- **Date**: 2026-05-25
- **Changed**: 4 file(s), +153/-12 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #257 — `rollback/fix-remove-all-pricing-sections-pages-2026-05-25-cbddaa3`

- **Branch**: `rollback/fix-remove-all-pricing-sections-pages-2026-05-25-cbddaa3`
- **Commit**: `cbddaa3f32cf4081b7425503bb89fdf00775c42d`
- **Subject**: fix: remove all pricing sections, pages, and subscription plan tiers, making the entire site 100% free
- **Date**: 2026-05-25
- **Changed**: 4 file(s), +16/-503 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #258 — `rollback/fix-persist-microgrid-site-profile-onb-2026-05-25-c0658a2`

- **Branch**: `rollback/fix-persist-microgrid-site-profile-onb-2026-05-25-c0658a2`
- **Commit**: `c0658a2563ff7ed132bb7c68900fc1bc2086c7b1`
- **Subject**: fix: persist microgrid site profile onboarding state in global store to prevent page resets on sidebar navigation
- **Date**: 2026-05-25
- **Changed**: 2 file(s), +18/-7 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #259 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-25-21f2e50`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-25-21f2e50`
- **Commit**: `21f2e5080d64d68f6378bc6ff109ba455ec3610d`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-05-25
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #260 — `rollback/feat-enhance-powerbi-data-collection-i-2026-05-25-abde1f9`

- **Branch**: `rollback/feat-enhance-powerbi-data-collection-i-2026-05-25-abde1f9`
- **Commit**: `abde1f907ac01d74be37ac089d959e50cc03268e`
- **Subject**: feat: enhance PowerBI data collection & implement PVsyst-style geographical run history restoration
- **Date**: 2026-05-25
- **Changed**: 7 file(s), +623/-39 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #261 — `rollback/refactor-simplify-dashboard-app-shell-2026-05-25-65fd596`

- **Branch**: `rollback/refactor-simplify-dashboard-app-shell-2026-05-25-65fd596`
- **Commit**: `65fd596501a2803723c09a060dde2a336b181ed8`
- **Subject**: refactor: simplify dashboard app shell and navigation sidebar to 5 tabs, combine sizing and financial panels, delete redundant sub-routes, and integrate onboarding tour
- **Date**: 2026-05-25
- **Changed**: 13 file(s), +533/-1512 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #262 — `rollback/feat-implement-scientific-sizing-coinc-2026-05-25-bd01064`

- **Branch**: `rollback/feat-implement-scientific-sizing-coinc-2026-05-25-bd01064`
- **Commit**: `bd0106436243da748f2f7ebaa7037e4ae90d2ef9`
- **Subject**: feat: implement scientific sizing coincidence, poisson ev queueing, rainflow lcos fatigue, and astronomical horizon shading (phase 2)
- **Date**: 2026-05-25
- **Changed**: 12 file(s), +438/-89 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #263 — `rollback/fix-auth-whitelist-login-signup-forgot-2026-05-25-4f3e629`

- **Branch**: `rollback/fix-auth-whitelist-login-signup-forgot-2026-05-25-4f3e629`
- **Commit**: `4f3e62976ac60439d29a9fc00651adb0db5ba237`
- **Subject**: fix(auth): whitelist login, signup, forgot-password, reset-password, and api optimize/forecast in middleware
- **Date**: 2026-05-25
- **Changed**: 1 file(s), +3/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #264 — `rollback/revert-fix-auth-whitelist-login-signup-2026-05-25-7101d2f`

- **Branch**: `rollback/revert-fix-auth-whitelist-login-signup-2026-05-25-7101d2f`
- **Commit**: `7101d2f77fbfe9dd9fe5a0f695869ff5fbb9e256`
- **Subject**: Revert "fix(auth): whitelist login, signup, forgot-password, reset-password, and api optimize/forecast in middleware"
- **Date**: 2026-05-25
- **Changed**: 1 file(s), +1/-3 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #265 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-26-a2bcd0f`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-26-a2bcd0f`
- **Commit**: `a2bcd0f68496b2c2b28efb2d3c236e06250aa563`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-05-26
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #266 — `rollback/fix-restore-physical-simulation-sideba-2026-05-27-4976141`

- **Branch**: `rollback/fix-restore-physical-simulation-sideba-2026-05-27-4976141`
- **Commit**: `49761412ea9897885c65a394955436f1c4743ca9`
- **Subject**: fix: restore Physical Simulation sidebar navigation tab & upgrade BrandLogo with vector graphics and dynamic hover effects
- **Date**: 2026-05-27
- **Changed**: 2 file(s), +5/-4 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #267 — `rollback/fix-nav-resolve-unresponsive-admin-con-2026-05-27-0258627`

- **Branch**: `rollback/fix-nav-resolve-unresponsive-admin-con-2026-05-27-0258627`
- **Commit**: `025862738dc875b2d2d71c289a51060413bb0581`
- **Subject**: fix(nav): resolve unresponsive admin console button & restore activeSection highlighting on export page
- **Date**: 2026-05-27
- **Changed**: 2 file(s), +14/-2 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #268 — `rollback/fix-layout-correct-justifycontent-inli-2026-05-27-04b9930`

- **Branch**: `rollback/fix-layout-correct-justifycontent-inli-2026-05-27-04b9930`
- **Commit**: `04b9930064eb115f0463efc774dc5ae47b806a56`
- **Subject**: fix(layout): correct justifyContent inline-style value in onboarding header and add cache-busting version query to vector logo
- **Date**: 2026-05-27
- **Changed**: 2 file(s), +2/-2 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #269 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-27-4910114`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-27-4910114`
- **Commit**: `491011412603d09928ae89df041b123d5a634b8e`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-05-27
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #270 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-28-6377262`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-28-6377262`
- **Commit**: `63772624ef2eee1feaa6c19f5b0b3634d31d5a35`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-05-28
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #271 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-29-551edee`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-29-551edee`
- **Commit**: `551edee125a2494debfdbd9d9d62173836471f4a`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-05-29
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #272 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-30-9142b09`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-30-9142b09`
- **Commit**: `9142b09e6a7539a92fb5c13abb7023d4c9dfde0b`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-05-30
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #273 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-31-88bfae2`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-05-31-88bfae2`
- **Commit**: `88bfae264e22c1f1fe50c4b0b1028d5e951cfee3`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-05-31
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #274 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-01-ea15a9f`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-01-ea15a9f`
- **Commit**: `ea15a9fc119e5cb23b590516dff7f8e592012ef1`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-06-01
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #275 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-02-9800d87`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-02-9800d87`
- **Commit**: `9800d87d82ad986222f3646aac66943e9a98c683`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-06-02
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #276 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-03-2797d7d`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-03-2797d7d`
- **Commit**: `2797d7db5971553e9b07b5a79c9c8baa2f7b5d7a`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-06-03
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #277 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-04-14c40b2`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-04-14c40b2`
- **Commit**: `14c40b263bdd52c8f1b4be08b8d212c82f00bf48`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-06-04
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #278 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-05-f613ea7`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-05-f613ea7`
- **Commit**: `f613ea757a1329c47b40c045b5a033c5e97e7baa`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-06-05
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #279 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-06-d34fe3a`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-06-d34fe3a`
- **Commit**: `d34fe3a10d4d0073a4df4f2f929fbf63997e51eb`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-06-06
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #280 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-07-04c235d`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-07-04c235d`
- **Commit**: `04c235d9e99aeb9674acf6d71ef878322703cf4b`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-06-07
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #281 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-08-ee6a43f`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-08-ee6a43f`
- **Commit**: `ee6a43f401fb58326cf0215227146dbe03b69526`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-06-08
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #282 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-09-2345c7a`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-09-2345c7a`
- **Commit**: `2345c7aa5a6c77337a76333a8b82c2ec996eb058`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-06-09
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #283 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-10-e08bf3b`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-10-e08bf3b`
- **Commit**: `e08bf3b1fca0e1bb64a6344c32c09e79e63c37ba`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-06-10
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #284 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-11-1d37154`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-11-1d37154`
- **Commit**: `1d37154252979283a129a6ad59325ea3a25c7215`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-06-11
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #285 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-12-23bcc0a`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-12-23bcc0a`
- **Commit**: `23bcc0a1055cf65dda76a8e2c7eff332cd59e601`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-06-12
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #286 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-13-988f09b`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-13-988f09b`
- **Commit**: `988f09b8e3d997fc68d6d5a721dddb9661590212`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-06-13
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #287 — `rollback/chore-add-bing-and-google-site-verific-2026-06-13-5168d4d`

- **Branch**: `rollback/chore-add-bing-and-google-site-verific-2026-06-13-5168d4d`
- **Commit**: `5168d4def88e31998a20a21f1133b069d5ffd91f`
- **Subject**: chore: add Bing and Google site verification files; fix dashboard blocking overlay
- **Date**: 2026-06-13
- **Changed**: 2 file(s), +5/-0 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #288 — `rollback/feat-seo-add-sitemap-robots-txt-og-ima-2026-06-13-3c66c4d`

- **Branch**: `rollback/feat-seo-add-sitemap-robots-txt-og-ima-2026-06-13-3c66c4d`
- **Commit**: `3c66c4dbd109a53e639aa29b77b715d98bd84431`
- **Subject**: feat(seo): add sitemap, robots.txt, OG image, per-page metadata, and JSON-LD
- **Date**: 2026-06-13
- **Changed**: 7 file(s), +580/-14 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #289 — `rollback/chore-seo-add-google-search-console-ve-2026-06-13-003af66`

- **Branch**: `rollback/chore-seo-add-google-search-console-ve-2026-06-13-003af66`
- **Commit**: `003af669fc7dc4dbbb2ec7924c7ebc2fa111cfd8`
- **Subject**: chore(seo): add Google Search Console verification meta tag
- **Date**: 2026-06-13
- **Changed**: 1 file(s), +3/-0 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #290 — `rollback/chore-seo-add-bing-webmaster-tools-ver-2026-06-13-9abee6e`

- **Branch**: `rollback/chore-seo-add-bing-webmaster-tools-ver-2026-06-13-9abee6e`
- **Commit**: `9abee6ec99eb4ee2a7ac9c853999164f4ccd4f54`
- **Subject**: chore(seo): add Bing Webmaster Tools verification meta tag
- **Date**: 2026-06-13
- **Changed**: 1 file(s), +3/-0 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #291 — `rollback/fix-seo-allow-crawlers-through-middlew-2026-06-13-5093a6f`

- **Branch**: `rollback/fix-seo-allow-crawlers-through-middlew-2026-06-13-5093a6f`
- **Commit**: `5093a6fdd3fd49b0bcc9e7ff6f301a42caef76b6`
- **Subject**: fix(seo): allow crawlers through middleware to sitemap, robots, and OG image
- **Date**: 2026-06-13
- **Changed**: 1 file(s), +12/-2 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #292 — `rollback/docs-auto-regenerate-readme-md-skip-ci-2026-06-13-becfdae`

- **Branch**: `rollback/docs-auto-regenerate-readme-md-skip-ci-2026-06-13-becfdae`
- **Commit**: `becfdaee70ca8d62faeffac096d87c8f7b2d96a3`
- **Subject**: docs(auto): regenerate README.md [skip ci]
- **Date**: 2026-06-13
- **Changed**: 1 file(s), +2/-0 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #293 — `rollback/docs-auto-regenerate-readme-md-skip-ci-2026-06-13-d0b6b3c`

- **Branch**: `rollback/docs-auto-regenerate-readme-md-skip-ci-2026-06-13-d0b6b3c`
- **Commit**: `d0b6b3c067c2823e7a1fcee9d68df62a45cebaf0`
- **Subject**: docs(auto): regenerate README.md [skip ci]
- **Date**: 2026-06-13
- **Changed**: 1 file(s), +2/-0 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #294 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-14-8ffcb90`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-14-8ffcb90`
- **Commit**: `8ffcb90765b16c8565e1f2f56972bcd1cc10d795`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-06-14
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #295 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-15-bdb2dea`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-15-bdb2dea`
- **Commit**: `bdb2deac973cb869cbd75a4790e15d7ede191301`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-06-15
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #296 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-16-ff5f236`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-16-ff5f236`
- **Commit**: `ff5f236e8c085bf796c3aa635bc8ecb650c49263`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-06-16
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #297 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-17-5fb16e1`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-17-5fb16e1`
- **Commit**: `5fb16e15e4b5461426459af29edb62cea1f40f9e`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-06-17
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #298 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-18-3f190a0`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-18-3f190a0`
- **Commit**: `3f190a0092335943a775df7169a1a86bf7ec2eb7`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-06-18
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #299 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-19-deaea27`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-19-deaea27`
- **Commit**: `deaea272e77d23b8b448b4229c4486aff4e1e0be`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-06-19
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #300 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-20-6de2ae7`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-20-6de2ae7`
- **Commit**: `6de2ae7f17258145a85b22626f4a4ac4f748a5ee`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-06-20
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #301 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-21-28f7060`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-21-28f7060`
- **Commit**: `28f7060d276cbfe0be121c23ceae28616842d1e0`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-06-21
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #302 — `rollback/feat-integrate-parametric-sizing-engin-2026-06-21-2541a3a`

- **Branch**: `rollback/feat-integrate-parametric-sizing-engin-2026-06-21-2541a3a`
- **Commit**: `2541a3ab00ab239333fe4dc7615ae803055aa18a`
- **Subject**: feat: integrate Parametric Sizing Engine at /sizing
- **Date**: 2026-06-21
- **Changed**: 8 file(s), +3066/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #303 — `rollback/feat-simulation-add-parametric-dispatc-2026-06-21-0f95241`

- **Branch**: `rollback/feat-simulation-add-parametric-dispatc-2026-06-21-0f95241`
- **Commit**: `0f952414f12c947ac8e3d9d50e5c083316bb92a3`
- **Subject**: feat(simulation): add Parametric Dispatch Panel to simulation accordion
- **Date**: 2026-06-21
- **Changed**: 2 file(s), +403/-0 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #304 — `rollback/feat-ux-add-simple-advanced-simulation-2026-06-21-c2ddaae`

- **Branch**: `rollback/feat-ux-add-simple-advanced-simulation-2026-06-21-c2ddaae`
- **Commit**: `c2ddaae40774f399b673c1ae4c0efd5286543332`
- **Subject**: feat(ux): add Simple/Advanced simulation mode toggle with new dashboard
- **Date**: 2026-06-21
- **Changed**: 3 file(s), +674/-31 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #305 — `rollback/style-brand-use-infinity-cycle-logo-co-2026-06-22-4faab22`

- **Branch**: `rollback/style-brand-use-infinity-cycle-logo-co-2026-06-22-4faab22`
- **Commit**: `4faab22be321bcadc96d9c99650e609d76a98c3c`
- **Subject**: style(brand): use infinity cycle logo consistently across website
- **Date**: 2026-06-22
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #306 — `rollback/docs-add-comprehensive-readme-with-arc-2026-06-22-2db868c`

- **Branch**: `rollback/docs-add-comprehensive-readme-with-arc-2026-06-22-2db868c`
- **Commit**: `2db868c289a58dd6e29792eaeab6f8db062585e9`
- **Subject**: docs: add comprehensive README with architecture diagrams and update CLAUDE.md
- **Date**: 2026-06-22
- **Changed**: 2 file(s), +426/-272 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #307 — `rollback/fix-sizing-audit-solarcalculator-again-2026-06-22-b879d48`

- **Branch**: `rollback/fix-sizing-audit-solarcalculator-again-2026-06-22-b879d48`
- **Commit**: `b879d4837ee942d601338e81ea7d23d6defcd659`
- **Subject**: fix(sizing): audit solarCalculator against Excel and surface engineering warnings
- **Date**: 2026-06-22
- **Changed**: 2 file(s), +74/-39 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #308 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-22-9eebb41`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-22-9eebb41`
- **Commit**: `9eebb41817973bd12b3795b158ffad58895bfb45`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-06-22
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #309 — `rollback/style-brand-redesign-all-pages-for-lig-2026-06-22-50f6a08`

- **Branch**: `rollback/style-brand-redesign-all-pages-for-lig-2026-06-22-50f6a08`
- **Commit**: `50f6a08cd6e16351f44b8777c29ab8e1b6bf0014`
- **Subject**: style(brand): redesign all pages for light-mode consistency, improve transitions, unify footer logo, and enforce dashboard auth gating
- **Date**: 2026-06-22
- **Changed**: 8 file(s), +169/-152 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #310 — `rollback/merge-branch-main-of-github-com-rauell-2026-06-22-88b01f8`

- **Branch**: `rollback/merge-branch-main-of-github-com-rauell-2026-06-22-88b01f8`
- **Commit**: `88b01f824799c5926ecb30023d483c1991f20d73`
- **Subject**: Merge branch 'main' of github.com:rauell1/safaricharge
- **Date**: 2026-06-22
- **Changed**: 3 file(s), +18/-3 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #311 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-23-1dea94a`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-23-1dea94a`
- **Commit**: `1dea94abb9f3516ad6bc5c87b96b52f482299895`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-06-23
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #312 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-24-60786a9`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-24-60786a9`
- **Commit**: `60786a94cf3f99c41fbb3c768ba795b864ab27a7`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-06-24
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #313 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-25-039dfc0`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-25-039dfc0`
- **Commit**: `039dfc0fde7b3f9f7313263aba52daa421e8acd5`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-06-25
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #314 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-26-5733394`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-26-5733394`
- **Commit**: `5733394b360953db5bd4c0dda77d127894982c9c`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-06-26
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #315 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-27-141a04f`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-27-141a04f`
- **Commit**: `141a04fd3be9a6a3ae382b1562540137f33f1d69`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-06-27
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #316 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-28-3619900`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-28-3619900`
- **Commit**: `3619900962d690303b8130bd783cdf8d0d8b151d`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-06-28
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #317 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-29-3e298f6`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-29-3e298f6`
- **Commit**: `3e298f6e656ad63de82a4f0d1ac95d96484c2ceb`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-06-29
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #318 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-30-d21c521`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-06-30-d21c521`
- **Commit**: `d21c521a4c70dcc1e7f7380e018df57aedcc5b5e`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-06-30
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #319 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-01-5dc6e99`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-01-5dc6e99`
- **Commit**: `5dc6e995ff4e315e59d90ffb1e9fea8233a08269`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-07-01
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #320 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-02-eff04b6`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-02-eff04b6`
- **Commit**: `eff04b6f362995c3d77886140ed424b103fe85a9`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-07-02
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #321 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-03-591f26a`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-03-591f26a`
- **Commit**: `591f26ab079d1fc3780312a69fe8159d9fea9581`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-07-03
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #322 — `rollback/feat-sizing-migrate-catalogs-to-supaba-2026-07-03-517cab4`

- **Branch**: `rollback/feat-sizing-migrate-catalogs-to-supaba-2026-07-03-517cab4`
- **Commit**: `517cab4c26e01aad1320d7bb572837b3e3b81795`
- **Subject**: feat(sizing): migrate catalogs to Supabase and rebuild engine to match updated Excel model
- **Date**: 2026-07-03
- **Changed**: 15 file(s), +2171/-927 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #323 — `rollback/security-restrict-auth-and-signup-to-r-2026-07-03-dde6d61`

- **Branch**: `rollback/security-restrict-auth-and-signup-to-r-2026-07-03-dde6d61`
- **Commit**: `dde6d6141de9ca1a918e3e1c75f5c47656d313cd`
- **Subject**: security: restrict auth and signup to royokola3@gmail.com
- **Date**: 2026-07-03
- **Changed**: 6 file(s), +48/-6 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #324 — `rollback/fix-sizing-repair-bom-financial-formul-2026-07-03-0641eba`

- **Branch**: `rollback/fix-sizing-repair-bom-financial-formul-2026-07-03-0641eba`
- **Commit**: `0641eba7be9eb9e3d04374213ac39e2f78219660`
- **Subject**: fix(sizing): repair BOM/financial formula parity and polish page UI
- **Date**: 2026-07-03
- **Changed**: 10 file(s), +443/-111 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #325 — `rollback/fix-mobile-prevent-ios-auto-zoom-on-fo-2026-07-03-c1a3b71`

- **Branch**: `rollback/fix-mobile-prevent-ios-auto-zoom-on-fo-2026-07-03-c1a3b71`
- **Commit**: `c1a3b718ab99a565472dc5977c438ff32bcfcf52`
- **Subject**: fix(mobile): prevent iOS auto-zoom-on-focus from scrambling layout
- **Date**: 2026-07-03
- **Changed**: 1 file(s), +17/-0 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #326 — `rollback/fix-sizing-fix-real-grid-overlap-bug-i-2026-07-03-532bd66`

- **Branch**: `rollback/fix-sizing-fix-real-grid-overlap-bug-i-2026-07-03-532bd66`
- **Commit**: `532bd66120e53606b272ae705e1e3bdac009c67b`
- **Subject**: fix(sizing): fix real grid overlap bug in Load-Based Sizing fields
- **Date**: 2026-07-03
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #327 — `rollback/docs-auto-regenerate-readme-md-skip-ci-2026-07-03-969e30c`

- **Branch**: `rollback/docs-auto-regenerate-readme-md-skip-ci-2026-07-03-969e30c`
- **Commit**: `969e30cdca4ecb5d67483c68573ffb361bde458a`
- **Subject**: docs(auto): regenerate README.md [skip ci]
- **Date**: 2026-07-03
- **Changed**: 1 file(s), +2/-0 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #328 — `rollback/feat-sizing-replace-direct-kw-entry-sl-2026-07-04-30d08ab`

- **Branch**: `rollback/feat-sizing-replace-direct-kw-entry-sl-2026-07-04-30d08ab`
- **Commit**: `30d08ab1ce69f06c6cad6bbc89e85d5e83e865a5`
- **Subject**: feat(sizing): replace Direct kW Entry slider with a number input
- **Date**: 2026-07-04
- **Changed**: 1 file(s), +8/-8 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #329 — `rollback/chore-scope-dev-auth-bypass-to-localho-2026-07-04-84d7b40`

- **Branch**: `rollback/chore-scope-dev-auth-bypass-to-localho-2026-07-04-84d7b40`
- **Commit**: `84d7b405d8169a51481488f6bd8376e98be0cd52`
- **Subject**: chore: scope dev auth bypass to localhost, lint script fixes
- **Date**: 2026-07-04
- **Changed**: 3 file(s), +8/-8 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #330 — `rollback/feat-physics-wire-real-world-sizing-en-2026-07-04-3f737d7`

- **Branch**: `rollback/feat-physics-wire-real-world-sizing-en-2026-07-04-3f737d7`
- **Commit**: `3f737d76885fe972a764f4c6ecac9784868e4b73`
- **Subject**: feat(physics): wire real-world sizing-engine data into the live simulation
- **Date**: 2026-07-04
- **Changed**: 7 file(s), +146/-11 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #331 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-04-c35f380`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-04-c35f380`
- **Commit**: `c35f38050f465f9eff52f9be54e6692f7ed33a89`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-07-04
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #332 — `rollback/fix-seo-allow-public-crawler-unauthent-2026-07-04-a41ae5e`

- **Branch**: `rollback/fix-seo-allow-public-crawler-unauthent-2026-07-04-a41ae5e`
- **Commit**: `a41ae5e2a889eab8deea8b2807b7b7a305c3d8c2`
- **Subject**: fix(seo): allow public crawler/unauthenticated access to /demo and /demo/* to resolve sitemap noindex leaks
- **Date**: 2026-07-04
- **Changed**: 1 file(s), +2/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #333 — `rollback/fix-demo-sync-inverter-hardware-select-2026-07-04-bd8c64e`

- **Branch**: `rollback/fix-demo-sync-inverter-hardware-select-2026-07-04-bd8c64e`
- **Commit**: `bd8c64eceef062c8b47e4b835dba556226a71c71`
- **Subject**: fix(demo): sync inverter hardware selection live to the system diagram
- **Date**: 2026-07-04
- **Changed**: 3 file(s), +52/-31 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #334 — `rollback/feat-seo-implement-and-update-json-ld-2026-07-04-c424713`

- **Branch**: `rollback/feat-seo-implement-and-update-json-ld-2026-07-04-c424713`
- **Commit**: `c424713dc65ef758bf8195e15296eb0801ac6884`
- **Subject**: feat(seo): implement and update JSON-LD structured data
- **Date**: 2026-07-04
- **Changed**: 7 file(s), +349/-112 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #335 — `rollback/refactor-routes-remove-orphaned-energy-2026-07-04-8618f8b`

- **Branch**: `rollback/refactor-routes-remove-orphaned-energy-2026-07-04-8618f8b`
- **Commit**: `8618f8b88e7c7650e90cee784cef649fcd84f818`
- **Subject**: refactor(routes): remove orphaned /energy-intelligence standalone route
- **Date**: 2026-07-04
- **Changed**: 4 file(s), +2/-22 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #336 — `rollback/fix-seo-dedupe-titles-fix-demo-sub-pag-2026-07-04-c843f7f`

- **Branch**: `rollback/fix-seo-dedupe-titles-fix-demo-sub-pag-2026-07-04-c843f7f`
- **Commit**: `c843f7f7065c70bcade2b47d50d142a608cd5423`
- **Subject**: fix(seo): dedupe titles, fix demo sub-page canonicals, add llms.txt
- **Date**: 2026-07-04
- **Changed**: 8 file(s), +222/-4 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #337 — `rollback/feat-analytics-add-google-analytics-4-2026-07-04-3a86510`

- **Branch**: `rollback/feat-analytics-add-google-analytics-4-2026-07-04-3a86510`
- **Commit**: `3a86510856d1c9fb89e2a71371ba48fde55f86dd`
- **Subject**: feat(analytics): add Google Analytics 4 (gtag.js)
- **Date**: 2026-07-04
- **Changed**: 3 file(s), +30/-3 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #338 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-05-454731c`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-05-454731c`
- **Commit**: `454731cae8ad7d08c0d7c354cf9e063c09fa1825`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-07-05
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #339 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-06-0685d38`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-06-0685d38`
- **Commit**: `0685d3845c9a8a39e2c812d74aaf54be502740da`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-07-06
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #340 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-07-26054dd`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-07-26054dd`
- **Commit**: `26054dd065ea3b903b5bc49be93aa16c51ac0bb6`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-07-07
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #341 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-08-48a6a3c`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-08-48a6a3c`
- **Commit**: `48a6a3c2f6b1162eaf7c59fee4ed39fc213cd865`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-07-08
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #342 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-09-9984e8c`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-09-9984e8c`
- **Commit**: `9984e8cdde45d447b4b5e20300e533fd96980382`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-07-09
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #343 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-10-b821431`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-10-b821431`
- **Commit**: `b821431dd4c93fc9661aca258871fb607c09f0dd`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-07-10
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #344 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-11-c6e4a39`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-11-c6e4a39`
- **Commit**: `c6e4a399d2e7221a48dbd74c2ee39e61f9d2ff99`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-07-11
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #345 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-12-fcd154f`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-12-fcd154f`
- **Commit**: `fcd154f5b7fd90f90f03be5e05ae9ee5a116c181`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-07-12
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #346 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-13-bf328a7`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-13-bf328a7`
- **Commit**: `bf328a7dc4b97af6e6cc3231ee3bf535803b95bd`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-07-13
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #347 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-14-192d292`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-14-192d292`
- **Commit**: `192d2925ccbf7ff01d4ff454105fdbb6cdfc42c2`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-07-14
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #348 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-15-c756c49`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-15-c756c49`
- **Commit**: `c756c49f55f8e454bc5d70d969217cad057b2f15`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-07-15
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #349 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-16-3e432a5`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-16-3e432a5`
- **Commit**: `3e432a51d3eb55d79325e2fac9c184bb15390816`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-07-16
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #350 — `rollback/feat-ui-revamp-phase-4-sizing-onboardi-2026-07-16-d55e623`

- **Branch**: `rollback/feat-ui-revamp-phase-4-sizing-onboardi-2026-07-16-d55e623`
- **Commit**: `d55e62398481b84032c8dfd425610e9b43ee94cf`
- **Subject**: feat(ui): revamp phase 4 - sizing + onboarding/site-setup alignment
- **Date**: 2026-07-16
- **Changed**: 6 file(s), +78/-88 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #351 — `rollback/fix-auth-access-and-align-africa-landi-2026-07-16-811abf4`

- **Branch**: `rollback/fix-auth-access-and-align-africa-landi-2026-07-16-811abf4`
- **Commit**: `811abf4efa9e5470144cc9acb4ee9842fe704427`
- **Subject**: fix auth access and align Africa landing page
- **Date**: 2026-07-16
- **Changed**: 13 file(s), +132/-205 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #352 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-17-54810b8`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-17-54810b8`
- **Commit**: `54810b86831b55fc4fdc633020a3dc2c640ed258`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-07-17
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #353 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-18-3fc6eea`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-18-3fc6eea`
- **Commit**: `3fc6eea963e65abc51369ceb2ee17f6fd3f9ba59`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-07-18
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #354 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-19-bf3054b`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-19-bf3054b`
- **Commit**: `bf3054b017a0ee5b2878f6b67530109fe600387d`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-07-19
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #355 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-20-a8bf0a1`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-20-a8bf0a1`
- **Commit**: `a8bf0a1304e5266a0eb0b014ddf28131dad17dba`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-07-20
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #356 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-21-d40fcb2`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-21-d40fcb2`
- **Commit**: `d40fcb2184fb160fb1957e977b842ea3ef136182`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-07-21
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #357 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-22-15357c7`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-22-15357c7`
- **Commit**: `15357c75a64fd088c3103f3239432cf6b411c1f8`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-07-22
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #358 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-23-3b8ba2b`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-23-3b8ba2b`
- **Commit**: `3b8ba2b9eefb409c75450ac35a7105daf329ef0b`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-07-23
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #359 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-24-60702d9`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-24-60702d9`
- **Commit**: `60702d95b31b532c6d20c650c9d4b9c201c8e77c`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-07-24
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #360 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-25-d876a52`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-25-d876a52`
- **Commit**: `d876a52f744b3ad0492b0e82fb33d4700cb4248f`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-07-25
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #361 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-26-044ca49`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-26-044ca49`
- **Commit**: `044ca49fc20313df619d1765ef0800ce05762234`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-07-26
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #362 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-27-ba7abf5`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-27-ba7abf5`
- **Commit**: `ba7abf578c79deb2796b918ed702ece57923a338`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-07-27
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #363 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-28-e972918`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-28-e972918`
- **Commit**: `e97291890a8c9df16467194bfa381096801ed6a1`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-07-28
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #364 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-29-b25192a`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-29-b25192a`
- **Commit**: `b25192a5ac167d9332a1b69121d29a82dc523618`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-07-29
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #365 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-30-274ae40`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-30-274ae40`
- **Commit**: `274ae40210aa0accb70251da017bfd690cc6682f`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-07-30
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #366 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-31-1681907`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-07-31-1681907`
- **Commit**: `1681907254118d036e05ba0304cb2bdc70a25f27`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-07-31
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #367 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-01-535831c`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-01-535831c`
- **Commit**: `535831cdcf562e57870b151193518592af79fedd`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-08-01
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #368 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-02-a3d87d1`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-02-a3d87d1`
- **Commit**: `a3d87d172bd3503c2a7c91874bf1a13c8fcb73a5`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-08-02
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #369 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-03-bf1f5b1`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-03-bf1f5b1`
- **Commit**: `bf1f5b10a93ba4af365e8b08cb41d53e5891ef80`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-08-03
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #370 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-04-c6bfe22`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-04-c6bfe22`
- **Commit**: `c6bfe2278af5c7262f2d59abff32f89395fd234d`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-08-04
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #371 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-05-e38ff69`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-05-e38ff69`
- **Commit**: `e38ff69ab1aaab160566b093cea45219c2a32f1b`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-08-05
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #372 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-06-25cd053`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-06-25cd053`
- **Commit**: `25cd053979e13f74d73deafedb1e5ddaf40a6035`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-08-06
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #373 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-07-2a3c05a`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-07-2a3c05a`
- **Commit**: `2a3c05a6c7fe75f46d8a37cf8f594a4ef6ceb54b`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-08-07
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #374 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-08-1ef28d2`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-08-1ef28d2`
- **Commit**: `1ef28d2d9e626952740f2062872b83242866dd8f`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-08-08
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #375 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-09-96a6102`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-09-96a6102`
- **Commit**: `96a6102599d61036624ef3976f1546039e60fa37`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-08-09
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #376 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-10-ebf1375`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-10-ebf1375`
- **Commit**: `ebf1375520e64ec0d7595465686782665c37b996`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-08-10
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #377 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-11-e67cf21`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-11-e67cf21`
- **Commit**: `e67cf21d8b939c05055979a32187c3d4944498a5`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-08-11
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #378 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-12-2a05033`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-12-2a05033`
- **Commit**: `2a05033d4e7e1a3772a0b839686d46b3ce9abf9b`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-08-12
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #379 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-13-60a4f33`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-13-60a4f33`
- **Commit**: `60a4f33526ea6b3ad7abfb96ad920b113174354e`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-08-13
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #380 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-14-5b6933a`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-14-5b6933a`
- **Commit**: `5b6933a52c18cdf8ba7ce0e2783f491e239920c5`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-08-14
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #381 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-15-df8534f`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-15-df8534f`
- **Commit**: `df8534f52a36a0a47d36dbfee21de1c1a1573916`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-08-15
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #382 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-16-1f07379`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-16-1f07379`
- **Commit**: `1f0737951152aae9dd3b35fd0510afa53ee81ec2`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-08-16
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #383 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-17-52560b3`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-17-52560b3`
- **Commit**: `52560b36521a36532be0f2507aa748d17f1366ca`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-08-17
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #384 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-18-80b3dc7`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-18-80b3dc7`
- **Commit**: `80b3dc70b34024a51666f6f9a36f4a9028a6818a`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-08-18
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #385 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-19-1669534`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-19-1669534`
- **Commit**: `166953437daa42e4bb158f0e3308ccf6fc38cafc`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-08-19
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #386 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-20-28ceab3`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-20-28ceab3`
- **Commit**: `28ceab31e6a4ba6d8303011ea954e50bf260204b`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-08-20
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #387 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-21-5591533`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-21-5591533`
- **Commit**: `5591533779aeda8f9a26f139f833999728d24d6f`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-08-21
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #388 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-22-2ab713f`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-22-2ab713f`
- **Commit**: `2ab713fc4d1565c2ddaf8c4e8bbe7758acf620b9`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-08-22
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #389 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-23-7d88396`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-23-7d88396`
- **Commit**: `7d88396ae418cac1d8864cb112b89aeceac51fb5`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-08-23
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #390 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-24-7e22ee4`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-24-7e22ee4`
- **Commit**: `7e22ee4a7ee9ba6968e2c4514971e0846cf434eb`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-08-24
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #391 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-25-bc973b6`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-25-bc973b6`
- **Commit**: `bc973b65ffea78a7356b66bfa9c9e42e8fb7bdee`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-08-25
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #392 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-26-fc558af`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-26-fc558af`
- **Commit**: `fc558afa8a5916e15a49b3f7490173b0d5457726`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-08-26
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #393 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-27-cff5532`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-27-cff5532`
- **Commit**: `cff553237c1d6290e8d569cda7f79779f9b51e3b`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-08-27
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #394 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-28-2d512ef`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-28-2d512ef`
- **Commit**: `2d512efcfa983e33df719931c959e8a0ce6f0187`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-08-28
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #395 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-29-e011e2c`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-29-e011e2c`
- **Commit**: `e011e2c5e88067eac88b777e419e72ecbc68b005`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-08-29
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #396 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-30-1382fa3`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-30-1382fa3`
- **Commit**: `1382fa307021d39a44ca8a1a2dfd01b5143ab42b`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-08-30
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #397 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-31-2d593ca`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-08-31-2d593ca`
- **Commit**: `2d593cae0051d903b2c455712c3374cb87856bcc`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-08-31
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #398 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-01-5709263`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-01-5709263`
- **Commit**: `570926308d9b8622b230a381e79838694dc177a6`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-09-01
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #399 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-02-5516e93`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-02-5516e93`
- **Commit**: `5516e9306a924a0f49693e6c837e600d3456a3ed`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-09-02
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #400 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-03-395232d`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-03-395232d`
- **Commit**: `395232d0f1566c895888ca549cee7b69fa39e9f6`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-09-03
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #401 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-04-680d16b`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-04-680d16b`
- **Commit**: `680d16bf576d09ad1421a7a8abbb01ca84b89814`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-09-04
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #402 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-05-7f74f74`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-05-7f74f74`
- **Commit**: `7f74f74c7c0ca2d083d4c0c68eb41a462151d186`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-09-05
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #403 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-06-de95509`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-06-de95509`
- **Commit**: `de955097291a20e19920ae3f9b7f1246d6545058`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-09-06
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #404 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-07-9bbd3d7`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-07-9bbd3d7`
- **Commit**: `9bbd3d77161572d24d4b49457a8570db8dc46fbb`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-09-07
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #405 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-08-f253c37`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-08-f253c37`
- **Commit**: `f253c37554257dc0868d4fad76c7248a0f6c3218`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-09-08
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #406 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-09-d316ca2`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-09-d316ca2`
- **Commit**: `d316ca28d9d5cf236bedaf0f9e3af2a0778d2531`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-09-09
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #407 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-10-002d9c8`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-10-002d9c8`
- **Commit**: `002d9c8940dc5043cc1193b047f3d3f668e215d7`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-09-10
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #408 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-11-cb51145`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-11-cb51145`
- **Commit**: `cb511454f981317c6704edf02e3c44b295a68934`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-09-11
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #409 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-12-01e23f6`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-12-01e23f6`
- **Commit**: `01e23f64244afae6f3bcc26398cad9d61c6334b1`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-09-12
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #410 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-13-b9bcae1`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-13-b9bcae1`
- **Commit**: `b9bcae1ae24f649e017c089e41279313591a2333`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-09-13
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #411 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-14-27c6a2d`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-14-27c6a2d`
- **Commit**: `27c6a2df92b18679a43d6e70d54642050555ef39`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-09-14
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #412 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-15-0ca2507`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-15-0ca2507`
- **Commit**: `0ca25079950d2ce749c4ac37d52b9895302ccdf9`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-09-15
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #413 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-16-5fb1035`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-16-5fb1035`
- **Commit**: `5fb1035ae1d7cde349af1e32a85bbde189c4d082`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-09-16
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #414 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-17-39be550`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-17-39be550`
- **Commit**: `39be5509741f25f98837fe7038bb89a979f01c6a`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-09-17
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #415 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-18-84fe7d4`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-18-84fe7d4`
- **Commit**: `84fe7d49a3922114c7ec2adafee1d3949b3a96c1`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-09-18
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #416 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-19-9bc6129`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-19-9bc6129`
- **Commit**: `9bc6129ab804d5c2743b1ebdcf3e7564dca52c0a`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-09-19
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #417 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-20-eaed670`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-20-eaed670`
- **Commit**: `eaed670ca35a30814ac0271c0469e96d4c3ae38f`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-09-20
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #418 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-21-ad366c5`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-21-ad366c5`
- **Commit**: `ad366c503b8e482177145bdb00340b6e0a05245b`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-09-21
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #419 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-22-9dd8548`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-22-9dd8548`
- **Commit**: `9dd8548ca61655dc5a469f40e2660007b52dd78f`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-09-22
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #420 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-23-432469b`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-23-432469b`
- **Commit**: `432469b663e87b955b2485b5f4e27afb089824d2`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-09-23
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #421 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-24-272a74b`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-24-272a74b`
- **Commit**: `272a74bf1fc3ee3f352d7e4d5727849abb380074`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-09-24
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #422 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-25-8f9cb11`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-25-8f9cb11`
- **Commit**: `8f9cb11f95bf635663a2adff4d4d4b6b5e3335f2`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-09-25
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #423 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-26-10cca65`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-26-10cca65`
- **Commit**: `10cca65bb8fa222f4456870b20d03e83f7a515f5`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-09-26
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #424 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-27-06ecbef`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-27-06ecbef`
- **Commit**: `06ecbefba75ea86b26c22a38a417c9bbd3602710`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-09-27
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #425 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-28-330a2d8`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-28-330a2d8`
- **Commit**: `330a2d8cd9d64e1273cf83a3d3822e32853d6919`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-09-28
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #426 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-29-5d02b48`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-29-5d02b48`
- **Commit**: `5d02b48c7ed648cdc70afe4c08768dfc5b192e9b`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-09-29
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #427 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-30-f1f8f40`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-09-30-f1f8f40`
- **Commit**: `f1f8f40f73866e9dc48fdc02aee1e4b8308e7e4e`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-09-30
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #428 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-01-f40ca5f`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-01-f40ca5f`
- **Commit**: `f40ca5f2abd126029a994334149316c3e509a3db`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-10-01
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #429 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-02-b54d143`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-02-b54d143`
- **Commit**: `b54d1432e1a30f18cfdc71533b43368ef24ede7d`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-10-02
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #430 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-03-254203d`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-03-254203d`
- **Commit**: `254203dc4272260fb19a018e8a6df75de9b6f72b`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-10-03
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #431 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-04-d334e01`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-04-d334e01`
- **Commit**: `d334e01bdcd639a98be2b56743fb34dfb1558c0b`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-10-04
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #432 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-05-5ab370d`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-05-5ab370d`
- **Commit**: `5ab370d988e507d70632dbe3c3a84763946d33c7`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-10-05
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #433 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-06-4be166a`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-06-4be166a`
- **Commit**: `4be166a0e43cf64e143b4a83c9bb85c65ffa6137`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-10-06
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #434 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-07-85429ab`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-07-85429ab`
- **Commit**: `85429abefbaff425c3ed969c4bd314734bd25518`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-10-07
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #435 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-08-844f077`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-08-844f077`
- **Commit**: `844f077911a9c1f48b39b467c04fed4a7d0764e7`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-10-08
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #436 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-09-75477f0`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-09-75477f0`
- **Commit**: `75477f0dafac6e4626d80580dbd5039fc7f334de`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-10-09
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #437 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-10-3bcb0cb`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-10-3bcb0cb`
- **Commit**: `3bcb0cba808042014c490f527b049058e6585c0f`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-10-10
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #438 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-11-e9cf10a`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-11-e9cf10a`
- **Commit**: `e9cf10a5fccd1c5ad0d1c0d3d73feec3bc114840`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-10-11
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #439 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-12-883ad92`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-12-883ad92`
- **Commit**: `883ad92fe0efb06bf79669a0a36e4b34c75c520b`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-10-12
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #440 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-13-77b3683`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-13-77b3683`
- **Commit**: `77b3683c0eb1adcc6a74c6f3119e1bfbff20743d`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-10-13
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #441 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-14-0f34b09`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-14-0f34b09`
- **Commit**: `0f34b090fd6a7ec7193ebda3167d37d349a3e343`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-10-14
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #442 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-15-b16c2aa`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-15-b16c2aa`
- **Commit**: `b16c2aaf42c050a8989ed9d0a093aa7f40082328`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-10-15
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #443 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-16-59b714b`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-16-59b714b`
- **Commit**: `59b714b270b1d26514b251bd752b4902efa6ccf4`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-10-16
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #444 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-17-8eb1df0`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-17-8eb1df0`
- **Commit**: `8eb1df0e468dafaa4ec3106938d80cf83b151e13`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-10-17
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #445 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-18-464ce0b`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-18-464ce0b`
- **Commit**: `464ce0b90967b37efb7a5bf13f0c120baa6b1f61`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-10-18
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #446 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-19-f8ab038`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-19-f8ab038`
- **Commit**: `f8ab038e8f371004da36157e580436ef52fc34b4`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-10-19
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #447 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-20-1507b3f`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-20-1507b3f`
- **Commit**: `1507b3f047b29dbd0cc0e3e8685660830507121b`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-10-20
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #448 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-21-96f027b`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-21-96f027b`
- **Commit**: `96f027b011c4b240d2743d2194435bea08f761c4`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-10-21
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #449 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-22-a39254b`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-22-a39254b`
- **Commit**: `a39254bc32eeed92882beb9d536425d72ad9e95a`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-10-22
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #450 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-23-a2de61d`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-23-a2de61d`
- **Commit**: `a2de61dc6589d505e9fd117c11571df99ad172d9`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-10-23
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #451 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-24-3e40604`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-24-3e40604`
- **Commit**: `3e406040d57220fde58a941bc1ce6fb31c30bd90`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-10-24
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #452 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-25-7482948`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-25-7482948`
- **Commit**: `74829484f8f6036b718441ec7abeae957e20b0c2`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-10-25
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #453 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-26-96daffd`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-26-96daffd`
- **Commit**: `96daffdea48d8c23a3f482fe36f70a007d0f7212`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-10-26
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #454 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-27-77f674d`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-27-77f674d`
- **Commit**: `77f674dc38ea919844d12bc7492eff6829a4f2d2`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-10-27
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #455 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-28-d41f9b6`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-28-d41f9b6`
- **Commit**: `d41f9b6d0937ab62510ac13553c8e3296dc39036`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-10-28
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #456 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-29-cdb9f2a`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-29-cdb9f2a`
- **Commit**: `cdb9f2a4d1302c8f7590871465c03a2a033f0f03`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-10-29
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #457 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-30-5b308bd`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-30-5b308bd`
- **Commit**: `5b308bdc7a3c4810dd09971a1d9cccc3e6a3c82f`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-10-30
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #458 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-31-bf1c481`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-10-31-bf1c481`
- **Commit**: `bf1c48134f07fa6beaebad0466f2f0b85045c12d`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-10-31
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #459 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-01-948ea1f`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-01-948ea1f`
- **Commit**: `948ea1f6e27ccdefa064535e3c42bfb7bd1f4f6e`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-11-01
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #460 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-02-dde44de`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-02-dde44de`
- **Commit**: `dde44dee8d32b15136a6d0554769d1918da89f3e`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-11-02
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #461 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-03-235647d`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-03-235647d`
- **Commit**: `235647da605541c0833aa2720110ea58791a587a`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-11-03
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #462 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-04-22d565c`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-04-22d565c`
- **Commit**: `22d565ce5c72d8b52228d860e6f527d2fcdcf02a`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-11-04
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #463 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-05-94172c5`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-05-94172c5`
- **Commit**: `94172c5c03d7c5fe57892188b751c48bc59daa80`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-11-05
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #464 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-06-6501c5f`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-06-6501c5f`
- **Commit**: `6501c5fcc24ed2ad5d2462ddcea2673fc1218c6c`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-11-06
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #465 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-07-e0845c9`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-07-e0845c9`
- **Commit**: `e0845c985f4f8c6191f8537a5573724319b0c904`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-11-07
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #466 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-08-4835c9e`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-08-4835c9e`
- **Commit**: `4835c9e324a2b7625672d2475a8c359c764e74f6`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-11-08
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #467 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-09-8cf99c0`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-09-8cf99c0`
- **Commit**: `8cf99c0c5021d7bfe5740a91d8840140093ad057`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-11-09
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #468 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-10-279eba5`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-10-279eba5`
- **Commit**: `279eba55221e6c1d192952d6f3064700f102da32`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-11-10
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #469 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-11-9a2acd6`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-11-9a2acd6`
- **Commit**: `9a2acd6fffc7f6c66064256959c428bd17e5f58a`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-11-11
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #470 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-12-ca32f34`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-12-ca32f34`
- **Commit**: `ca32f34484ec99b2ae34863953fdf9eb5ec19748`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-11-12
- **Changed**: 1 file(s), +380/-385 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #471 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-13-07ed6a1`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-13-07ed6a1`
- **Commit**: `07ed6a12ba05369c6efeb083faff07b6191932b6`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-11-13
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #472 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-14-1042ab0`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-14-1042ab0`
- **Commit**: `1042ab0451b6edbc7179f3083971948c5e45050f`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-11-14
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #473 — `rollback/feat-port-stimapulse-v2-tariffs-season-2026-11-14-ad93717`

- **Branch**: `rollback/feat-port-stimapulse-v2-tariffs-season-2026-11-14-ad93717`
- **Commit**: `ad93717b333ca38baebde2489cdfc56013dadb18`
- **Subject**: feat: port StimaPulse V2 tariffs, seasonal dispatch, sizing, reports, heatmap, scenarios, MCP & telemetry (v2.3.0)
- **Date**: 2026-11-14
- **Changed**: 40 file(s), +4909/-222 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #474 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-15-56417c9`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-15-56417c9`
- **Commit**: `56417c95ecdf16cd058f662eb87a5a555d2c3d10`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-11-15
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #475 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-16-43bb16c`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-16-43bb16c`
- **Commit**: `43bb16ca26e354d320aafd452da59b27d3ca6909`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-11-16
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #476 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-17-3a8ac58`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-17-3a8ac58`
- **Commit**: `3a8ac586171d44b0149847456baa2528d4af40c5`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-11-17
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #477 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-18-5a1e353`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-18-5a1e353`
- **Commit**: `5a1e353bb7a84f3debd7fd8cd02e9744445584d4`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-11-18
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #478 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-19-fc6c34b`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-19-fc6c34b`
- **Commit**: `fc6c34bdecf391fbcda5769e87662cfd49326bfd`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-11-19
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #479 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-20-51fd618`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-20-51fd618`
- **Commit**: `51fd6182f5830e986f58105d1866cbfc0087a694`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-11-20
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #480 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-21-7927069`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-21-7927069`
- **Commit**: `7927069a35644cf40e19775e8e5299bc8e1e1f6a`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-11-21
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #481 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-22-54561e7`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-22-54561e7`
- **Commit**: `54561e75958d9c1b294d945253c01c2c721fd4a3`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-11-22
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #482 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-23-e200840`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-23-e200840`
- **Commit**: `e200840aff8b2eb98804badb44683ef752d65c50`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-11-23
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #483 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-24-c1a71c4`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-24-c1a71c4`
- **Commit**: `c1a71c419491de2e197a58207f4b5fbae0fbb72c`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-11-24
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #484 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-25-f000cad`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-25-f000cad`
- **Commit**: `f000cadfd84b23fdd5deb30854586adf64d1eaa8`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-11-25
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #485 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-26-8b558db`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-26-8b558db`
- **Commit**: `8b558db931c428e176af95191bf9b2944a574c10`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-11-26
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #486 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-27-929fdee`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-27-929fdee`
- **Commit**: `929fdee5d6db8360fcfd6ed9e7f025c2ba5ad6fc`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-11-27
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #487 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-28-458c8f3`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-28-458c8f3`
- **Commit**: `458c8f39812e9342e1473c67a737f311dda2928d`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-11-28
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #488 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-29-9dfd367`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-29-9dfd367`
- **Commit**: `9dfd3675e1d5fc348e4693efe4e696621b06bc7d`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-11-29
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #489 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-30-547fe52`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-11-30-547fe52`
- **Commit**: `547fe524f3e40143a08953c99c2de4ffeed18b43`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-11-30
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #490 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-01-e2adaf6`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-01-e2adaf6`
- **Commit**: `e2adaf644ef9078918ab3290866ccfb71cac1025`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-12-01
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #491 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-03-4bfb7bd`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-03-4bfb7bd`
- **Commit**: `4bfb7bdbb192f65bf473f2b9360a741d8b883e01`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-12-03
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #492 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-04-f8b65c0`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-04-f8b65c0`
- **Commit**: `f8b65c0bff5e9d6c0b6b0e95f9c810fdada15ed7`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-12-04
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #493 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-05-717f511`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-05-717f511`
- **Commit**: `717f511042c94741a3696c6ade4acd3bd4ca736a`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-12-05
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #494 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-06-4a26f29`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-06-4a26f29`
- **Commit**: `4a26f2997685377a872f929605dce3d785018000`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-12-06
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #495 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-07-163cc02`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-07-163cc02`
- **Commit**: `163cc02170928fea40036db716f61e49abe0cb27`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-12-07
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #496 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-08-70cec47`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-08-70cec47`
- **Commit**: `70cec47dc6a3985b967d99290f543b5b8ea65e14`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-12-08
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #497 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-09-ebcfbab`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-09-ebcfbab`
- **Commit**: `ebcfbab1adf80d6aaf096747f2236fc30493ddb8`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-12-09
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #498 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-10-97c7c79`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-10-97c7c79`
- **Commit**: `97c7c79233c819bec5865683dc05a691b46f1842`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-12-10
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #499 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-11-4cfdd2c`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-11-4cfdd2c`
- **Commit**: `4cfdd2c1ba5337ebd5d68802a8096081124ac2ac`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-12-11
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #500 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-12-aaeaa13`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-12-aaeaa13`
- **Commit**: `aaeaa133040aef8d184e1b9169270747f7b7bd86`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-12-12
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #501 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-13-02ba4de`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-13-02ba4de`
- **Commit**: `02ba4de1b98474175b508a3b6ff42c72cfe4fad8`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-12-13
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #502 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-14-5a21c81`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-14-5a21c81`
- **Commit**: `5a21c81fdcd917e9524e8b8e401a9224fa123be1`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-12-14
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #503 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-15-3368829`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-15-3368829`
- **Commit**: `3368829ebe3c6bb8406e5440a5d278745c0a1d7b`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-12-15
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #504 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-16-1d317f9`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-16-1d317f9`
- **Commit**: `1d317f9907c2ecc356d773cb00e8b2ecda15c441`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-12-16
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #505 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-17-1619658`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-17-1619658`
- **Commit**: `1619658a7c7dd68e76f843b515b71eb4f76bdd38`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-12-17
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #506 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-18-63f1c92`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-18-63f1c92`
- **Commit**: `63f1c92bcdc485cc7f6e580fb8a5b6652b81069f`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-12-18
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #507 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-19-d06bdd4`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-19-d06bdd4`
- **Commit**: `d06bdd4c285b6af6d3423a5e641965ced27e9ad4`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-12-19
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #508 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-20-9769bab`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-20-9769bab`
- **Commit**: `9769babc97fa2c10ef1d1d4a145e16f39a9ab772`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-12-20
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #509 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-21-c15556c`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-21-c15556c`
- **Commit**: `c15556c14f59801d44ba8c8bca4bd6bf6a8b386d`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-12-21
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #510 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-22-66034bc`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-22-66034bc`
- **Commit**: `66034bc9747a9e541e34e9f80360744f98560be6`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-12-22
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #511 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-23-fb52433`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-23-fb52433`
- **Commit**: `fb524338bdcb34536f4093ee9fbf5b35f1c97c16`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-12-23
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #512 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-24-7693cd6`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-24-7693cd6`
- **Commit**: `7693cd60e478211007c69969fac62973d053c96c`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-12-24
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #513 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-25-5961c9f`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-25-5961c9f`
- **Commit**: `5961c9fd4212ea03ae50d96966fdbc77c7ee844b`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-12-25
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #514 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-26-49ee375`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-26-49ee375`
- **Commit**: `49ee37579e9a29bb48fec98b185234c27a9e578c`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-12-26
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #515 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-27-abffb8e`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-27-abffb8e`
- **Commit**: `abffb8ed37a004f343afa22924d735948f24a586`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-12-27
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #516 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-28-8264fd8`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-28-8264fd8`
- **Commit**: `8264fd8759274781b680f09d0ea20021697aebf3`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-12-28
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #517 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-29-c56ecba`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-29-c56ecba`
- **Commit**: `c56ecbac675378593caa494436574e452e90aa1f`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-12-29
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #518 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-30-e6db798`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-30-e6db798`
- **Commit**: `e6db798991e3a360be3f4a2c21b3e95f87163ce1`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-12-30
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #519 — `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-31-eceeae0`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2026-12-31-eceeae0`
- **Commit**: `eceeae0553190b9c56f21d6f40971e29ca30fc40`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2026-12-31
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #520 — `rollback/docs-auto-regenerate-codebase-map-md-s-2027-01-01-a55e952`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2027-01-01-a55e952`
- **Commit**: `a55e95267723c9fac6d88a88de78ab613da5e879`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2027-01-01
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)
---

## Snapshot #521 — `rollback/docs-auto-regenerate-codebase-map-md-s-2027-01-02-f7c818d`

- **Branch**: `rollback/docs-auto-regenerate-codebase-map-md-s-2027-01-02-f7c818d`
- **Commit**: `f7c818d2e86bfff7bbe7ab90f071d9c61714691d`
- **Subject**: docs(auto): regenerate CODEBASE_MAP.md [skip ci]
- **Date**: 2027-01-02
- **Changed**: 1 file(s), +1/-1 lines
- **Auto-generated**: yes (by update-rollback.yml)


---

*This file is maintained manually after each major change session.*
