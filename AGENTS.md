# AGENTS.md

<!-- BEGIN SHARED ENGINEERING STANDARD -->
<!-- source-sha256: bd2270a22f78b7675a8fc725df539b2947c50b94a8033cfecc192a57541cd1ca -->
## Shared engineering standard: app scrolling and list loading

- **The page never scrolls.** The web document and desktop window use a viewport-bound app shell at every breakpoint. Header/navigation and persistent actions stay outside the scroll area; only the relevant named content panel scrolls. Give flex/grid scroll children a real size boundary (for example, `min-height: 0` and `overflow: auto`). Keep focus visible and all content reachable by keyboard, touch, screen reader and at zoom; don't clip content as a substitute for a proper scroll region.
- **Infinite scroll, backed by cursors.** When a collection needs incremental loading, use an opaque continuation cursor or provider continuation token, with a stable ordering and unique tie-breaker. Load continuously near the end of the owning scroll panel. Do not use numbered pages, page-number parameters, offset pagination, or previous/next-page controls for new app interfaces or first-party list APIs. Small bounded lists need neither pagination nor a fake cursor.
- **Handle real list states.** Deduplicate entries, guard duplicate requests, reset cursors when filters/sort change, preserve position when appending, and show loading, empty, retry and end states. A keyboard-accessible “Load more” or retry fallback may supplement automatic loading; it is not numbered pagination. Never label a client-side offset as a cursor. If a third-party source only supports offsets, isolate that constraint at the adapter and don't expose page controls; if stable continuation cannot be guaranteed, flag it before shipping.
- **Verify behavior.** For touched list/shell flows, check desktop and narrow layouts (including mobile keyboard or browser zoom as relevant): document scroll remains zero, the correct panel scrolls, cursors append without duplicate rows or focus jumps, and terminal/error states work. Preserve repo-specific rules. Apply on new or touched flows; don't rewrite unrelated screens merely to migrate doctrine.


## Shared engineering standard: UI kit, assets, and motion

- **One UI monorepo.** The `ui-primitives` monorepo owns reusable UI/UX and interaction design for our apps. Use its published or pinned exports for all UI elements and its tokens for appearance and behavior. App repos compose kit exports and bind product data and behavior; do not create app-local substitutes or forks of kit components, ad hoc UI styling, or hard-code design values. This includes layout spacing, color, type, radii, elevation, z-order, breakpoints, icon sizes and stroke, animation timing, easing, and spring parameters. Domain data and platform behavior are not design tokens.
- **Make missing pieces upstream.** If there is no appropriate component, variant, icon, token, or motion primitive, implement and verify it in `ui-primitives` first, then consume a pinned kit revision. Don’t ship a temporary app-local clone. Product views may compose kit primitives; shared behavior and styling stay in the kit, including platform-neutral adapters where needed.
- **Own the assets in source control.** Reusable icons, artwork and other UI assets belong in the kit’s versioned source/registry; product-specific brand and content assets belong in the appropriate app repo. Keep source assets and licensing/provenance as applicable. Do not rely on CDN-only assets, hotlinks, undocumented local files, untracked generated exports, or emoji substitutes for interface icons.
- **Make interactions feel alive.** Put motion in the kit and use it for feedback and continuity: press/release response, selected-state indicators that follow the control, interruptible springs, and drag/sheet transitions that track the gesture. Take interaction and component inspiration from the Liquid Glass work, **not its materials**: do not copy the glass surface, translucency/refraction, or blur as a visual treatment. Use purposeful feedback rather than gratuitous loops; honor reduced motion, preserve focus, and keep interactions responsive.
- **Verify real behavior, not preview pages.** Do not create or maintain showcase preview pages for this standard. Keep component tests and dedicated internal fixtures or targeted visual checks for normal/reduced-motion, web/desktop parity where relevant, keyboard/focus, and motion interruption. Fix kit issues upstream instead of adjusting consumers to match a preview.


## Shared engineering standard: interaction design

- **Content first, controls second.** Each task state has one visually dominant action. Group related actions; use spacing, type hierarchy, and alignment before borders, cards, badges, or extra color. Keep frequent and time-sensitive actions visible in stable places. Put genuinely secondary actions in a labeled menu or progressive disclosure, never the only path to essentials. Preserve hierarchy and reachability across narrow and wide layouts.
- **Icons have jobs, not quotas.** Use icon-only controls for familiar, unambiguous actions in context. Pair icons with visible words for unfamiliar, high-stakes, or easily confused actions. Use a consistent kit glyph family; don't add icons to every label or duplicate the same cue. Icon-only controls must have an accessible name and a kit-sized hit target independent of glyph size. Hover hints may help but must not be the only label or path.
- **Transform at a stable anchor.** When the same control changes state, keep its target, focus, and slot stable. Prefer one-shot transitions on shared shapes for related glyphs (such as a chevron turning); crossfade unrelated shapes rather than warping them. If the available action changes (for example, Play to Pause), update the accessible name with that action and keep it operable through the transition. If a control disappears while focused, move focus to a logical visible destination. Don't communicate state by motion, icon fill, or color alone.
- **Motion identifies cause and effect.** Give immediate press feedback, animate continuity from the initiating control, and keep gesture-following surfaces interruptible and reversible. Favor tokenized transform/opacity transitions, avoid frame-by-frame layout work unless profiled, and don't make users wait for ornamental animations. Reduced motion uses a stable or minimal transition while preserving immediate state feedback and equivalent controls. Borrow the clarity and responsiveness of native Apple and ChatGPT iPhone interactions, not Liquid Glass materials or brand assets.
- **Design behavior into the primitive.** Start with semantic HTML; standardize keyboard, focus, accessible names/states, overlays, and touch targets in the kit. Expose semantic variants and slots, and keep visual and motion values in kit tokens. Keep product data and policy outside reusable primitives. Compose existing primitives first, then add missing capabilities upstream rather than bypassing semantics or using a local lookalike.
- **Review the sequence, not just the screenshot.** Verify a real task from first render through interaction and result. Check keyboard and touch, visible focus and return after overlays, narrow/wide layouts, dark/light where supported, reduced motion, rapid reversal/repeated input, and loading/empty/error when applicable. Use a short recording or trace when motion is the change; check for target jumps, lost input, and content reflow. Keep these tests in the kit/consumer test harness, not public preview pages.
<!-- END SHARED ENGINEERING STANDARD -->


Guidance for AI agents working in this repository.

## Project

Thin YouTube-only **IINA plugin** that uses Safari cookies + Referer headers.

- Language: TypeScript, bundled with **Parcel**.
- Entry targets (see `package.json` → `targets`): `src/index.ts`, `src/global.ts`, `src/sidebar/shell.ts`, `src/sidebar/parse-core.ts`.
- Web UI lives in `pref.html` (preferences) and `sidebar/` (player/feed shell). Plugin manifest is `Info.json`.

## Build

```bash
npm run build
```

- Runs `parcel build` then `node --check` on the bundles.
- **Must run outside the sandbox** — invoke with `required_permissions: ["all"]`. Parcel's LMDB cache fails under the default sandbox.

## Tests

```bash
npm test
```

- Coverage is **limited**: only `parse-core` has real tests (`scripts/parse.test.mjs`); the rest is a `node --check` smoke check.
- Behavior-critical refactors need tests written **first** — do not assume existing tests will catch regressions.

## UI / Apple HIG

macOS Human Interface Guidelines apply to `pref.html` and everything in `sidebar/`.

- **Use the `hig-composer` skill** for any HIG work — do not audit from memory.
- "HIG compliant" means a **full checklist pass**, not partial fixes. Required categories:
  - System fonts; **rem-based** type scale.
  - Semantic / system colors; full **dark mode** support.
  - Contrast **≥ 4.5:1** for text.
  - Visible **focus rings**; proper `tabindex` / keyboard navigation.
  - Accessible **labels** on all controls.
  - Respect **reduced motion** (`prefers-reduced-motion`).
  - **Materials (HIG):** Liquid Glass for nav/controls only (`sidebar/css/materials.css`); standard translucent materials for content. Never flat opaque `Canvas`/`ButtonFace` panels in the normal path.
  - Spacing via `--sp-*` tokens in `sidebar/css/base.css` — no raw rem/px for layout gaps/padding (1px hairlines and fixed thumbnail dimensions excepted).
- Partial improvements are NOT compliance. Produce a pass/fail checklist; any FAIL = not done.

## File size (150 LOC)

Every source file (`.ts`, `.mjs`, `.css`, `.html`, `.sh` under `src/`, `sidebar/`, `scripts/`) must be **≤150 lines** (`wc -l`). Excludes `node_modules/`, `dist/`, `.parcel-cache/`.

When a module grows past the limit, split into a **directory + `index.ts` barrel** (e.g. `qualities/` with `parse.ts`, `cache.ts`, `list.ts`) so existing import paths like `./qualities` keep working. Top-level shims (`qualities.ts` → `export * from "./qualities"`) are OK for audit/grep probes. CSS: keep `sidebar/shell.css` as a thin `@import` entry; split sections into `sidebar/css/`.

Verify with: `find . -type f \( -name '*.ts' -o -name '*.mjs' -o -name '*.css' -o -name '*.html' -o -name '*.sh' \) ! -path './node_modules/*' ! -path './dist/*' ! -path './.parcel-cache/*' -exec sh -c 'test $(wc -l < "$1") -le 150 || echo FAIL "$1"' _ {} \;`

## Delivery

After making code changes, **rebuild and land on `main`**:

1. `npm run build` (outside sandbox) and `npm test` when relevant.
2. Commit on a branch, open a PR, merge to `main`, delete the branch.
3. Report the merged PR URL.

See `.cursor/rules/delivery-workflow.mdc` and `.cursor/rules/pr-auto-merge.mdc`. Skip only for read-only tasks or when the user says not to commit/merge.

## Conventions

- Match existing code style and structure; keep changes **minimal in scope**.
- In `pref.html`, **preserve `data-pref-key` bindings** — they wire controls to IINA preferences. Don't rename or drop them.
- Don't introduce build tooling or dependencies without cause.

## Orchestration Notes (lessons learned)

From a failed "100% HIG compliant" run:

- Absolute claims ("100%", "fully compliant", "production-ready") require **written acceptance criteria** and a completeness gate — fixing audit findings is not the same as 100%.
- **Invoke domain skills** (`hig-composer`) when the task matches; don't skip them.
- **QA against the user's stated bar** (full checklist pass/fail), not just diff safety.
- Deliver the **requested scope completely** before deferring other work; don't conflate partial delivery with success.
