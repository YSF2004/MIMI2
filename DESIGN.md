# Mimi landing page design system

## Direction

The landing page borrows the visual language of a neighborhood night-market board and its stamped order tickets. It uses bold, direct signage and a sequence of useful stops rather than a generic grid of feature cards. The first screen pairs Mimi’s meal-decision promise with a real meal image and a labeled app prototype.

## Color

| Token | Value | Role |
|---|---|---|
| Espresso | `#1F1511` | Main night-board field and high-contrast text |
| Cocoa | `#382A23` | Secondary dark panel |
| Cream | `#FFF4E6` | Text on dark fields and primary paper surface |
| Paper | `#FFFAF2` | Light route stop |
| Tomato | `#C8381F` | Primary action, route stop, and printed accent |
| Dark tomato | `#9F2B19` | Hover state for tomato actions |
| Yolk | `#F7B538` | Headline emphasis, status, and wayfinding |
| Basil | `#2B7340` | Pantry and ingredient feature surface |
| Line | `#CBB19B` | Fine rules on light surfaces |
| Muted | `#654F42` | Supporting copy on cream |

Use the saturated palette in broad, intentional fields. Keep body text on espresso/cream, espresso/yolk, or cream/basil combinations; reserve tomato and yolk on dark backgrounds for large type, action surfaces, or concise labels.

## Typography

- **Barlow Condensed** carries large headlines and meal names. Its compact, sign-like forms hold the page’s large scale.
- **DM Sans** carries body copy, navigation, and actions.
- **IBM Plex Mono** carries short status labels and wayfinding details, not body copy.
- System sans and condensed fallbacks keep the page readable if external font loading fails.
- The header and footer use the iOS app's custom vector wordmark: Fraunces-shaped letters, tomato dots, and a basil leaf.

## Composition and components

- The header pairs the exact iOS-app Mimi wordmark with three direct section links and a compact “iOS app” label.
- The hero uses a direct question, one concise explanation, an internal primary action, and a real meal image overlapped by an iPhone app mockup.
- The “How it works” route is a horizontal, snap-aligned three-stop sequence. Its tomato, paper, and basil stops vary in width and treatment; it is not a repeated icon-card grid.
- The ingredient-scan panel is a labeled concept preview. Copy says scanning is planned and not available in the current prototype.
- Browse and grocery-list screenshots demonstrate current product screens inside iPhone frames; captions label them as examples.
- The price section explains the U.S. region, source/date labeling, fallbacks, and estimate status. It does not show invented prices or imply live checkout data.
- The closing action returns visitors to meal ideas. There are no external project links, app-store download action, signup, or waitlist.

## Responsive behavior

- Above `900px`, the hero, scanning concept, browse screen, and price section use split compositions.
- At `900px` and below, the hero and feature sections stack; the route remains horizontally scrollable.
- At `560px` and below, type, spacing, and image frames shrink; the route becomes a touch-friendly single-panel rail, and the footer becomes a compact two-column layout.
- The page uses a skip link, semantic landmarks and headings, descriptive image text, visible keyboard focus, and reduced-motion handling.

## Motion

The iPhone screen rises into the hero, then the yolk ticket stamp settles onto the meal image. This one-time sequence ties the meal decision to the night-market direction. No content depends on motion; `prefers-reduced-motion` removes authored movement and smooth scrolling.

## Content truth

Use the user-confirmed broader meal-discovery direction. The public iOS source currently supports browsing meals, a manually maintained pantry, and U.S. regional price estimates. Treat ingredient scanning as planned, not as a working feature. Price copy must retain source/date context and the “estimate, not live quote” distinction. Do not invent testimonials, usage metrics, prices, or a launch date.
