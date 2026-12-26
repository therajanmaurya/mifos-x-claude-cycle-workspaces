---
ui_yaml_sha: 2b2d99adc938784970ae32f2b2f08771c85045c99cf82cb2b471d3f9ea621ecf
design_md_hash: 8956a537788d8afe5cfd9f3a8ee0f5e10e86341945da1d0897194ebe5533d00d
app_shell_hash: 24ff42f0d9673dc16e6e11d6c27390baca1773f87c689a0e79f9e0721e4adbcf
design_read_hash: d9b5b4771ca4079abdc431396928eba8a346f321fc671f42bc08c29912cd8ba6
content_hash: 96722b3db8c5922607a7bee83b1492c6f9c69a1d857e79624748c25b85ebd987

design_read_aesthetic: taste-default
design_read_dials: {variance: 8, motion: 6, density: 4}
aesthetic_variant_override: null
archetype: screen

feature: home
state: content
state_visibility: content

project_id: 'null'
design_system_id: 'null'

generated_by: stitch-prompt-build.ts v2.1.0
prompt_template_version: stitch-per-state-v3.1.0
craft_rules_version: v1.5.0
---

# home — content state

> Auto-generated from screens/home/ui.yaml @ SHA cb0e1ec1fbcdd84a
> Stitch DesignSystem: (design system not yet uploaded)
> DO NOT redeclare colors / fonts / spacing — they live in DESIGN.md.

↓↓↓ MOCKUP PROMPT

> DO NOT invent navigation, tabs, or screens beyond the declared app-shell (Home, Profile) plus the composition below. Every nav item you render MUST come from that list.
> Only elements that navigate or perform an action may look tappable (cursor, ripple, pressed state). DO NOT add tap affordances to decorative content — page titles, section headings, avatars, standalone icons, badges, and static labels are NOT interactive.
> The concrete figures below are REALISTIC SAMPLE (demo) data, not fixed values — render believable content of the same KIND and MAGNITUDE (currency amounts, counts, percentages, names, timestamps). Exact reproduction is NOT required; realism and consistency ARE. Never use lorem, generic numbered placeholders, or empty content.
> **EXCEPTION — RENDER VERBATIM, NEVER SUBSTITUTE.** The licence above does NOT apply to any of the following, which must appear EXACTLY as declared, character for character, or be omitted entirely: emergency / crisis / helpline numbers and shortcodes (e.g. 988, 741741) and the ORGANISATION NAMES attached to them · legal, consent, privacy and medical-disclaimer text · medication names and dosages · security codes, auth codes and account identifiers. For these, a plausible substitute is a FABRICATION, not realism: inventing or renaming a crisis line sends a person in danger to something that does not answer. If such a value is absent from the declared data, render the element EMPTY and leave it visibly unresolved — never fill the gap with an invented one.
> **NO INVENTED CLAIMS OR CONTENT.** Render only what the Composition, Layout, Shell and demo data below declare. Do NOT add: rankings or superlatives ("#1", "best", "most trusted"), guarantees or percentages ("100% fit", "zero fee", "on-time guarantee"), certifications, approvals or permits, awards, testimonials or ratings, copyright lines, years or legal entity names, navigation items, footer links, sections, badges or features not listed, and product, vehicle or brand model names not given. If space remains, leave it as calm whitespace; never fill it with invented copy.

## Archetype: screen

## Layout
- type: scrollable_column
- padding: default
- alignment: start
- responsive: any multi-column region MUST be mobile-first and collapse to a single column at narrow/phone widths — never a fixed multi-column grid with no single-column fallback.

## Composition (top → bottom)
1. **stack**
   - **hero_card** (#net_worth_card) — "net_worth_card"
      - **text** — content: "Net worth"
      - **amount_display** — label: "Net worth"
      - **text** — visible_when: conditional (netWorth.delta != null) — hide unless this state's demo data shows it
      - **hero_stat** — label: "Assets"
      - **hero_stat** — label: "Liabilities"
      - **hero_stat** — label: "Accounts"
      - **sparkline** — visible_when: conditional (netWorth.trend.size >= 2) — hide unless this state's demo data shows it
   - **hero_card** (#hero_snapshot) — "hero_snapshot"
      - **amount_display** — label: "Total outstanding"
      - **text**
      - **hero_stat** — label: "Monthly EMI"
      - **hero_stat** — label: "Loans"
   - **carousel** (#loans_carousel) — visible_when: conditional (state.loans is Content && loans.isNotEmpty()) — hide unless this state's demo data shows it, on_click: { action: navigate, target: loans }
   - **section_header** — "This week" (horizontal content rail)
   - **card** (#bills_quick_card) — "Upcoming Bills"
      - **text** — label: "Total due (next 7d)"
      - **list**
   - **card** (#rates_quick_card) — "Today's Rates"
      - **rate_row** — label: "Federal Funds"
      - **rate_row** — label: "30Y Mortgage"
   - **card** (#exchange_rate_card) — "USD Exchange"
      - **rate_pair_row**
   - **section_header** — "Tools" (horizontal content rail)
   - **grid** (#tools_grid) — description: "Each feature_row below claims 4 columns, so the tools read 1 per row on a phone, 2 per row on a medium window and 3 per row expanded. Gutter spacing.md; the dashboard's own horizontal padding is kept (grid horizontalPadding 0)."
   - **feature_row** (#tool_emi) — title: "EMI Calculator", subtitle: "Monthly payment for any loan", icon: "calculate", on_click: { action: navigate, target: emi-calculator }
   - **feature_row** (#tool_affordability) — title: "Affordability", subtitle: "How much can I borrow safely?", icon: "savings", on_click: { action: navigate, target: affordability }
   - **feature_row** (#tool_amortization) — title: "Amortization", subtitle: "Full payment schedule", icon: "trending_up", on_click: { action: navigate, target: amortization }
   - **feature_row** (#tool_compare) — title: "Compare Loans", subtitle: "Side-by-side total cost", icon: "compare", on_click: { action: navigate, target: loan-comparison }
   - **feature_row** (#tool_wizard) — title: "Loan Wizard", subtitle: "Step-by-step planner", icon: "tune", on_click: { action: navigate, target: loan-calc-wizard }
   - **feature_row** (#tool_currency) — title: "Currency Rates", subtitle: "Live exchange rates", icon: "currency_exchange", on_click: { action: navigate, target: currency-rates }
   - **feature_row** (#tool_history) — title: "Rate History", subtitle: "Historical FX charts", icon: "receipt_long", on_click: { action: navigate, target: rate-history }
   - **feature_row** (#tool_macro) — title: "Country Macro", subtitle: "GDP, CPI, unemployment", icon: "public", on_click: { action: navigate, target: country-macro }

## State-specific behavior
- Fully populated with the real demo content listed below.

## Content source manifest
- (no demo collections bound for this state)

## Components (vocabulary used in this prompt)
- amount_display
- card
- carousel
- feature_row
- grid
- hero_card
- hero_stat
- list
- rate_pair_row
- rate_row
- section_header
- sparkline
- stack
- text

## Presentation (how this state is surfaced — SCREEN_PRESENTATION_ARCHETYPES)
- Container: full_screen.
- Render this as a FULL-SCREEN page (its own route): it fills the screen, the top app bar in ## Shell is its only chrome. No scrim, no sheet, no dialog.

## Shell (app-shell resolved for this state)
- Home: navigates to home
- Profile: navigates to profile
- Top app bar: SHOWN, title "Money Toolkit", leading back arrow when not a top-level destination. Render it as the screen's header row above the composition.
- Render MUST keep nav/bar elements consistent with the list above — present or absent, never partial.

## Tokens (design-tokens roles consumed)
- Colors: primary / secondary / surface / on-surface / on-surface-variant / error (M3 standard roles).
- Typography: body-large / title-large (M3 standard roles).
- Spacing: gap.sm / gap.md / gap.lg.
- ALL token references are by name from the uploaded design system — no hex literals, no inline size values.

## Self-Validation Checklist (MANDATORY)

Before returning the rendered mockup, verify ALL of these are true. If any fails, FIX the output and re-render.

- [ ] **Per-state shape:** the render shows ONLY this state ("content"). Do not blend multiple states into one mockup.
- [ ] **Realistic content:** every text label and data point is realistic, believable, and consistent with the ILLUSTRATIVE sample content above (this project's own domain). Figures may differ from the samples as long as they are realistic and of the same kind/magnitude — verbatim reproduction is NOT required. NO lorem, NO generic numbered placeholders, NO empty strings.
- [ ] **Token fidelity:** colors come from the uploaded design system (primary/secondary/surface/etc.) by name; spacing comes from declared scale tokens. No invented hex codes, no invented size literals.
- [ ] **Component vocabulary:** every component in the render maps to a named design-system component (Card, FAB, BottomBar, etc.) — no invented or off-system components.
- [ ] **Archetype honored:** the layout follows the "screen" archetype skeleton — composition order top → bottom matches the Composition section.
- [ ] **App-shell parity:** if a bottom nav, top app bar, or FAB appears in the render, it matches the resolved shell from the app-shell config. Shell elements are either present-and-consistent OR absent — never partial.
- [ ] **Every affordance leads somewhere:** each button, link, tab and card that LOOKS interactive resolves to a real destination — a route in this project or a section on this page. Nothing is decorative-but-clickable, and nothing points at a page that does not exist.
- [ ] **No em-dashes:** copy you write contains NO em-dash character. Use a colon, a comma, or a full stop instead — including inside <title>, headings, and any separator between a page name and the brand name. Copy quoted in this prompt is reproduced VERBATIM, punctuation included; never reword declared text to satisfy this check.
- [ ] **One shape system:** corner radii come from at most THREE distinct values across the whole render. Do not mix many radii.
- [ ] **Responsive, phone-first (RULE-MOCKUP-RESPONSIVE-001):** design the compact phone layout first, then widen it — Tailwind md: (medium) turns it into two columns or list-detail as the screen spec's tablet layout describes, lg: (expanded) caps content width and adds columns. No fixed-width root and no phone-width max-w cap; a single stacked column at every width is a fail.

If any of these fail and the fix isn't clear → halt rendering and surface "Self-validation failed at: {checkpoint}."

Return ONLY when all 10 checkpoints pass.

↑↑↑ MOCKUP PROMPT
