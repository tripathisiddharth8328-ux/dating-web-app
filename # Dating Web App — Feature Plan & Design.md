# Dating Web App — Feature Plan & Design Specification

## Product goal
Plan a responsive dating-app prototype built with HTML, CSS, JavaScript, and Bootstrap. It supports profile creation and discovery, with data stored only in the current browser using `localStorage`. This is a single-device prototype, not a production service.

## MVP features
- **Onboarding:** Explain that data remains in this browser, is not synced or backed up, and may be visible to others using the same browser profile.
- **Profile setup and editing:** Display name, age (18+), short bio, interests, and optional photo, with validation and preview.
- **Discover:** Browse fictional sample profiles in responsive cards, view details, Like or Pass, and use basic filters.
- **Likes and matches:** Persist actions and show mutual likes in a Matches view. Clearly identify seeded profiles as fictional demo content.
- **Profile and settings:** Edit profile, export app data as JSON, reset demo data, and permanently delete saved data with confirmation.
- **Optional demo chat:** If included, state clearly that messages remain local and are not sent to another person.

## Screens and navigation
1. **Discover** — profile cards, filters, Like/Pass controls, and empty state.
2. **Likes** — saved interest actions.
3. **Matches** — mutual matches and optional local-only demo chat.
4. **My Profile** — profile preview and editor.
5. **Settings** — privacy explanation, export, reset, and delete controls.

## Visual design
- Warm, welcoming editorial style: soft cream background, deep berry/plum primary color, muted sage accent, and readable high-contrast text.
- Use Bootstrap grid, forms, buttons, cards, and modals; add custom CSS for typography, spacing, and distinct branding.
- Mobile-first layout: bottom navigation on narrow screens and top navigation on wider screens. Keep profile details and Like/Pass actions easy to reach.
- Include visible keyboard focus, descriptive form labels, meaningful image alt text, reduced-motion support, and action feedback announced with `aria-live`.

## Technical specification
- Semantic HTML, Bootstrap, custom CSS, and plain JavaScript organized into small modules or clear sections.
- Keep a versioned state object, for example `{ version, profile, preferences, profiles, likes, matches }`.
- Centralize `localStorage` access in an adapter. Handle missing, malformed, outdated, unavailable, or full storage gracefully. Seed demo content only when appropriate; never overwrite an existing profile on startup.
- Render user-provided strings with safe DOM APIs such as `textContent`; do not interpolate them into `innerHTML`.
- Restrict profile images by file type and size; provide a placeholder. Explain that browser storage is not encrypted or secure.
- Store only data needed for the prototype. Do not collect precise location, contact information, or other sensitive personal data.

## Acceptance criteria
- Profile creation requires age 18+ and persists across refreshes.
- Like/Pass actions and match state update consistently and persist.
- Empty states and storage errors do not break the app.
- Export downloads readable JSON; delete/reset removes app data only after confirmation.
- Main flows work with a keyboard, at mobile widths, and at 200% zoom; user-entered content is rendered safely.

## Delivery sequence
1. Build the responsive Bootstrap shell, navigation, and design tokens.
2. Add the privacy notice, versioned storage adapter, and fictional seed profiles.
3. Implement the profile form, validation, and persistence.
4. Add discovery, filters, likes, and match logic.
5. Add settings/export/delete, then test accessibility, storage failure cases, and responsive layouts.

## Out of scope
Real accounts, server synchronization, real-time messaging, payments, location tracking, identity verification, and moderation systems. `localStorage` is unsuitable for sensitive production dating data or multi-user functionality.