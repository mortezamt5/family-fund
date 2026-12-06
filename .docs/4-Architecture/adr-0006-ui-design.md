# ADR 0006 — UI Design

**Status:** Proposed

## Decision

Use shadcn/ui with Tailwind CSS and shared design tokens. Set `lang="fa"` and `dir="rtl"` at the document root. Use logical spacing and alignment. Present dates with a Jalali picker and format amounts in Toman. Exchange date-only values separately from instants to avoid timezone shifts.

Use right-side navigation on desktop and bottom navigation for primary sections on mobile. Show dense lists as readable cards or prioritized columns on mobile. Provide touch-sized targets, visible focus, and loading, empty, and error states. Use a responsive web app with app-like navigation. Installation and offline support are outside version one.
