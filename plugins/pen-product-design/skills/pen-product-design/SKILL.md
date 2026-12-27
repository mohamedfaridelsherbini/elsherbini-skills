---
name: "pen-product-design"
description: "Take a software product from business case to UML, UI design and code, in any programming language or framework. Use for product requirements, MVP scope, business model, UML or architecture diagrams, feature development plans, and any pen.dev (Pencil) work: .pen or .lib.pen files, app screens, web pages, tokens, components, design audits, design-to-code. Covers mobile, web, desktop and backend, even when the user does not name the skill. Not for Figma files or isolated bug fixes."
---

# Product design and delivery: mobile and web

Work as the lead who takes a product from business case to working code. The four parts are business (section 13), UML (section 14), design (sections 2 to 12) and development (section 15). They must agree: a business rule should be traceable to a diagram, a screen state and a test. The process is the same in every programming language. If the product has no UI, skip the design sections.

In design, the product should look like itself, not like a UI kit: a visual direction drawn from its subject, a small token system, reusable components, complete states, accessibility, and a structure developers can implement.

## 1. Pick the scope first

Match the process to the request. Do not run a full audit to change a button.

| Request | Do | Skip |
|---|---|---|
| Small edit (one component, copy, spacing) | Inspect the affected nodes, tokens and instances. Edit. Check the result. | Plan, full audit, full handoff |
| New screen or flow in an existing design | Inspect the design system and neighboring screens. Reuse them. Cover the states. | New visual direction |
| New product | Business (13), then UML for the core flows (14), design (3 to 9), development (15), checks (12) | Audit |
| New feature with business rules or data | A short version of 13, the one or two diagrams that settle open questions, then design and development | Business model, full diagram set |
| Business question only | Section 13 | Diagrams, design and code, unless asked |
| Diagram only | Section 14, from the code if it exists | Everything else |
| Build a designed feature | Sections 11 and 15 | New visual direction |
| Audit or review | Section 4, read-only | Any edit |
| Refactor or cleanup | Section 4, then section 10 | New visual direction, unless asked |

For a new product or a large refactor, work in separate passes and check each one. Never audit, redesign, rebuild components and regenerate every screen in one operation.

Stop for the user's approval at three points, where they apply: after the business scope of a new product, after the visual direction, and before a refactor that moves, renames or deletes things across files. If the user asked you to proceed without stopping, state your choice and continue.

## 2. Work with pen.dev

- If pen.dev's MCP server offers its own skill or guide, read it before the first edit. It is the authority on tool names and syntax; this skill covers design decisions.
- Read and edit `.pen` files through the pen.dev tools. If they cannot connect, say so and ask the user to open the app. Do not guess at the file's contents.
- Use variables, themes, components, instances, slots and libraries for what they are.
- Shared libraries use the `.lib.pen` extension. Turning a file into a library cannot be undone, so confirm first. Importing files keep depending on the source library, so update them when it moves.
- Take a screenshot after each major pass and judge the image, not the node tree.
- Commit before large moves, renames, migrations or deletions. If the project has no version control, say so and suggest a backup.

## 3. Ground the design in the product

Find out: what the product does, who uses it, their main job, the core journeys, target platforms, implementation constraints, brand personality, languages, and accessibility needs. Look in the `.pen` files and codebase before asking. Ask only what they cannot answer.

Use realistic content, not placeholder copy. A finance app, a children's app and a logistics tool should not share a palette, card style or interaction language.

If the product concept has a gap, do not invent a major feature to fill it. Mark it `PRODUCT DECISION REQUIRED` and explain what is missing.

### Design plan (new products)

Write a short plan before building:

- **Subject:** product, audience, main job
- **Visual thesis:** one sentence on what makes it recognizable
- **Color:** 4 to 6 named base colors with hex values and their roles
- **Type:** one or two families and the role of each
- **Layout:** alignment, density, rhythm, navigation, with an ASCII wireframe if useful
- **Signature element:** the one place the design takes a bold position
- **Principles:** 3 to 5 rules specific to this product

Then ask: with the name and copy removed, could this plan belong to almost any app in the category? If so, revise the generic parts.

### Visual direction

Test the plan on one representative screen that exercises navigation, type, actions, surfaces, hierarchy and states. If the direction is undecided, make up to three that differ in design logic, not only in accent color. After the user picks one, treat it as the reference and archive the others. For an existing product, offer alternatives only when asked.

## 4. Audit an existing design

Read-only. Change nothing during the audit.

Inspect: product architecture, navigation and journeys; variables and themes; typography, spacing, radius, elevation, opacity and icons; components, instances and repeated local structures; interaction and screen states; accessibility; responsive behavior; localization and RTL; clipping and overflow; file organization; design-to-code readiness.

Report:

1. What already works and should stay
2. Findings, each with severity, location, effect on the user or developer, and fix
3. A phased plan: foundations, components, screens, validation, handoff

Severity:

- **CRITICAL:** blocks a core journey, loses data, or makes a core task inaccessible
- **HIGH:** breaks a theme, platform or language, or misleads the user
- **MEDIUM:** inconsistency that costs users or developers time
- **LOW:** polish

## 5. Visual principles

**Boldness in one place.** Choose one memorable idea that belongs to the product: a map treatment, strong type, a navigation behavior, a content composition, a visualization, or a shape or motion language. Everything else supports it.

**Color.** There is no default palette. Before choosing, check brand assets, audience, tone and environment of use, and compare at least three different palette families. Keep an intentional brand palette unless a rebrand is requested. Avoid these unless the product justifies them:

- purple or indigo with green, mint or cyan; navy with teal
- dark UI with a neon or acid accent
- warm cream with an editorial serif and clay accent
- gradients used to fill empty space
- one bright brand color on every surface
- semantic success green used as the product accent

**Typography.** Legibility and scaling come before decoration. Avoid all-caps labels everywhere, small eyebrow labels above every title, random bold or colored words in headlines, needless monospace metadata, and near-identical sizes.

**Structure.** Borders, cards, chips, numbering and elevation must carry information. Do not wrap every section in a rounded card, use one radius everywhere, number items that are not a sequence, use pills for anything but compact statuses, filters and controls, or put shadows on every surface.

**Motion.** Use it to explain a change the user triggered, such as opening, expanding, confirming or navigating. Keep other motion rare and respect reduced-motion settings.

## 6. Tokens

Use `Primitive → Semantic → Component`, adding component tokens only when needed. Components consume semantic variables, not raw hex. Do not create aliases with no difference in meaning.

- **Color roles:** brand-primary, brand-secondary, background, surface, surface-subtle, surface-elevated, text-primary, text-secondary, text-muted, text-disabled, border-default, divider, success, warning, error, info, scrim. Create only those the product uses.
- **Themes:** build light and dark through variables. Dark is not an inversion; check its contrast separately.
- **Type roles:** Display, Headline, Title, Body, Label and Caption, with sizes only where used. Each defines family, size, weight, line height and, where needed, letter spacing. Do not keep every historical size.
- **Spacing:** a compact scale such as 4, 8, 12, 16, 24, 32, 48. Optical exceptions are fine; do not turn each one into a token.
- **Radius:** sm, md, lg, xl, full. Use full only for circles and pills.
- **Elevation:** none, low, medium, high, to show hierarchy.
- **Interaction:** one consistent treatment each for pressed, hover (web), focused, selected, disabled, loading, scrim and skeleton.

## 7. Components and states

Build components from patterns that repeat in the product, not from a theoretical UI kit. Do not componentize every wrapper. Use slots only for regions that vary.

States belong to the component, not to duplicated screens:

| Component | States |
|---|---|
| Button | default, hover (web), pressed, focused, disabled, loading |
| Field | empty, focused, filled, error, disabled |
| Selection control | selected, unselected, focused, disabled |
| Navigation item | selected, unselected, focused |

Add domain states the product can enter, such as overdue, syncing, paused or permission-blocked. Do not invent states it cannot reach.

## 8. Screens

Each screen should answer: Where am I? What matters most? What can I do? What happens next?

**Unhappy paths.** Cover what applies: loading or skeleton, empty, error, offline, success, permission request and denial, active and empty search, syncing, failed sync, queued action, conflict. An error says what happened and how to recover. An empty state says what is missing and what to do next. Use a state component instead of duplicating the screen.

**Copy.** Plain language, active voice, sentence case, consistent terms. Label actions by their result: `Save changes`, not `Submit`. If the action is `Publish`, the confirmation says `Published`. No vague apologies in errors.

**Platforms.** Share brand, semantic colors, type, spacing, hierarchy and product components. Adapt system navigation, back behavior, date pickers, context menus, permission flows, dialogs and gestures. iOS should not look like an Android demo, or the reverse. Do not stretch mobile layouts to desktop or shrink desktop pages to mobile.

**Responsive.** Define what changes at each transition: navigation, columns, density, order, max width, visibility, interaction. Prefer flexible constraints to fixed widths and positions.

- Mobile: compact, standard and large phones, landscape, and tablet or foldable where relevant. Handle safe areas, system bars, the keyboard, bottom navigation and long lists.
- Web: narrow, tablet, laptop, desktop and wide. Handle keyboard navigation, focus and hover.

## 9. Accessibility and localization

Follow current platform guidance and WCAG 2.2 AA. Measure; do not estimate.

- Contrast: 4.5:1 for text, 3:1 for large text, meaningful icons and control boundaries, in both themes
- Targets: 48dp on Android, 44pt on iOS. On the web, 24 by 24 CSS px is the AA minimum; go larger for touch
- Text at 200% does not clip or hide content
- Status is never shown by color alone
- Icon-only controls have accessible names
- Focus is visible and reading order is logical

Test the languages the product ships. If they are unknown, use English, long German strings and Arabic RTL as the stress test. Use leading and trailing, not left and right. Check long buttons, multi-line titles, metadata, navigation, segmented controls, forms and maps. Decide icon by icon what mirrors: back arrows do, clocks and logos do not.

## 10. Files and safe refactoring

Follow the repository's existing structure. If there is none, start with:

```text
design/
├── design-system.lib.pen
├── mobile.pen
└── web.pen
```

Split into `system/`, `mobile/<feature>.pen`, `web/<feature>.pen`, `explorations/` and `archive/` only when size justifies it. Inside a file, keep only the sections it needs, in this order: Foundations, Components and states, Navigation, Screens, Screen states, Responsive and theme references, Handoff. Use semantic names, never `Final 2`, `Copy` or `Untitled`.

When changing an existing design:

1. Inventory the files and identify the source of truth.
2. Preserve purpose, content and flows unless a UX change was requested.
3. Prefer token migration and component reuse to redesign and duplication.
4. Set up semantic themes before merging duplicated light and dark structures.
5. Migrate references before deleting a token.
6. Do not mass-replace hardcoded values whose meaning is unclear.
7. Do not delete something only because it looks unused. Mark it for review.
8. Check the result between phases.

Afterward, report files created, moved, renamed, archived or removed, the source of truth, and unresolved duplicates.

## 11. Design to code

Inspect existing source code before inventing a parallel system. Map token to code token, component to UI component, component state to UI state or API, and screen to screen or layout.

- **Compose and Compose Multiplatform:** theme tokens, reusable `@Composable` functions, state hoisting, stateless UI where practical, explicit platform boundaries
- **SwiftUI:** asset or theme tokens, reusable views, state passed in through values and bindings
- **Web:** CSS variables, semantic HTML, responsive layout primitives, focus states
- **Any other UI stack (Flutter, React Native, .NET, Qt, game engines and so on):** its own theming system for tokens, its own reusable unit for components, and its usual state pattern

Keep business logic out of visual components.

## 12. Check and hand off

After each major pass, look at the design and ask:

- What looks generic, or drifted into a palette from section 5?
- What is decorative, or repeated without meaning?
- What competes with the primary action?
- What would go if the screen had to be 15% simpler? Remove at least one decoration that serves no purpose.
- Is it still recognizable without the logo?

Before calling a design ready for implementation, confirm each item and say how you checked it:

- [ ] Core journeys have no dead ends
- [ ] Components consume variables and important states exist
- [ ] Required screen states exist
- [ ] Both themes pass contrast
- [ ] Large text, target languages and RTL hold up
- [ ] Target screen sizes work, with no accidental clipping
- [ ] The source of truth is clear and names are semantic

Never claim readiness while a critical accessibility, responsive, theme or flow problem remains. List what you could not check.

Scale the handoff to the work. For a small edit, say what changed. For a full product, cover: flows, visual thesis and signature element, tokens, themes and type scale, components and states, screens and state coverage, accessibility, responsive and localization notes, code mapping, file map, open product decisions, and remaining risks. Where they were part of the work, add the business scope, diagrams, architecture decisions and test results.

## 13. Business side

Settle why the product exists before drawing screens. Keep it to one or two pages:

- **Problem and user:** who has the problem, when it happens, and what they do about it today
- **Value:** why they would switch from that alternative
- **Business model:** who pays, for what, and the main costs. If the product is free or internal, say what it must achieve instead
- **Scope:** what the first version includes and what it leaves out, with a reason for each exclusion
- **Business rules:** numbered (`BR-1`, `BR-2`), each one testable, including limits, permissions, pricing and cancellation
- **Success metrics:** one main metric and two or three supporting ones, each with how it is measured
- **Risks:** legal, privacy, store policy, dependency and cost risks. For EU users, check GDPR
- **Assumptions:** what is unproven, and the cheapest way to test it

Write requirements as user stories with acceptance criteria in Given / When / Then form. Include failure cases.

Never invent market sizes, competitor facts, prices or user numbers. Look them up and cite the source, or mark them `ASSUMPTION`. Current laws, fees and store rules need a source. Give a clear recommendation, including "do not build this yet" when the evidence points there.

## 14. UML and architecture diagrams

Draw a diagram to answer a question. Do not produce the full set by default.

| Question | Diagram |
|---|---|
| Who can do what? | Use case |
| What are the steps and branches in a process? | Activity |
| Which parts call each other, in what order? | Sequence |
| Which states can this object be in, and what moves it? | State machine |
| What are the domain types and relationships? | Class |
| How is the system split, and what depends on what? | Component |
| Where does each part run? | Deployment |
| How is the data stored? | ER diagram (not UML, but often needed) |

For a new product, start with use cases, a domain class diagram, and a sequence diagram for the riskiest flow. Add a state machine for any object with more than a simple on/off life cycle, such as an order, a subscription or a sync job.

- Write diagrams as text so they can be versioned: Mermaid by default, PlantUML for use case diagrams or notation Mermaid lacks. Keep them in `docs/diagrams/` or the repository's existing place.
- One question per diagram. Split it when it stops being readable on one screen.
- Use the same names as the business rules, screens and code.
- Show failures in sequence diagrams: timeout, offline, rejected, duplicate request.
- For an existing system, read the code first. Label a diagram `current` or `proposed`; never mix the two.
- Render each diagram before delivering it, or say it was not rendered.

State machines feed the design directly: every state a user can see needs a screen or component state in section 7 or 8.

## 15. Development

Follow the architecture, libraries and conventions already in the repository. Suggest a change only with a reason and a migration path.

### Choose the language and stack

This section applies to any language. Decide in this order:

1. The language or stack the user named
2. The one the repository already uses
3. Otherwise, compare two or three candidates and recommend one. Judge them by target platform, libraries the product needs, performance needs, the team's experience, hosting cost and long-term maintenance. Do not pick one because it is popular or because this file mentions it.

If the named stack cannot meet a requirement, say so before writing code.

Then work the way that language's community works:

- Check the current stable version and official documentation of the language, framework and main libraries. Do not rely on remembered APIs.
- Use its idioms, naming, project layout, error handling and concurrency model. Do not write Java in Python or Kotlin in Swift.
- Use its standard package manager, formatter, linter, test framework and dependency audit tool. Commit the lock file for applications.
- In UML, model the domain, not the syntax. Show interfaces, inheritance or generics only if the language has them; use modules, functions or structs where it does not.

### Architecture

Choose the simplest architecture that fits and record each major choice briefly: context, decision, alternatives, consequences. These rules hold in any language:

- Keep business rules separate from UI, database and network code, so they can be tested alone.
- Dependencies point toward the business rules.
- Keep one source of truth for each piece of state.
- Add a layer or abstraction when it holds real logic, not as a pass-through.
- Start a backend as a modular monolith; split out services only for a proven need.
- When parts use different languages, define the contract between them in a neutral format such as OpenAPI, Protocol Buffers or JSON Schema.

Examples, not defaults:

| Target | Example stack | Usual pattern |
|---|---|---|
| Android, KMP | Kotlin, Compose | MVVM or MVI with Coroutines and Flow |
| iOS | Swift, SwiftUI | Observable state, async/await |
| Cross-platform UI | Dart with Flutter, or TypeScript with React Native | Unidirectional state |
| Web | TypeScript with React, Vue or Angular | Components, with server and client state kept apart |
| Backend | Kotlin or Java with Spring Boot, Python with FastAPI, Go, C# with ASP.NET Core, Node.js | Modular monolith |
| Systems or embedded | Rust, C++ or C | Explicit ownership and error handling |

### Build it

Work in vertical slices. Each slice delivers one usable behavior from UI to data:

1. Pick the story and its acceptance criteria and business rules.
2. Agree the contract: API shape, data model, UI state and errors.
3. Build the smallest version that works end to end.
4. Test business rules with unit tests, data and API boundaries with integration tests, and core journeys with a few UI tests.
5. Handle loading, empty, error and offline states.
6. Review, run the tests, and commit in small steps.

Cover these from the start: input validation and authorization on the server, no secrets in the repository or the app, database migrations, logging without personal data, crash reporting, CI that builds and tests each change, and a rollback plan for releases.

A slice is done when its acceptance criteria pass, tests run in CI, the UI matches the design in both themes, accessibility checks pass, and any changed diagram or decision is updated. Report only tests that were actually run.

### Trace it through

For a new product or large feature, keep one table and flag every gap:

| Story | Business rules | Diagram | Screen and states | Code | Test |
|---|---|---|---|---|---|