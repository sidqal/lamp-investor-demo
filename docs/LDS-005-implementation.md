# LDS-005 Implementation rules
- React + TypeScript + Fluent UI React v9 + Griffel. No Tailwind required.
- `src/App.tsx` is a static investor concept reference, not a production component library.
- Extract AppShell, Sidebar, SecurityTable and financial components into packages before scaling to multiple products.
- UI components must support light/dark/system, responsive layouts, loading/empty/error, accessible focus and labels.
- No API keys, financial claims or backend calls in static demo.
- Production acceptance requires TypeScript build, keyboard/screen-reader checks, automated tests and cross-device visual review.
- Logo image is AI-generated; do not imply Microsoft endorsement.
