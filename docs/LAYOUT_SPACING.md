# LightOS spacing standard v2.1

Applies to Tao Reader, Audiobooks, Form and future tools. This is our application design standard, not an official SDK specification. SDK geometry was verified against the apps' SDK 0.2.3 sources. Use the installed SDK's `Float.gridUnitsAsDp()`; verify SDK APIs on each project before implementing.

## 1. Units and hierarchy

One grid unit (GU) = usable logical screen width / 27. At 1080 physical pixels it is 40 physical pixels; at 360 dp it is about 13.33 dp; in a 718 px screenshot it is about 26.59 px. Use GU for visual geometry; use dp for minimum interaction targets, strokes and platform requirements. Never confuse visible glyph gaps with modifier padding.

| Token | GU | At 360 dp | Use |
| --- | ---: | ---: | --- |
| zero | 0 | 0 | No redundant spacing |
| micro | 0.25 | 3.33 | Related text, label-to-value |
| small | 0.5 | 6.67 | Label-to-list, small icon/text gap |
| row | 0.75 | 10 | Standard list row padding per side |
| standard | 1 | 13.33 | Screen margin |
| section | 1.5 | 20 | Distinct content groups |
| large | 2 | 26.67 | Major visual separation; SDK outside scrollbar gutter |
| header | 3 | 40 | SDK native top bar |
| footer | 4 | 53.33 | SDK native bottom bar |

## 2. Acceptance criteria: rendered landing headers

These criteria apply to plain landing titles (Tao Te Ching, Audiobooks) and custom primary titles (Workouts, Schedule month). Preserve the approved typography; the Schedule month uses Subheading, not Heading.

- Horizontal text start: 1 GU from the usable left edge, tolerance 0.1 GU.
- Plain/large landing title visible top: target 1.25 GU from the usable top edge, tolerance 0.25 GU. Custom primary titles should align visually within that band; different font variants may require adjustment.
- Visible title-to-first-content gap: target 1.25 GU, tolerance 0.25 GU (1–1.5 GU; about 27–40 px at 718 px screenshot width). This applies whether the next content is a count, sort control, section label or agenda. Measure from the lowest visible title glyph (including descenders) to the highest visible glyph in the first primary content row. Ignore scrollbar, divider and icons for this text-gap measurement. In loading/error states prioritize legibility and recovery rather than forcing the same gap.
- For a title with an action, preserve vertical alignment of title and action. The action must not introduce a redundant outer inset. Do not add an extra blank header row.
- Visible metadata-to-first-list-item gap: 1.5–2 GU (about 40–53 px at 718 px). Measure from the lowest visible metadata/control glyph to the highest visible glyph of the first actual item. Include intrinsic line heights and first-item padding. Exclude intervening debug-only controls from production QA; measure their adjacent gaps separately in debug builds. For screens with no metadata, apply the title-to-first-content rule only.
- Within a primary metadata row, align labels and controls as a coherent row. Do not create a tall empty area by top-aligning a label within a forced 48 dp row.
- Popup gap from visible selector: 0.25–0.5 GU; anchor to the drawn label/icon group, not the full clickable container. Keep viewport clamping and above-trigger fallback.
- Compact sort and debug-only toolbars may use a natural-height row with a 2 GU minimum as a provisional exception to a 48 dp measured layout target. Retain SDK lightClickable, inspect actual hit behavior including adjacent rows, and obtain owner approval before merge. Do not claim a 48 dp hit area merely because Compose may expand small targets. Ordinary list/menu actions retain their existing minimums. If compact controls fail interaction QA, prefer accessibility and revisit the visual target.
- Do not treat passing source assertions as passing these visual acceptance criteria.

### Current implementation calibration (provisional until screenshot QA)

| Screen | Outer top | Title/header bottom | Control alignment |
| --- | ---: | ---: | --- |
| Tao Reader Library | 1 GU | 0.75 GU | Plain section label |
| Audiobooks Library | 1 GU | 0.25 GU | Centered count and sort, 2 GU minimum toolbar; popup anchored to label |
| Form Workouts | 0.5 GU | 0 GU | Centered 2 GU minimum sort/debug toolbars; 0.25 GU list inset |
| Form Schedule | 0.5 GU | 0 GU | Centered 2 GU minimum debug toolbar; 0.5 GU debug-only gap before agenda |

These are initial implementation values, not universal tokens. Adjust locally after actual rendering to satisfy the visual target; document the measured results. In Form, verify release content independently of debug fixture controls. Do not equate identical padding modifiers with identical visible gaps.

## 3. Screen geometry

| Element | Rule |
| --- | --- |
| Plain landing header | Natural SDK text height; 1 GU outer top as starting point |
| Native navigation header | SDK LightTopBar: 3 GU height, 1 GU internal sides, no outer top inset |
| Native header to content | 1 GU layout separation, counting existing component padding once |
| Custom primary header | 3 GU row when appropriate; calibrate outer insets to visual targets above |
| Non-scroll content | 1 GU horizontal margins |
| SDK outside scroll view | 1 GU start; SDK reserves 2 GU end; do not add another end gutter |
| LazyColumn without SDK scrollbar | 1 GU horizontal margins on both sides; preserve virtualization |
| Footer | SDK LightBottomBar geometry: 4 GU height; SDK multi-item internal sides 2 GU; retain native behavior |
| Fixed controls | Keep header/footer outside scrolling content; avoid clipping or overlaying list items |
| Screen bottom | 1 GU end-of-content breathing room where applicable; don't add it twice above a footer |

## 4. Content rhythm

| Relationship | Rule |
| --- | --- |
| Title/metadata/author/series text inside a group | 0.25 GU explicit gap; SDK line heights unchanged |
| Section label to following list/card | 0.5 GU starting padding, accounting for row/card padding; visible metadata-to-list gap 1.5–2 GU |
| Standard divided list row | 0.75 GU top and bottom; natural content height; preserve minimum touch height |
| Divided rows | No additional spacer; preserve divider stroke, align to content start |
| Independent sections | 1.5 GU total explicit separation; avoid doubled padding |
| Icon and its label | 0.5 GU default; align by visual center unless the established design uses a different alignment |
| Card internal padding | 1 GU starting point; consistent edges; do not add the screen margin again |
| Field label to value | 0.25 GU (SDK LightTextField convention) |
| Value to underline | Preserve SDK field geometry (0.5 GU in the current metadata editor) |
| First field below native header | One 1 GU inset total; field label may already provide it |
| Field-to-field | 1 GU starting separation, accounting for component-owned padding; preserve approved editor behavior |
| Popup/dialog | Prefer SDK component geometry; 1 GU inset and 0.75 GU row padding for new custom menus; preserve approved anchored menu dimensions and positioning |
| Empty/loading/error state | Use screen margins; preserve readable text, recovery actions and minimum targets; center empty state in available content region when appropriate |

## 5. Interaction and exceptions

Keep existing 48 dp minimum touch areas where applicable; use SDK-native hit behavior for native bars. The compact metadata toolbar exception in section 2 is provisional and must pass touch QA before merging. A 3 GU visible header is not a claim of a 48 dp measured hit target. Verify custom action targets on-device. Do not shrink text, use negative padding, overlap click areas, or change SDK restrictions to meet visual targets. Preserve typography, icon geometry, stroke weights, scrolling, playback, navigation, persistence, accessibility and approved specialized reading/agenda/control layouts. If these conflict with a visual target, document the exception and get owner approval rather than silently weakening the requirement.

## 6. QA protocol

1. Verify exact branch/commit, installed SDK revision and device resolution; build, lint and run tests.
2. Capture screenshots on the same emulator (LP3 reference 1080 x 1240, API 34) and theme. Use usable content width excluding window borders to calculate GU; normalize coordinates to GU.
3. Inspect actual visible top/title-to-content gaps against section 2, horizontal alignment, independent section rhythm, divider edges, scroll gutter and footer height. Record measured pixels, GU, target/tolerance and pass/fail. Use text bounding boxes (include descenders, exclude anti-aliased stray pixels, borders and icons). At 718 px width the title gap passes only within approximately 27–40 px; the metadata-to-first-item gap must be approximately 40–53 px. Measure both gaps and the selector-to-popup gap.
4. Inspect empty/populated/long-title, first/last item, loading/error and dark/light states where supported. For Form inspect with fixtures on/off and production content without the debug row; verify sort popup and sticky dates. For Tao inspect Continue Reading present/absent and Chapter 8 action. For Audiobooks inspect sort, progress/status and first editor field.
5. Tap header actions, sort selectors, rows and footer; verify no target overlaps, clipping, navigation or data regressions. Visual QA cannot establish interaction correctness.
6. Record actual results; pending or failing criteria must not be called a visual pass. Any exception to this standard requires explicit approval. Do not merge review changes without owner approval.

## 7. SDK references

- [LightGrid](https://github.com/lightphone/light-sdk/blob/8d3238c83a27b25ce20641e5fe3dc7006e96814e/sdk/ui/src/main/kotlin/com/thelightphone/sdk/ui/LightGrid.kt)
- [LightTopBar](https://github.com/lightphone/light-sdk/blob/8d3238c83a27b25ce20641e5fe3dc7006e96814e/sdk/ui/src/main/kotlin/com/thelightphone/sdk/ui/LightTopBar.kt)
- [LightBottomBar](https://github.com/lightphone/light-sdk/blob/8d3238c83a27b25ce20641e5fe3dc7006e96814e/sdk/ui/src/main/kotlin/com/thelightphone/sdk/ui/LightBottomBar.kt)
- [LightScrollView](https://github.com/lightphone/light-sdk/blob/8d3238c83a27b25ce20641e5fe3dc7006e96814e/sdk/ui/src/main/kotlin/com/thelightphone/sdk/ui/LightScrollView.kt)
- [LightTextField](https://github.com/lightphone/light-sdk/blob/8d3238c83a27b25ce20641e5fe3dc7006e96814e/sdk/ui/src/main/kotlin/com/thelightphone/sdk/ui/LightTextField.kt)
- [UI demo scrolling](https://github.com/lightphone/light-sdk/blob/8d3238c83a27b25ce20641e5fe3dc7006e96814e/examples/ui-demo/src/main/kotlin/com/thelightphone/uidemo/UiDemoScrollScreen.kt)
