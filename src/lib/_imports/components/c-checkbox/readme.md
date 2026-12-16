Native checkboxes with custom appearance. Uses only CSS (`appearance: none` and `:checked` / `:indeterminate` / `:focus-visible`).

Load `dist/components/c-checkbox.css` after `core-styles.base.css` (or any bundle that provides global design tokens).

Visuals align with Core-Portal `checkbox.tsx` and `_common/Checkbox` tokens (1rem box, 4px radius, accent fill when checked).

Indeterminate state is styled in CSS but must be set on the node with script or server markup that sets the property (there is no HTML attribute for it).

Local ad-hoc demo: open `c-checkbox.demo.html` in this folder (serve the worktree root with a static server so `dist/` resolves).