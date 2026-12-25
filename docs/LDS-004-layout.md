# LDS-004 Responsive navigation and layouts

## Navigation decision (replaces previous show-by-default and three-mode proposals)
- Sidebar hidden by default for new visitors on all widths.
- Desktop with fine pointer: hover over menu trigger for 180ms to reveal floating overlay. Mouse exit closes after 250ms; moving into sidebar cancels closing.
- Menu trigger click/tap opens/closes sidebar, including touch and keyboard.
- Pin button makes sidebar persist and occupy 240px of layout width on viewport >=840 CSS px. Unpin returns to hidden/hover mode.
- Remember pin preference in localStorage; do not auto-pin on compact screens. A saved pin is restored when viewport expands.
- Escape, outside click and navigation selection close temporary overlays. Focus should be restored to trigger on dismissal; add focus trap for modal mobile drawer before production.
- Keep app header/brand visible when sidebar is hidden.

## Breakpoints
- <600px compact: single column, overlay navigation, no pin in layout.
- 600-839px tablet: adaptive grid, overlay navigation, no pin in layout.
- >=840px desktop: pinned sidebar permitted; otherwise overlay.
- Financial tables can scroll horizontally with headings and accessible labels. Avoid shrinking fonts to fit.
