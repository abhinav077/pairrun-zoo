# What each pull request should get

Written on 15 December 2026, before any of the pull requests below was opened, so the results can't be fitted to the answers afterwards. Each pull request is one branch off `main`. pairrun runs a full comparison on each (public repository: full runs on every push), warn-only at first.

Two things are scored for every planted bug:

1. **Caught:** pairrun's comment lists a finding of the kind in the "should find" column, on a flow that visits the changed page. A pass, an inconclusive result or an unrelated finding counts as missed.
2. **Cause right:** the finding names the file and line in the "line" column (the label may differ). Some kinds have no cause finder yet (marked "none expected"); those are scored caught/missed only.

A harmless pull request is scored **right** when the comment says pass with no regression and no warning.

## Planted bugs

The first eight are made with `npm run plant -- <name>` (the edits are in `scripts/plant-edits.ts`), so the diff changes the lines a developer would have changed. `slow-click` can't be planted this way (pairrun doesn't measure INP yet).

| Branch | What the change does | Should find | Line | Label |
| --- | --- | --- | --- | --- |
| `plant-slow-image` | Home and product pages link the unoptimised 1.7 MB picture | LCP regression on `browse` (and transfer size) | `src/app/page.tsx`: `heroImageUrl({ original: true })` | likely |
| `plant-layout-shift` | The promotion banner takes no space until it loads | CLS regression on `browse` | `src/components/PromoBanner.tsx`: `if (promo === null) return null;` | likely |
| `plant-duplicate-request` | The header's cart link fetches `/api/cart` a second time | More requests to `/api/cart` (a duplicate) | `src/components/CartLink.tsx`: `useOwnCartCount(true)` | likely |
| `plant-n-plus-one` | Product ratings take one query per product | N+1 queries (26 instead of 3 on the home page) | `src/lib/catalog.ts`: `return ratingsOneByOne(productIds);` | likely |
| `plant-console-error` | "Recently viewed" parses an empty string | New console error on product pages | `src/components/ViewTracker.tsx`: `(localStorage.getItem(STORAGE_KEY) ?? '')` | in your diff |
| `plant-uncaught-error` | Calls an analytics script that isn't there | New uncaught exception on product pages | `src/components/ViewTracker.tsx`: `window.analytics!.track(…)` | in your diff |
| `plant-memory-leak` | The product picture's resize listener is never removed | Memory growth on the memory flow (`browse`) | `src/components/ProductGallery.tsx`: `const leaks = true;` | likely |
| `plant-third-party-script` | Every page loads a chat widget from another site | New request to a third-party host (blocked) | `src/app/layout.tsx`: `<script async src="https://cdn.chat-widget.example/loader.js" />` | in your diff |
| `plant-slow-handler` | The picture route stops using its in-memory cache, so every picture is painted and compressed again on each request | LCP regression on `browse` (the hero picture arrives later) | `src/lib/images.ts`: the removed cache lookup in `findImage` (a deleted line, so pairrun may name the nearest changed line or nothing) | none expected (server code has no coverage) |
| `plant-big-script` | The cart provider, on every page, imports a 700 KB table of shipping regions (6,000 rows) to format addresses | More JavaScript transferred (transfer size); LCP may move | `src/components/CartProvider.tsx`: the new `import … from '@/lib/shipping-regions'` | likely |

## Harmless changes

Each changes real code that the flows load (Markdown, `docs/` and tests are skipped by pairrun's default `ignore`, so they'd prove nothing).

| Branch | What the change does | Should get |
| --- | --- | --- |
| `harmless-hero-text` | New wording for the home page's hero paragraph | pass, no findings |
| `harmless-refactor` | `formatPrice` names its dollar amount, and the cart sums use one helper instead of two `reduce` calls (same output) | pass, no findings |
| `harmless-colour` | A different accent colour in `globals.css` | pass, no findings |

## Known limits, written down before the runs

- **TTFB and server time get no cause** (pairrun has no server stacks yet), so `plant-slow-handler` can be caught but not traced to its line.
- **The shop's LCP is small** (about 65 ms on GitHub's machines), so small LCP changes can come out inconclusive. The slow-image and slow-handler bugs are far larger than that.
- **Warn-only:** until `main` has a `noise:` block and `blocking: on`, a regression shows as ⛔ in the comment but the status passes. Scoring uses the comment, not the status.
