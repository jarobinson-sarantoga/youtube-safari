# AGENTS.md

<!-- BEGIN SHARED ENGINEERING STANDARD -->
<!-- source-sha256: 9dc27cccce148754c29b3fc1012dc4fdbaf96a414c138520597c6935181ca83c -->
## Shared engineering standard: app scrolling and list loading

- **The page never scrolls.** The web document and desktop window use a viewport-bound app shell at every breakpoint. Header/navigation and persistent actions stay outside the scroll area; only the relevant named content panel scrolls. Give flex/grid scroll children a real size boundary (for example, `min-height: 0` and `overflow: auto`). Keep focus visible and all content reachable by keyboard, touch, screen reader and at zoom; don't clip content as a substitute for a proper scroll region. The specific constraint above is our policy; the references inform its implementation. Sources: [WCAG: reflow](https://www.w3.org/TR/WCAG22/#reflow), [CSS Overflow spec](https://www.w3.org/TR/css-overflow-3/#scrolling).
- **Infinite scroll, backed by cursors.** When a collection needs incremental loading, use an opaque continuation cursor or provider continuation token, with a stable ordering and unique tie-breaker. Load continuously near the end of the owning scroll panel. Do not use numbered pages, page-number parameters, offset pagination, or previous/next-page controls for new app interfaces or first-party list APIs. Small bounded lists need neither pagination nor a fake cursor. The specific constraint above is our policy; the references inform its implementation. Sources: [GraphQL Cursor Connections Specification](https://relay.dev/graphql/connections.htm), [WAI feed pattern](https://www.w3.org/WAI/ARIA/apg/patterns/feed/).
- **Handle real list states.** Deduplicate entries, guard duplicate requests, reset cursors when filters/sort change, preserve position when appending, and show loading, empty, retry and end states. A keyboard-accessible “Load more” or retry fallback may supplement automatic loading; it is not numbered pagination. Never label a client-side offset as a cursor. If a third-party source only supports offsets, isolate that constraint at the adapter and don't expose page controls; if stable continuation cannot be guaranteed, flag it before shipping. Sources: [WAI feed pattern](https://www.w3.org/WAI/ARIA/apg/patterns/feed/), [WCAG: status messages](https://www.w3.org/TR/WCAG22/#status-messages).
- **Verify behavior.** For touched list/shell flows, check desktop and narrow layouts (including mobile keyboard or browser zoom as relevant): document scroll remains zero, the correct panel scrolls, cursors append without duplicate rows or focus jumps, and terminal/error states work. Preserve repo-specific rules. Apply on new or touched flows; don't rewrite unrelated screens merely to migrate doctrine. Sources: [WCAG: reflow, keyboard and focus](https://www.w3.org/TR/WCAG22/#reflow), [WAI feed pattern](https://www.w3.org/WAI/ARIA/apg/patterns/feed/).


## Shared engineering standard: UI kit, assets, and motion

- **One UI monorepo.** The `ui-primitives` monorepo owns reusable UI/UX and interaction design for our apps. Use its published or pinned exports for all UI elements and its tokens for appearance and behavior. App repos compose kit exports and bind product data and behavior; do not create app-local substitutes or forks of kit components, ad hoc UI styling, or hard-code design values. This includes layout spacing, color, type, radii, elevation, z-order, breakpoints, icon sizes and stroke, animation timing, easing, and spring parameters. Domain data and platform behavior are not design tokens. The specific constraint above is our policy; the references inform its implementation. Sources: [Design Tokens Community Group: Resolver](https://www.designtokens.org/tr/2025.10/resolver/), [Radix Primitives overview](https://www.radix-ui.com/primitives/docs/overview/introduction).
- **Make missing pieces upstream.** If there is no appropriate component, variant, icon, token, or motion primitive, implement and verify it in `ui-primitives` first, then consume a pinned kit revision. Don’t ship a temporary app-local clone. Product views may compose kit primitives; shared behavior and styling stay in the kit, including platform-neutral adapters where needed. Sources: [Radix Primitives: composition](https://www.radix-ui.com/primitives/docs/guides/composition), [Design Tokens Community Group: Resolver](https://www.designtokens.org/tr/2025.10/resolver/).
- **Own the assets in source control.** Reusable icons, artwork and other UI assets belong in the kit’s versioned source/registry; product-specific brand and content assets belong in the appropriate app repo. Keep source assets and licensing/provenance as applicable. Do not rely on CDN-only assets, hotlinks, undocumented local files, untracked generated exports, or emoji substitutes for interface icons. The specific constraint above is our policy; the references inform its implementation. Sources: [SPDX file-level license and copyright guidance](https://spdx.github.io/spdx-spec/v2.3/file-information/), [Apple HIG: icons](https://developer.apple.com/design/human-interface-guidelines/icons).
- **Make interactions feel alive.** Put motion in the kit and use it for feedback and continuity: press/release response, selected-state indicators that follow the control, interruptible springs, and drag/sheet transitions that track the gesture. Take interaction and component inspiration from the Liquid Glass work, **not its materials**: do not copy the glass surface, translucency/refraction, or blur as a visual treatment. Use purposeful feedback rather than gratuitous loops; honor reduced motion, preserve focus, and keep interactions responsive. Sources: [Apple HIG: motion](https://developer.apple.com/design/human-interface-guidelines/motion), [WCAG: animation from interactions](https://www.w3.org/TR/WCAG22/#animation-from-interactions).
- **Verify real behavior, not preview pages.** Do not create or maintain showcase preview pages for this standard. Keep component tests and dedicated internal fixtures or targeted visual checks for normal/reduced-motion, web/desktop parity where relevant, keyboard/focus, and motion interruption. Fix kit issues upstream instead of adjusting consumers to match a preview. The specific constraint above is our policy; the references inform its implementation. Sources: [Playwright: test user-visible behavior](https://playwright.dev/docs/best-practices#test-user-visible-behavior), [Apple HIG: motion](https://developer.apple.com/design/human-interface-guidelines/motion).


## Shared engineering standard: interaction design

- **Content first, controls second.** Each task state has one visually dominant action. Group related actions; use spacing, type hierarchy, and alignment before borders, cards, badges, or extra color. Keep frequent and time-sensitive actions visible in stable places. Put genuinely secondary actions in a labeled menu or progressive disclosure, never the only path to essentials. Preserve hierarchy and reachability across narrow and wide layouts. Sources: [Apple WWDC: new design system](https://developer.apple.com/videos/play/wwdc2025/356/), [Apple HIG: toolbars](https://developer.apple.com/design/human-interface-guidelines/toolbars).
- **Icons and visuals first, including buttons.** Prefer a recognizable kit glyph, image, or diagram over prose when it communicates the same action, identity, status, or relationship. Apply this default to primary and secondary buttons, navigation, and contextual actions. For example, a play triangle can stand on its own in a launcher and a familiar arrow can represent Back. Pair the icon with the shortest clear visible label when the action is unfamiliar, ambiguous, easy to confuse, or high-stakes; use plain text when a visual would add work rather than clarity. Keep a consistent kit glyph family and avoid decorative duplication. Sources: [Apple HIG: interface icons](https://developer.apple.com/design/human-interface-guidelines/icons), [Apple HIG: buttons](https://developer.apple.com/design/human-interface-guidelines/buttons).
- **Remove visible copy, not meaning or discoverability.** Give every icon-only control a descriptive accessible name and a full kit-sized hit target independent of glyph size. Reveal a short hint on hover or focus where useful, but verify that the action can be understood and used on touch without hover or long-press. Expose state semantically, use more than color alone, and provide meaningful text alternatives for informative visuals. In review, test whether someone can predict what a new glyph does without being told; if not, add the shortest visible label or use a clearer glyph. Sources: [WAI button pattern](https://www.w3.org/WAI/ARIA/apg/patterns/button/), [WCAG: non-text content](https://www.w3.org/TR/WCAG22/#non-text-content), [WCAG: use of color](https://www.w3.org/TR/WCAG22/#use-of-color), [WCAG: target size](https://www.w3.org/TR/WCAG22/#target-size-minimum).
- **Transform at a stable anchor.** When the same control changes state, keep its target, focus, and slot stable. Prefer one-shot transitions on shared shapes for related glyphs (such as a chevron turning); crossfade unrelated shapes rather than warping them. If the available action changes (for example, Play to Pause), update the accessible name with that action and keep it operable through the transition. If a control disappears while focused, move focus to a logical visible destination. Don't communicate state by motion, icon fill, or color alone. Sources: [Apple HIG: SF Symbols](https://developer.apple.com/design/human-interface-guidelines/sf-symbols), [WAI button pattern](https://www.w3.org/WAI/ARIA/apg/patterns/button/).
- **Motion identifies cause and effect.** Give immediate press feedback, animate continuity from the initiating control, and keep gesture-following surfaces interruptible and reversible. Favor tokenized transform/opacity transitions, avoid frame-by-frame layout work unless profiled, and don't make users wait for ornamental animations. Reduced motion uses a stable or minimal transition while preserving immediate state feedback and equivalent controls. Borrow the clarity and responsiveness of native Apple and ChatGPT iPhone interactions, not Liquid Glass materials or brand assets. Sources: [Apple HIG: motion](https://developer.apple.com/design/human-interface-guidelines/motion), [web.dev: high-performance animations](https://web.dev/articles/animations-guide), [WCAG: animation from interactions](https://www.w3.org/TR/WCAG22/#animation-from-interactions).
- **Design behavior into the primitive.** Start with semantic HTML; standardize keyboard, focus, accessible names/states, overlays, and touch targets in the kit. Expose semantic variants and slots, and keep visual and motion values in kit tokens. Keep product data and policy outside reusable primitives. Compose existing primitives first, then add missing capabilities upstream rather than bypassing semantics or using a local lookalike. Sources: [Radix Primitives overview](https://www.radix-ui.com/primitives/docs/overview/introduction), [Design Tokens Community Group: Resolver](https://www.designtokens.org/tr/2025.10/resolver/), [WAI-ARIA patterns](https://www.w3.org/WAI/ARIA/apg/patterns/).
- **Review the sequence, not just the screenshot.** Verify a real task from first render through interaction and result. Check keyboard and touch, visible focus and return after overlays, narrow/wide layouts, dark/light where supported, reduced motion, rapid reversal/repeated input, and loading/empty/error when applicable. Use a short recording or trace when motion is the change; check for target jumps, lost input, and content reflow. Keep these tests in the kit/consumer test harness, not public preview pages. Sources: [Playwright: test user-visible behavior](https://playwright.dev/docs/best-practices#test-user-visible-behavior), [WCAG: focus not obscured](https://www.w3.org/TR/WCAG22/#focus-not-obscured-minimum).

## Shared engineering standard: layout, input, and state

- **Adapt the toolbar without moving the goalposts.** At narrower sizes, move low-priority commands to a labeled kit overflow menu in the same toolbar. Keep the main task action, back/dismiss, and active state visible and predictable. Do not hide an essential tap behind hover, long-press, or an undocumented swipe. Use ordinary buttons for simple groups; when using ARIA toolbar semantics, implement its documented arrow-key and focus behavior. Sources: [Apple HIG: toolbars](https://developer.apple.com/design/human-interface-guidelines/toolbars), [WAI toolbar pattern](https://www.w3.org/WAI/ARIA/apg/patterns/toolbar/), [WCAG: keyboard](https://www.w3.org/TR/WCAG22/#keyboard).
- **Protect touch and focus separately from visuals.** For new interactive kit controls, default coarse-pointer targets to at least 44 × 44 CSS px via a kit token. Use the WCAG 2.2 AA 24 × 24 CSS px minimum-or-spacing criterion and its exceptions on the web; the 44 px default is our stronger touch policy, not the AA requirement. Keep focus rings clear of sticky rails, safe-area padding, menus, and the software keyboard. Test on an actual touch device or representative emulator as well as with a keyboard. Sources: [WCAG: target size minimum](https://www.w3.org/TR/WCAG22/#target-size-minimum), [WCAG: target size enhanced](https://www.w3.org/TR/WCAG22/#target-size-enhanced), [WCAG: focus not obscured](https://www.w3.org/TR/WCAG22/#focus-not-obscured-minimum).
- **Make type carry hierarchy.** Use semantic kit type roles for titles, section headings, body, labels, and metadata; do not simulate semantic headings by size alone. Reserve expressive display type for headings or short accent text. Allow explanatory text and labels to grow or wrap rather than shrinking them or making tooltip-only truncation the default. Keep controls reachable at 200% text size and test reflow at a 320 CSS px equivalent, with any WCAG two-dimensional content exception limited to its own panel. Sources: [Apple HIG: typography](https://developer.apple.com/design/human-interface-guidelines/typography), [WCAG: resize text](https://www.w3.org/TR/WCAG22/#resize-text), [WCAG: reflow](https://www.w3.org/TR/WCAG22/#reflow).
- **Use the least disruptive surface.** Show contextual actions inline or in kit menus; use a modal sheet/dialog only when the current task must be interrupted or isolated. A modal has a visible close or cancel action, moves focus inside, contains keyboard focus, supports Escape, makes the background inert, and returns focus to its trigger or a logical visible successor. Essential actions must still work without dragging. Sources: [WAI modal dialog pattern](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/), [WCAG: dragging movements](https://www.w3.org/TR/WCAG22/#dragging-movements).
- **Keep useful content during async work.** Give immediate local pending feedback. Keep the layout and last confirmed content when safe, distinguish refreshing, stale/offline, and failed states, and place recovery by the affected control. Prevent duplicate submissions. Preserve user inputs on recoverable failures and announce material status changes without stealing focus or reading every intermediate update. Never show success until confirmed; if using optimistic UI for a reversible action, reconcile or revert visibly. Sources: [Apple HIG: feedback](https://developer.apple.com/design/human-interface-guidelines/feedback), [WCAG: status messages](https://www.w3.org/TR/WCAG22/#status-messages), [WCAG: error suggestion](https://www.w3.org/TR/WCAG22/#error-suggestion).
- **Measure responsiveness on real interactions.** For touched high-frequency flows, trace a representative tap, key press, and rapid repeat on a representative slower device. Prioritize feedback in the next available frame over decorative work. For instrumented web apps, target good INP (200 ms or less at the 75th percentile, segmented by mobile and desktop); use traces to diagnose regressions, not as a substitute for field INP. Sources: [web.dev: Interaction to Next Paint](https://web.dev/articles/inp).
- **Design every control as a state contract.** When relevant, define default, focus-visible, hover, pressed, selected/toggled, disabled, pending, and error states in the kit. Use the native control or matching semantic pattern so assistive tech gets the actual state; do not conflate transient press feedback with persisted selection. Fixed-label toggles expose on/off state; a changing action label instead describes what pressing now does. Keep labels, meaning, and input behavior consistent between web and desktop, with platform accommodations only where input or system APIs require them. Sources: [WAI button pattern](https://www.w3.org/WAI/ARIA/apg/patterns/button/), [WCAG: name, role, value](https://www.w3.org/TR/WCAG22/#name-role-value), [WCAG: consistent identification](https://www.w3.org/TR/WCAG22/#consistent-identification).
- **Keep drafts, place, and context unless the user chose to leave them.** Preserve in-progress input and selection when a toolbar collapses, a menu closes, or data refreshes. Returning from a detail view should restore focus to its entry point or the nearest surviving item and restore position in the owning panel. If an irreversible action or navigation would discard unsaved work, use the kit confirmation pattern, with explicit action wording and a safe way back. Sources: [WAI modal dialog pattern](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/), [WCAG: focus order](https://www.w3.org/TR/WCAG22/#focus-order), [WCAG: error prevention](https://www.w3.org/TR/WCAG22/#error-prevention-legal-financial-data).

## Shared engineering standard: rule references

- **Cite each instruction where it appears.** Every normative bullet in the canonical shared standard must end with a Sources clause containing at least one direct public HTTPS reference. Prefer primary standards, official documentation, or first-party research linked to the exact guideline. If a house rule goes beyond its evidence, label the difference as our policy and use the source for the underlying technique, not as purported authority for our chosen constraint. Record owner-only decisions and evidence in the canonical repo's private research notes when needed; never sync internal links, private context, or credentials. A bibliography elsewhere does not substitute for a per-rule link. Confirm the reference supports the text when adding or revising a rule; the sync check verifies structure, not source accuracy. Sources: [W3C Manual of Style: references](https://www.w3.org/guide/manual-of-style/#citation).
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
