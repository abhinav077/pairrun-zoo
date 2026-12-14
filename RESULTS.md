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
