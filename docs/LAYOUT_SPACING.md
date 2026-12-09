# Shared LightOS layout spacing

Applies to Tao Reader, Audiobooks and Form. Use the installed SDK's `Float.gridUnitsAsDp()` (27 grid units across the screen); do not assume a fixed dp equivalent. These are app-level design conventions unless identified as SDK component geometry.

| Relationship | Grid units | Basis |
| --- | ---: | --- |
| Headerless landing screen top inset | 1 | Shared convention |
| Native navigation bar height / top inset | 3 / 0 | SDK bar geometry / convention |
| Native navigation bar to content | 1 | SDK examples |
| Screen content horizontal inset | 1 | SDK examples |
| Outside SDK scroll gutter | 2 | SDK geometry; no additional end inset |
| Large landing title to related metadata/control row | 0.25 | Shared convention |
| Related text elements | 0.25 | Shared convention |
| Standalone metadata/section label to list | 0.5 | Shared convention |
| Standard divided list row vertical padding | 0.75 each side | SDK examples |
| Additional gap between divided rows | 0 | Shared convention |
| Distinct content sections | 1.5 | Shared convention |
| Field label to input value | 0.25 | SDK LightTextField |
| Bottom navigation height | 4 | SDK bar geometry |

Apply spacing once, at the appropriate container or component. A metadata row or list item with its own padding and minimum touch height already contributes separation; do not blindly stack extra spacers. The values describe layout padding, not distances between visible glyphs. Preserve existing 48 dp minimum targets where applicable, SDK-native components, typography, divider strokes and approved specialized reading, playback, popup and calendar layouts. LazyColumn surfaces without an SDK scrollbar keep symmetrical 1 GU margins. A custom primary title with an associated sort row uses the compact landing-title gap; a navigation-style header without such metadata retains 1 GU.

For visual QA, inspect title-to-metadata spacing, row/divider alignment, long titles, scroll bounds, touch targets and header/footer geometry. Check the metadata editor's first label has only one 1 GU top inset. Do not treat source inspection as emulator validation.
