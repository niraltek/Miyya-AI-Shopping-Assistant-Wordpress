# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Scope: `plugin-frontend/` — the Angular 22 SPA that ships **inside the WordPress plugin**. One
bundle renders twice: the merchant screens in wp-admin, and the shopper chat widget in an iframe
on the public storefront. Repo-wide context is in the root [CLAUDE.md](../CLAUDE.md); the PHP host
that injects this bundle is [../wordpress-plugin/CLAUDE.md](../wordpress-plugin/CLAUDE.md).
`README.md` here is the stock Angular CLI text — this file is the real one.

## Commands (run from `plugin-frontend/`)

```
npm run build                                              # writes into ../wordpress-plugin/dist/plugin-frontend/
npm test -- --watch=false                                  # vitest via @angular/build:unit-test
npm test -- --include src/app/features/chat/components/chat-component/chat-component.spec.ts
npm start                                                  # ng serve, standalone
```

- `npm run build` writes **straight into `wordpress-plugin/dist/plugin-frontend/`**
  (`outputPath` in `angular.json`), so the shipped bundle can never drift from source. That
  directory is gitignored and untracked: a fresh clone has no bundle and the plugin renders
  nothing until someone builds locally.
- **`"baseHref": "./"` is set in `angular.json`, as in the reference project** - never pass
  `--base-href` on the command line. Every path in the built `index.html` is relative to the
  `dist` folder, so the same build works wherever the plugin is installed; wp-admin, which serves
  that file through `admin-post.php`, swaps the base for the real `dist` URL
  (`Miyya_Plugin::build_url()`), and the storefront loads `main-*.js` by its full URL.
- Under `npm start` there is no `window.AIAssistantConfig`, so public API calls use
  `environment.development.ts` (`http://localhost:8000`). Production uses
  `environment.production.ts` (`https://app.heymiyya.com`). A nonempty WordPress-injected
  API origin takes precedence. No merchant email is invented: privileged connection and
  setup operations require the identity and authenticated proxy supplied by WordPress.
- WordPress.org distributes the plugin. Run `npm test -- --watch=false` here before a release.

## The Shopify admin

The same bundle is also the Shopify app's admin page, served by the backend
(`backend/app/api/routes/shopify.py`) with `AIAssistantConfig.platform = 'shopify'`. Two things
change there and nothing else: `MerchantApiService` sends `Authorization: Bearer` + App Bridge's
`window.shopify.idToken()` to `merchantApiUrl` (the backend's `/api/v1/shopify/merchant/`) instead of
the WordPress nonce, and `LayoutComponent` shows Dashboard, Miyya Setup, Catalog Sync and
Settings (Connect and Diagnostics are about the WordPress plugin). `SettingsComponent` knows it
is in Shopify too: "Admins only" is offered as "Preview only" (the theme editor preview),
disconnecting goes to `connection/disconnect` and back to `/setup`, and the WordPress-only text
(REST API keys, caching plugins, Diagnostics) is replaced. `SetupComponent` knows it is
in Shopify (`shopify`): its Connect step uses the same popup but calls `setup/connect` and carries
on in place (no approval page: the install granted access). The app never edits the theme
(App Store requirement 5.1.1): on the Go live step it reads `setup/theme-embed` only for
`activationUrl`, and the **Go live** button (`goLive`) opens that theme editor link in a new tab
(`window.open(url, '_blank', 'noopener')`) with Miyya chat switched on under App embeds. The
merchant previews it and clicks Save. Only then is the theme checked: when they return to the tab
(`visibilitychange`) or click "I've saved, check now", `setup/launch` runs, and it finishes only
when the live theme has the chat on; otherwise the backend answers 409 and the step offers
"Open theme editor again". One-click setup stops at Go live on Shopify. Wix and Magento are
unchanged (Go live runs on arrival). Until Connect, `connection/status` says `failed`, so
the dashboard and Catalog Sync send the merchant to `/setup`. Any new merchant screen that should work in Shopify needs its paths answered by
`routes/shopify_merchant.py` too.

On a Shopify **storefront** the widget config carries `platform: 'shopify'` and `cartApiUrl`
(the shop root), and `CartService` uses Shopify's AJAX cart (`cart.js`, `cart/add.js`,
`cart/change.js`, `cart/clear.js`) by variant id instead of the Store API; no nonce and no cart
token to the backend.

On a Magento storefront (`platform: 'magento'`, `cartApiUrl` = the store view's link URL)
`CartService` works the shopper's own session the way the theme's buttons do:
`customer/section/load` to read, `checkout/cart/add` (+ `super_attribute[<attribute id>]` from
`CartHint.magentoOptions`) to add, `checkout/sidebar/updateItemQty|removeItem` to change and
remove, all with the `form_key` cookie. Every add is confirmed by reading the cart back and the
store's own message is shown when it refused. Tests: `cart-service-magento.spec.ts`.

## What the chat reports back

Product navigation and cart actions do not send automatic interaction analytics to the
hosted service. Chat sends messages and necessary product/cart context; ratings and feedback
comments are sent only when submitted. `CopilotService.shopperHeaders` fetches
`AIAssistantConfig.shopperTokenUrl` at send time (never at page load), caches a guest answer for a
minute and sends `X-Shopper-Token` when the store vouched for a logged-in customer.

## How the app learns where and who it is

Everything comes from `window.AIAssistantConfig`, injected by the plugin's PHP
(`admin/class-miyya-admin-app.php` in wp-admin, `class-miyya-frontend-widget.php` in the storefront iframe). It is
declared in a `models/` file and augmented onto `Window` in `src/global.d.ts` — a `.d.ts` deliberately,
because `tsconfig.spec.json` includes only `*.d.ts` and `*.spec.ts` and would otherwise not see
it. Services read it **once at construction** and re-send `(email, storeUrl)` on every call.

The storefront config carries `storeUrl` but **no `email`** — a shopper is not the merchant.

One routing rule the structure section below does not mention: `catalog-sync/:syncRunId` must stay
**after** the bare `catalog-sync` path in `app.routes.ts`, or the consent screen is swallowed by
the parameter.

`plugin-frontend/` has no `.env` file. The API origin is resolved at runtime from `window.AIAssistantConfig.apiBaseUrl`, which the plugin injects from the `MIYYA_API_BASE_URL` constant in `wordpress-plugin/ai-assistant.php` (overridable per-site via `wp-config.php` or the `ai_assistant_api_base_url` filter). A nonempty injected value takes priority over the environment default: `http://localhost:8000` for development and `https://app.heymiyya.com` for production. Angular file replacements select the environment for each build.

## Plugin frontend structure (`plugin-frontend/src/app/`)

The same `core/` + `features/` + `shared/` layout as `admin-frontend/`. Every route in
`app.routes.ts` is a lazy `loadComponent`, so each screen ships in its own chunk and the initial
bundle stays small (both PHP hosts resolve lazy chunks: wp-admin through `index.html`'s repointed
`<base href>`, the storefront because ES modules resolve `./chunk-*.js` against `main`'s own URL).

- `core/` — app-wide plumbing with no screen of its own: `interceptors/ngrok/` (adds
  `ngrok-skip-browser-warning: true` to requests whose host matches an ngrok domain, so a tunnelled
  dev backend returns JSON instead of ngrok's interstitial; host-matched, so inert in production),
  `interceptors/subscription/`, `services/merchant-api-service/` (calls the **plugin's own WP REST
  routes** with `X-WP-Nonce` and `withCredentials`, because merchant credentials stay in PHP and
  WordPress authenticates the admin) and `utils/navigation.ts` (`navigateTop`).
- `features/<feature>/` — one folder per area, each holding its own `components/`, `services/`,
  `models/` and, where needed, `utils/`:
  - `chat/` — the chat panel and its inline/drawer views (`chat`, `product-results-panel`,
    `comparison-panel`, `inline-product-list`, `inline-comparison`, `inline-category-grid`), the
    chat client `copilot-service`, `chat-launcher` (a shared signal so any screen can open the one
    mounted chat panel), `markdown-service`, and `utils/markdown.ts` / `product-display.ts` /
    `dummy-products.ts`.
  - `catalog/` — catalog sync, its progress and scope screens, `catalog-service`, `embedding-service`.
  - `store/` — connect, connected, connect-error and settings, `woocommerce-service`,
    `webhook-service`, and the widget layout/visibility models.
  - `setup/` — the guided setup and terms screens, `setup-service`, `portal-access-service`,
    `utils/setup-progress.ts`.
  - `dashboard/`, `billing/` (subscription banner and service), `layout/`.
- `shared/` — what several features use: `services/theme-service/`, `models/theme.ts`,
  `utils/validation.ts`.

Services read the API origin and merchant identity from `window.AIAssistantConfig` once at
construction and re-send `(email, storeUrl)` on every call. `utils/` folders hold pure data and
helpers, no injectables: `features/chat/utils/markdown.ts` is the markdown pipeline itself
(`marked` + `marked-highlight`/`highlight.js` + `DOMPurify`) kept as pure functions so it is
testable without DI; components never import it directly but inject `markdown-service`, the one
seam every render goes through. Interfaces and types live in each feature's `models/`, one file per
domain, never inside a component. `AIAssistantConfig` is augmented onto `Window` in
`src/global.d.ts` (a `.d.ts` deliberately, so `tsconfig.spec.json` — which includes only `*.d.ts`
and `*.spec.ts` — sees it too).
- **Angular 22 idiom**: services use the new `@Service()` decorator (root-provided, no `providedIn` argument) rather than `@Injectable({providedIn:'root'})`. `chat-launcher` is still on the old form; both work — follow `@Service()` for anything new. Components are standalone with `imports: [...]`, and state is signals (`signal`, `computed`, `input()`, `viewChild`) throughout, not `@Input`/`BehaviorSubject`
- Routing is hash-based (`withHashLocation()` in `app.config.ts`) so it cannot fight wp-admin's own `admin.php?page=` URLs. The initial route comes from `window.AIAssistantConfig.route`, mapped from the WP page slug in `admin/class-miyya-admin-app.php`. Two routes are unusual: `widget` sits **outside** the `LayoutComponent` shell (it is what the storefront iframe boots into), and `chat` is a `canActivate` guard that opens the already-mounted chat panel and redirects to `/dashboard` — rendering `ChatComponent` at that route as well would put a second, independent conversation on the page
- Errors from `HttpClient` arrive as `HttpErrorResponse`; the 409 from `POST /catalog-sync/start` carries the in-flight `syncRunId` in `err.error`, which `catalog-sync-component` uses to redirect to the running sync instead of showing an error

## Miyya Setup (`/setup`, `features/setup/components/setup-component`)

The guided first run (connect → catalog → free trial → private chat → launch check → go live). It replaced the old Dashboard/post-connect checklist, whose steps sent merchants to the admin portal. Rules for working on it:

- **Decisions are pure and live in `features/setup/utils/setup-progress.ts`** (`deriveSteps`, `deriveCatalogReadiness`, `deriveTrialPhase`, `isCurrentRun`), with their own spec. The component only reads facts, calls services and renders. A step is done only if every earlier step is (`deriveSteps`).
- **Catalog "ready" needs the import *and* the AI-search index.** A finished import with an index still running is `syncing`. Run history outlives a disconnect, so a run counts only if it began no earlier than `store.connectedAt` — otherwise a reconnect would show the old catalog as done and never start the first import.
- **The first import starts automatically, once per page load** (`autoSyncTried`); a failed one is shown with a retry, never silently re-run. A 409 follows the run already in flight.
- **Never decide entitlement here.** The trial step reads `SubscriptionService`; `deriveTrialPhase` maps `reason` to a screen and the backend's refusal text (`detail.message`) is shown as is. Billing switched off (`enforced: false`) skips the step.
- **The private preview is the existing wp-admin chat** (`ChatLauncher.open()`), gated by `chat-component`'s own setup check (a plan and a finished catalog). The merchant's yes/no is saved through `SetupService`; a no shows a catalog check with Re-sync / Re-index / Test again.
- **Polling stops when nothing is pending** (`needsPolling`). A finished setup costs no requests.
- `connected-component` hands the merchant on to `config.setupUrl` (top window) once the webhooks are registered; with them unregistered it stays, with Retry. The Dashboard no longer shows a setup reminder card.

## Chat is the copilot, and only the copilot
`chat-component` sends every message to the backend, and the backend is its only source of answers. There is **no local fallback and no mock data anywhere in the frontend**: no fixture catalog, no keyword intent replies, no hardcoded question sets. When `CopilotService.isConfigured` is false (no `window.AIAssistantConfig.storeUrl` — `ng serve`, or a page that rendered without config) the chat says it cannot reach the catalog and sends nothing.

**Keep it that way.** An answer assembled locally describes products the merchant does not sell, which is worse than no answer: it is indistinguishable from a bug, and it can reach a real shopper on a storefront. If a local dev path is ever needed, point it at a real backend.

`features/chat/utils/dummy-products.ts` contains fixtures imported by component tests only.
The production chat never responds to a keyword with local product data.

Conversation storage is scoped by both API base URL and store URL. Starting or clearing
one store's chat must not replace another store's session on the same origin, and a
backend change must not forward the old backend's conversation secret. The previous
unscoped storage entry is not adopted because it carries no backend identity.

- `features/chat/services/copilot-service/` is the client: `POST /api/v1/copilot/conversations` once, then a turn per message — over `streamMessage` (SSE), with the plain `sendMessage` POST kept as the non-streaming equivalent. The conversation is authorized by the **session secret** returned exactly once at creation and sent as `X-Conversation-Secret` — a conversation id alone authorizes nothing. It is **persisted in localStorage** under `aiAssistantCopilotSession`, deliberately: opening a product from the results is a new tab by design, and a conversation that could not survive that left the shopper re-introduced to an empty chat having lost everything they had said. The trade is stated in the service's own docstring — another script on the merchant's storefront can read the key and continue that shopper's session, but it authorizes one anonymous conversation and nothing else (no store keys, no admin scope, no other shopper), and a hostile script already on the page could read the transcript out of the DOM regardless. Only the id and the secret are stored, never the transcript, which is re-fetched with `getConversation`.
- **`streamMessage` is hand-rolled SSE over `fetch`, not `EventSource`.** `EventSource` can neither POST nor set a header, and both are required here (the turn is a POST body, and the session secret is a header) — so it reads `response.body` as a byte stream and frames records itself. Two details in that parser are load-bearing: CRLF is normalised **after** chunk concatenation, so a `\r\n` split across two byte chunks still frames correctly, and a trailing partial record is processed at `done`. `turn.completed` resolves immediately: never wait for socket EOF or cleanup, and never parse subsequent trailers. It throws on `turn.failed`; `chat-component` appends a message on the first `assistant.delta` and rewrites it in place as text arrives, then replaces it with the reconciled blocks at completion. If transport/framing fails before completion, a bounded, authenticated GET to `/conversations/{id}/messages/result?clientMessageId=...` recovers only that message's committed answer, without POSTing another turn. Domain/HTTP failures and UI callback exceptions are not recovered this way. `fetch` also adds the host-scoped ngrok bypass header explicitly because Angular interceptors do not run for it.
- An answer is a **list of typed blocks** (`features/chat/models/copilot.ts`, mirroring `app/copilot/schemas/blocks.py`), not prose plus a product array. `productsFromBlocks` / `comparisonFromBlocks` / `textFromBlocks` map them onto the shapes the existing panels render. `ProductCard.priceIsLive` distinguishes a catalog price from one verified against the live store this turn — do not default it to true.
- **A comparison table's rows come from the backend, and the panel derives none of its own.** `ComparisonBlock` carries `products` *and* `rows`; `comparisonFromBlocks` keeps both, and `comparison-panel-component` renders exactly what it is given. Which fields are worth comparing is a fact about the merchant's catalog — their attribute names, the `comparisonFields` configured for the category, and which axes the selected products actually share — resolved in `app/services/product_comparison_service.py` and not derivable in a browser. The panel used to take a `Product[]` and lay out five fixed rows, two of which (brand, category) a `ProductCard` does not carry at all and so rendered permanently blank, while a store selling laptops never saw RAM or storage. `values` is **positional** against `products` and `null` means "the store listed nothing" — render it as such, never as an empty cell or a zero, both of which read as an answer. A row whose width does not match the column count is dropped rather than realigned, at both ends.
- **A comparison holds between 2 and 4 products.** `MAX_COMPARE_PRODUCTS` / `MIN_COMPARE_PRODUCTS` (frontend, `features/chat/models/product.ts`) mirror `COPILOT_MAX_COMPARE_PRODUCTS` (backend, **4**) and `MIN_COMPARE_PRODUCTS` (`tools/product/compare.py`, **2**) — keep them in step, because a UI that allowed more would let a shopper tick products the compare tool then truncates away. Four is a product decision, not a layout limit: someone deciding between more than four things is not comparing any more, and it is also the width at which every column still fits the panel without a sideways scroll (`MAX_FITTED_COLUMNS` equals it). Two is the floor because one product is not a comparison, and it is one named constant read by all three enforcers — the tool, `_resolve_references`' fallback, and the composer's surviving-column check — so the floor cannot drift between them. `MAX_LIVE_PRODUCTS` (8) must stay at or above the max, or a wide comparison silently shows catalog prices beside live ones. The reasoning cap is the subtle one: `_ground` keeps every compared product past `copilot_max_reasoning_products`, because the composer builds columns from grounded entities and a trim there dropped the whole table rather than one column of it. The scrolling branch in the panel is **not** dead code — comparison blocks live in the transcript and are re-fetched by `getConversation`, so a block produced under a higher cap can still be rendered.
- **Every attribute any compared product carries becomes a row.** Not the intersection, and not "at least two products" — both were tried and both hid real differences. Knowing that one watch lists a strap material and the other does not is exactly what someone comparing them wants; the absent cell is `None` and renders as "Not listed", a stated absence rather than a blank. Rows are ordered by how many products carry them (widest first, then alphabetical) so the axis that actually separates them leads and the order is stable between identical questions. Bounded by `MAX_ATTRIBUTE_ROWS` (12) and by the four-product ceiling. `sku` is deliberately **not** a base field — an internal stock code is not a reason to pick one product over another, and it cost a row of a table whose whole job is helping someone decide; a merchant who wants it can still name it in the category profile's `comparisonFields`.
- **The shopper's tick-boxes are the reference.** "Compare these" names no product in the sentence, so the planner correctly reports `compare` with empty `references` — it may never invent an id. `pageContext.selectedProductIds` is what closes that: `validate_page_context` keeps it as a **list** (the scalar rule silently dropped it, so a selection never reached a turn at all), `_shopper_selection` keeps only ids the conversation actually showed — `page_context` is a claim by a browser on a public storefront, and `known_product_ids()` is the same guard reference resolution already relies on — and `_resolve_references` falls back to that selection **only when the planner named no reference**, because a rule for silence must not overrule speech. `ConversationState.shown_product_ids` is what makes a selection spanning several searches resolve: `result_set` holds only the latest page, but earlier answers stay scrolled back with their panels live.
- **Suggestion chips are typing shortcuts, not a question set.** On an empty chat with the assistant ready (`isFresh`) a welcome screen replaces the greeting and the openers are its "Try asking" cards (`starterCards`, kept while the shopper types); after that, the one row above the composer (`suggestions` in `chat-component.ts`) shows four recommendation shortcuts ("Any better option?", "What goes well with this?", …) while `productInFocus` holds. Every chip calls the same `sendMessage(text)` the composer does, so it becomes a user message and an ordinary turn. Nothing decides what a chip means; the planner reads the words as it would typed text. `productInFocus` mirrors when the backend can resolve "this": the newest answer showed exactly one product, or the widget is on a product page and the chat has shown nothing yet. After a multi-product answer, a comparison or an error, the same words get "Which product did you mean?", so no chips show there; a single tick-box doesn't count either, because the backend uses the selection only for comparisons. The row is derived, not stored: a click appends a user message, the newest message is no longer an answer, and the chips vanish until the next one. It also hides while a turn runs or the shopper has typed something, since a chip click empties the box.
- **Intent detection is no longer done in the component.** Deciding that a message is a comparison, a "cheapest" question or a new search is interpretation, and puts interpretation behind the planner, which can see conversation state the component cannot (which products were already shown — what makes "compare the first two" resolvable).
- `Product.productId` is a **string**, because a real product is identified by the backend's `uuidv7`. `CopilotService.toProduct` is now the only thing that constructs a `Product`.
- **Add to cart goes to WooCommerce, not the backend.** `toProduct` sets `cartProductId` only for a `simple` product (a variable one needs an option picked on its page). `CartService` (`features/chat/services/cart-service/`) calls the Store API at `AIAssistantConfig.storeApiUrl` with the shopper's cookie — `GET cart` for a fresh `Nonce` header, then `POST cart/add-item` — and posts `{cart: 'updated'}` to the host page for the mini-cart. Per-product state is a signal; `add-to-cart-component` renders nothing where an add is impossible (wp-admin has no `storeApiUrl`), so card templates place it unconditionally. Never bake a nonce into the config: storefront pages are cached.
- **Chat cart commands** (`CartService.execute`, one run per `commandId`, claimed in localStorage before any write) are `add`, `remove`, `update`, `clear`, `view`, `checkout`. `update` sets ONE existing line to a new total with `POST cart/update-item` - it reads the live cart first, refuses when no line or several lines fit (asks rather than changing the wrong one), and reports success only when the store's reply shows the new quantity. `clear` is `DELETE cart/items`, followed by a fresh `GET cart` that must come back empty. Never implement a quantity change as `add-item`: WooCommerce increments an existing line, so "make it 2" on a line of 1 would become 3.
- **An assistant answer is rendered as markdown; a shopper's own message never is.** The pipeline is one direction and has no shortcuts:

  ```text
  LLM markdown -> marked -> highlight.js (marked-highlight) -> DOMPurify -> [innerHTML]
  ```

  `MarkdownService` (`features/chat/services/markdown-service/`) is the only supported entry point; the pure implementation is `features/chat/utils/markdown.ts`. Highlighting runs **before** sanitizing, deliberately — it produces markup, and markup from this pipeline is untrusted like everything else in it. `bypassSecurityTrustHtml` is called nowhere, so Angular's own sanitizer runs as a second pass, and the result is stored on `ChatMessage.html` rather than computed in a template expression, which would re-parse the whole transcript on every render.
- **`class` is allowed through the sanitizer, and a hook is what makes that safe.** highlight.js emits `<span class="hljs-keyword">`, so the attribute has to survive — but an open `class` would hand a language model Tailwind utilities (`fixed inset-0 z-50` over a merchant's storefront). The `afterSanitizeAttributes` hook keeps only `hljs`, `hljs-*` and `language-*` and drops the rest. The same hook forces every link to `target="_blank"` + `rel="noopener noreferrer"`, because the widget runs in an iframe *on* the storefront.
- **Markdown renders WHILE it streams**, re-parsed per `assistant.delta` — one message, not the transcript. Half-written markdown degrades quietly by itself (an unclosed `**` is the characters the shopper watched being typed, and becomes bold when the pair closes), with exactly one exception: an unfinished ``` fence makes marked read the rest of the answer as code, so `renderStreamingMarkdown` closes it. The streaming render carries **no products** — the grounded list does not exist until `turn.completed`, when the final `render()` adds the links.
- **Typography comes from packages, not from rules written here.** `@tailwindcss/typography` (`prose prose-sm dark:prose-invert max-w-none` on the container) styles tags that arrive at runtime and have no template to hang utilities on, and highlight.js's own `github.css` / `github-dark.css` colour the code — the dark one nested under `:where(.dark)` in `src/styles.scss`, because this app's dark mode is the merchant's class-based choice and not the OS preference. What remains hand-written in `.aa-markdown` is only what no package could know: the product-link and rating styles that `utils/markdown.ts` adds to the tree, and making tables scroll rather than widen the 560px iframe. It lives in `src/styles.scss` and **not** in the component's stylesheet — tags injected via `[innerHTML]` carry no `_ngcontent` attribute, so component-scoped rules would never reach them.
- **Product cards never pass through markdown.** They arrive as typed blocks and are rendered by `inline-product-list-component` (in the transcript, beneath the answer), `product-results-panel-component` (the drawer) and `comparison-panel-component`. What the renderer does with the product list is turn each *mention of a name* in the prose into a link; it never builds a card, and the composer prompt forbids the model from writing card markup — which the sanitizer would strip anyway.
- **An answer's products live in the conversation, not only in the drawer.** The transcript used to hold a "N products in the panel" pointer, so scrolling back to an answer showed a sentence about results that were somewhere else. Cards now render inline under each answer (three, then "Show all"), each with `Product.reason` — the composer's one grounded line on why it fits, checked server-side against that product's own facts — and a strikethrough `regularPrice` only for a real discount. Comparisons render inline too (`inline-comparison-component`): exactly the compared products, rows with nothing listed for any of them dropped, the lowest price marked (with the difference when two are compared — display arithmetic over prices already shown), and "Full table" opening the wide drawer. So **the drawer never opens by itself**: `sidePanelRequested` is set only by the header toggle and "Full table", and `sidePanelDismissed` remains the shopper's own "closed" choice — a drawer they closed stays closed when a new answer arrives.
- **An answer is text, not a bubble.** No avatar and no card around assistant prose, so it and the products beneath it use the widget's width; the time and answer duration moved to a hover title, and a quiet footer says "Prices checked live with the store" only when every shown price was. Prices print through `features/chat/utils/product-display.ts` (`formatPrice`, `comparisonCellText`): the card's `currency` is the store's own symbol, read server-side from WooCommerce's `price_html`, with "M.R.P." and a % off for a real discount. A product with no reviews shows "No reviews yet" — the backend sends no rating at all when `rating_count` is 0.
- **The wait shows one current status.** The widget starts with a sending indicator, then shows the stage from the event stream. The server supplies each progress label. The indicator disappears at the first reply text or completion. Keep the final answer in the same message element as the preview. Follow short replies, keep the opening of long answers visible and respect manual scrolling.
- **Follow-up chips are the newest answer's `refinement_chips` and clarification options**, read by `suggestionsFromBlocks` into `ChatMessage.suggestions` and shown under the last assistant message only, withdrawn while a turn is in flight. A chip sends its `message` exactly as if typed — turns carry text only, so it goes through the planner and every provenance check like anything else. The backend derives them from the products on screen (`app/copilot/engine/refinement_suggestions.py`) and brand chips for a store overview (`catalog_overview.py`). That overview's departments arrive as a `category_grid` block, read by `categoriesFromBlocks` into `ChatMessage.categories` and rendered by `inline-category-grid-component`: two columns of photo tiles (count, "from ₹…"), six shown then "Show all N categories" in place; a tap sends the tile's `message`.
- `GET /api/v1/copilot/catalog/capabilities` derives categories, brand, price band and attribute facets from the merchant's own catalog, and `CopilotService.getCatalogCapabilities` wraps it. The chat reads it once for its opening chips — the store's two biggest categories as "Show me …" — keeping the generic set when it fails. It is still the real replacement for the deleted hardcoded questionnaire, should guided filtering come back. Its attribute facets depend on the search projection being built (see **Search projection**).
- **Clearing the chat resets the whole session, not just the transcript.** The bin in the header → a confirm dialog → `confirmClear`, which ends the conversation server-side (`DELETE /conversations/{id}` clears the live Redis state and marks the row closed, keeping the transcript as the audit trail), drops the stored credential so the next page load cannot resume it, and calls `resetSession`. What `resetSession` clears beyond the messages is the part that matters: the **compare selection** (it rides along as `pageContext.selectedProductIds`, so leaving it made a brand-new conversation's first question refer to products picked in the deleted one), the retry state behind the Retry button, and the loading/typing flags. An **in-flight turn is handled by a `sessionEpoch` counter** rather than by cancelling it: every turn captures the epoch it started in and drops its own result if the epoch moved, because the server turn is already running and the problem is which session its answer is displayed in. Every deferred callback needs that guard, including the ones inside `finishSearchLoading`, so a clear landing between an answer arriving and its render cannot resurrect it.

**The chat's look follows the reference design in `F:/commerce-ai-platform/frontend`** (`features/chatbot`): accent-gradient header with white controls (`.aa-header-button`), welcome screen, gradient user bubbles, a "Miyya" label with a shimmer while thinking, ring-style chips and composer, copy + thumbs under each answer. Only the skin was taken: the panel geometry, drawer, drag and storefront-frame rules are this app's own. The launcher is 51.2px with a 32px mark, centred in an 80px storefront frame so its outer ring stays visible.

**Brand (Miyya).** The source of truth is the pack in `public/Miyya_Brand_Asset_Pack_Final/` (colours in `06_Brand_Guidelines`: primary deep blue **#072D73**, white, black). It is committed here for reference only and **excluded from the build** by an `ignore` in `angular.json` - without it the whole pack (3.6MB, plus Windows `Zone.Identifier` files) would ship in the plugin zip. Rules that follow from the product's two hosts:
- **The mark is inline, never an `<img>`.** The storefront widget runs in a `srcdoc` iframe whose config has no `assetsBaseUrl`, so a relative image path is broken there (wp-admin has one; the storefront does not). `MiyyaMarkComponent` (`shared/components/miyya-mark-component`) is the pack's `05_SVG/Miyya_Icon_CurrentColor.svg` verbatim, drawn in the surrounding text colour: white on the chat header and launcher, accent on a white tile. The wp-admin shell header still uses `images/miyya-icon.svg` (identical to the pack's primary icon) through `assetsBaseUrl`, which works there.
- **The default accent is `miyya`**, a palette in `tailwind.css` whose 700 step is exactly `#072d73` (the chat header gradient ends on it and accent text on white uses it). It shares the `:root` selector, so it applies before `ThemeService` runs; a merchant's own pick in Settings still wins. The launcher is solid `bg-accent-700` with the white mark, matching the pack's `03_Chatbox` launcher.
- **Name usage.** The product is "Miyya" - not "AI Commerce Copilot", "Commerce Copilot", "the copilot" or "AI Assistant" - in anything a person reads. Code identifiers (`CopilotService`, `Copilot*Block`), the `ai-assistant-*` WordPress page slugs and `aiAssistant*` storage keys are code, not copy, and stay. The launcher has **no `title`** and nothing on it may grow, move or cast a large shadow: on the storefront it is a 51.2px button centred in an 80px *circular* iframe, leaving room for its outer ring. A native tooltip would be drawn by the browser over that corner of the page. Hover is a brightness change plus a ring of at most 4px. Its accessible name, and what specs select it by, is `aria-label="Open Miyya chat"`.

WordPress loads its parent-page frame styles from `wordpress-plugin/assets/css/`.
The app's global and component styles run inside the iframe. Standalone Settings saves the
floating corner in browser storage and applies it to the Angular chat through `ChatLauncher`.
Never edit generated files under `wordpress-plugin/dist/`.

App styling is Tailwind v4, configured CSS-first in `plugin-frontend/src/tailwind.css` (no `tailwind.config.js`). Dark mode is a class variant (`@custom-variant dark`) toggled on `<html>` by `ThemeService`, not the `prefers-color-scheme` media query, so the merchant's choice wins. Accent colours are CSS custom properties (`--accent-50` … `--accent-950`) swapped by a `[data-accent="..."]` attribute on `<html>`, which is why templates use `bg-accent-500` rather than a fixed hue — a custom accent writes `--accent-base` directly. `ThemeService` reads `window.matchMedia` in its constructor. Specs that instantiate the service stub this API locally because jsdom lacks it.

## Subscription state — read it, never decide it

`SubscriptionService` loads `GET /api/v1/woocommerce/subscription-status` once through the
plugin's proxy route (the site token that authenticates it lives in PHP and never reaches
the browser) and shares the result. `SubscriptionBannerComponent` sits in the layout above
the router outlet so it is on every wp-admin screen — the merchant who needs to see it is
by definition in the middle of something else.

Three properties are load-bearing:
- **It never rejects.** A failed load leaves the state null and the banner hidden. The
  backend's 402 is what actually enforces entitlement; this is only the explanation, and
  a billing lookup failing must not stop a merchant using wp-admin.
- **Silence is the common case.** A healthy paid subscription, and any deployment with
  `enforced: false`, produce no banner at all. A notice that is always on screen has
  stopped being read by the time it matters.
- **`subscriptionInterceptor` refreshes on 402 but re-throws.** It is not error handling —
  each screen keeps its own failure UI, and swallowing the response would leave them
  showing success for a request that did not happen. The only side effect is that the
  banner appears in the same tick as the failure, so the error and its reason arrive
  together instead of the screen looking simply broken.

Nothing here decides entitlement. `allowed` is the single field the UI branches on, and it
is computed backend-side.

The status comes from the store's own billing wallet. See
[Billing and UI contracts](../CLAUDE.md#billing-and-ui-contracts). `allowed` means the store owns Miyya or has an
active trial; `reason` then says why a turn could not run - `credits_exhausted`,
`trial_usage_limit`, `trial_daily_limit` - or, with `allowed: false`, `no_subscription`,
`trial_waitlisted`, `trial_expired`, `account_frozen`. `notice` has copy for each;
`enforced: false` (billing switched off) still produces silence. The backend supplies the
complete `notice` (tone, title, detail, action label) and `setupMessage`; Angular renders
these without maintaining its own billing-message table.

Billing actions use the server-provided status and open the Miyya merchant portal through
`PortalAccessService`. The portal owns pricing, checkout and payment history for each platform.

Request failures use `shared/utils/api-response.ts` to preserve backend/WordPress messages
from flat or nested response envelopes. Only failures with no readable response use the
shared transport fallback. Settings displays live webhook status from Diagnostics; it
does not offer a local-only sync toggle or an interval that the server never schedules.

## Catalog freshness in the UI
`catalog_sync` describes one sync *attempt* and stops changing when it ends, so on a store kept current by webhooks its figures go stale the moment the first product is edited — reading them is why the dashboard used to report "72 products" on a catalog that held 73. `GET /api/v1/embeddings/status` therefore also returns `catalogCounts`, counted per request: `productsSynced` (`product` rows), `productsIndexed` (`product_embedding` rows) and `productsInStore` (the store's own `X-WP-Total`, from a `per_page=1` read cached for `STORE_PRODUCT_TOTAL_TTL_SECONDS`, since the dashboard polls sub-second and each miss is an outbound call to the merchant's store). `productsInStore` is **null, never zero**, when the store can't be reached — a failed fetch rendered as `0` would report every product as drift.

`dashboard-component` turns those into four states so it never has to guess: `up_to_date`, `catching_up` (a gap younger than `DRIFT_GRACE_PERIOD_MS` — webhook delivery is asynchronous through Action Scheduler, so seconds of lag after every edit is the healthy case and warning about it instantly just teaches merchants to ignore the warning), `behind` (that gap outlived the grace period; only here is a resync offered) and `unknown`. The grace period is timed client-side because the backend can't supply it: it knows the counts differ, not for how long. Only a store holding *more* than the catalog counts as drift — the reverse resolves itself and is never surfaced as something to fix.

**The two run cards (Catalog Sync, AI Search Index) show live work before the first sync has finished.** They are gated on `store.catalogStatus` so that run history retained from an earlier connection is never presented as current — but that gate also hid a *running* first import, which is the one moment a merchant sits on this page watching. So `catalogRunActive` / `embeddingRunActive` (a `queued`/`running`/`indexing` run is always current; retained history is always terminal) lift it, and `isIndexingActive` no longer needs the gate to keep polling. The AI Search Index run is open from the first full embedding batch, so both cards move together. Two consequences: `catalogStatus` is read once at page load, so when a sync this page saw running ends, `reloadStoreAfterFirstSync` re-reads the store row (once, and only after seeing it active) — otherwise the cards would fall back to "Not started" the moment the runs finish; and the active-poll back-off (2 s → 10 s → 30 s, there for a stuck `queued` row) restarts whenever `productsReceived` / `processedProducts` change, so a 90-second sync that is visibly progressing keeps its 2-second refresh.

**Merchants are not asked to sync after a normal edit.** Webhooks exist so that isn't necessary; "Sync now" is the repair path for a store that has genuinely fallen behind, not the routine one.


## Diagnostics is no longer a screen

There is no `/diagnostics` route, nav tab or wp-admin submenu page, and the SPA no longer calls the
plugin's `diagnostics/plugin` route (Settings used to show webhook counts from it; that card and
`DiagnosticsService` are gone). The PHP route itself is untouched.
