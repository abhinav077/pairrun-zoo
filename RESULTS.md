# Results

Scored against [`EXPECTED.md`](EXPECTED.md), with the rules written there. Each round links the measure runs.

## Round 1: 14 December 2026, pairrun 1.1.0, before calibration

Full runs (20 pairs), warn-only, Δ from each run's own pairs (no `noise:` block yet).

| PR | Bug | Caught | What pairrun found | Line named | Cause right |
| --- | --- | --- | --- | --- | --- |
| [#1](https://github.com/abhinav077/pairrun-zoo/pull/1) | slow-image | ✅ | ⛔ LCP +294% (browse), +251% (checkout); new requests, larger downloads | `src/app/page.tsx:10` `heroImageUrl({ original: true })` | ✅ |
| [#2](https://github.com/abhinav077/pairrun-zoo/pull/2) | layout-shift | ✅ | ⛔ CLS +0.102 (browse) | `src/components/PromoBanner.tsx:37` | ✅ |
| [#3](https://github.com/abhinav077/pairrun-zoo/pull/3) | duplicate-request | ✅ | ⚠️ duplicate `GET /api/cart` in all 4 flows | `src/components/CartLink.tsx:12` | ✅ |
| [#4](https://github.com/abhinav077/pairrun-zoo/pull/4) | n-plus-one | ✅ | ⛔ N+1 (24× on home, 6× on category), ⛔ LCP +16% | `src/lib/catalog.ts:125` | ✅ |
| [#5](https://github.com/abhinav077/pairrun-zoo/pull/5) | console-error | ✅ | ⚠️ new console error on product pages (20 of 20 runs) | `src/components/ViewTracker.tsx:51` | ✅ |
| [#6](https://github.com/abhinav077/pairrun-zoo/pull/6) | uncaught-error | ✅ | ⛔ new uncaught exception (20 of 20 runs) | `src/components/ViewTracker.tsx:34` | ✅ |
| [#7](https://github.com/abhinav077/pairrun-zoo/pull/7) | memory-leak | ✅ | ⚠️ memory growth +1.1 MB/loop | `src/components/ProductGallery.tsx:28` | ✅ |
| [#8](https://github.com/abhinav077/pairrun-zoo/pull/8) | third-party-script | ✅ | ⚠️ new third-party domain in all 4 flows | `src/app/layout.tsx:23` | ✅ |
| [#9](https://github.com/abhinav077/pairrun-zoo/pull/9) | slow-handler | ✅ | ⛔ LCP +80% (browse), +52% (checkout); server CPU +370% | `src/lib/images.ts:60`, the line right after the deleted cache lookup (checkout only) | ✅ (nearest changed line, as EXPECTED allows) |
| [#10](https://github.com/abhinav077/pairrun-zoo/pull/10) | big-script | ✅ | ⛔ LCP +15% (browse); main-thread CPU +9–17% in all flows; larger downloads, a new chunk | `src/components/CartProvider.tsx:89`, the line that puts the table in the context value, not the `import` line EXPECTED names | ❌ by the written rule (a changed line of the same change) |

| PR | Change | Outcome | Right |
| --- | --- | --- | --- |
| [#11](https://github.com/abhinav077/pairrun-zoo/pull/11) | hero text | ❔ inconclusive (checkout server CPU, login LCP); no regression, no warning | ❌ by the written rule (not a pass) |
| [#12](https://github.com/abhinav077/pairrun-zoo/pull/12) | refactor | ✅ pass | ✅ |
| [#13](https://github.com/abhinav077/pairrun-zoo/pull/13) | accent colour | ❔ inconclusive; no regression, no warning | ❌ by the written rule |

**Round 1 totals:** caught 10 of 10; cause right 9 of 10; harmless: 0 false regressions or warnings in 3, 1 of 3 a clean pass (2 inconclusive on small metrics).

## Round 2: 15 December 2026, pairrun 1.1.0, calibrated, blocking on

`main` got the `noise:` block from 20 A/A runs (0 false regressions, 0 false warnings) and `blocking: on`; each branch merged `main` (pairrun reads `noise:` from the merge base). Status = the `pairrun` commit status.

| PR | Bug | Caught | Status | What changed from round 1 | Cause right |
| --- | --- | --- | --- | --- | --- |
| #1 | slow-image | ✅ | ⛔ failure | same findings | ✅ |
| #2 | layout-shift | ✅ | ⛔ failure | same | ✅ |
| #3 | duplicate-request | ✅ | warn (passes) | same | ✅ |
| #4 | n-plus-one | ✅ | ⛔ failure | N+1 still blocks; LCP +16% is now under the calibrated Δ (a warning or less) | ✅ |
| #5 | console-error | ✅ | warn | same | ✅ |
| #6 | uncaught-error | ✅ | ⛔ failure | same | ✅ |
| #7 | memory-leak | ✅ | warn | same | ✅ |
| #8 | third-party-script | ✅ | warn | same | ✅ |
| #9 | slow-handler | ✅ | ⛔ failure | same (LCP +91% browse, +49% checkout) | ✅ (nearest changed line) |
| #10 | big-script | ✅ | ⛔ failure | the blocking LCP is now `login` (+17%); main-thread CPU in all flows | ❌ by the written rule (same line 89 as round 1) |

| PR | Change | Status | Right |
| --- | --- | --- | --- |
| #11 | hero text | ❔ inconclusive (server CPU, account LCP/FCP) | ❌ by the written rule |
| #12 | refactor | ✅ passed | ✅ |
| #13 | accent colour | ✅ passed | ✅ |

**Round 2 totals:** caught 10 of 10; cause right 9 of 10; blocking: the 6 bugs whose kinds block (LCP, CLS, N+1, uncaught exception) failed the status, the 4 warning kinds passed with warnings, as designed; harmless: 2 of 3 clean passes, 1 inconclusive, 0 false regressions or warnings.
