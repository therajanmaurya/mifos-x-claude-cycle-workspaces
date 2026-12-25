---
ui_yaml_sha: 6e75e6a01b0dbdaa594e923e874b0ac710e3f734c769dc43c936f381b48a876d
design_md_hash: 8956a537788d8afe5cfd9f3a8ee0f5e10e86341945da1d0897194ebe5533d00d
app_shell_hash: 3da54e0860916ffd5c5c54b4d58c186e8a1d28796c1569f2ede0effe3d2fc35d
design_read_hash: d9b5b4771ca4079abdc431396928eba8a346f321fc671f42bc08c29912cd8ba6
content_hash: c0a5ece32381be1edc11a276cd47ec2d0093a1456c634a2ee6e8566af4c991cb

design_read_aesthetic: taste-default
design_read_dials: {variance: 8, motion: 6, density: 4}
aesthetic_variant_override: null
archetype: input

feature: loans
state: loan-addedit.content
state_visibility: loan-addedit.content

project_id: 'null'
design_system_id: 'null'

generated_by: stitch-prompt-build.ts v2.1.0
prompt_template_version: stitch-per-state-v3.1.0
craft_rules_version: v1.5.0
---

# loans — loan-addedit.content state

> Auto-generated from screens/loans/ui.yaml @ SHA 945eaafe7198de4f
> Stitch DesignSystem: (design system not yet uploaded)
> DO NOT redeclare colors / fonts / spacing — they live in DESIGN.md.

↓↓↓ MOCKUP PROMPT

> DO NOT invent navigation, tabs, or screens beyond the declared app-shell (Home, Profile) plus the composition below. Every nav item you render MUST come from that list.
> Only elements that navigate or perform an action may look tappable (cursor, ripple, pressed state). DO NOT add tap affordances to decorative content — page titles, section headings, avatars, standalone icons, badges, and static labels are NOT interactive.
> The concrete figures below are REALISTIC SAMPLE (demo) data, not fixed values — render believable content of the same KIND and MAGNITUDE (currency amounts, counts, percentages, names, timestamps). Exact reproduction is NOT required; realism and consistency ARE. Never use lorem, generic numbered placeholders, or empty content.
> **EXCEPTION — RENDER VERBATIM, NEVER SUBSTITUTE.** The licence above does NOT apply to any of the following, which must appear EXACTLY as declared, character for character, or be omitted entirely: emergency / crisis / helpline numbers and shortcodes (e.g. 988, 741741) and the ORGANISATION NAMES attached to them · legal, consent, privacy and medical-disclaimer text · medication names and dosages · security codes, auth codes and account identifiers. For these, a plausible substitute is a FABRICATION, not realism: inventing or renaming a crisis line sends a person in danger to something that does not answer. If such a value is absent from the declared data, render the element EMPTY and leave it visibly unresolved — never fill the gap with an invented one.
> **NO INVENTED CLAIMS OR CONTENT.** Render only what the Composition, Layout, Shell and demo data below declare. Do NOT add: rankings or superlatives ("#1", "best", "most trusted"), guarantees or percentages ("100% fit", "zero fee", "on-time guarantee"), certifications, approvals or permits, awards, testimonials or ratings, copyright lines, years or legal entity names, navigation items, footer links, sections, badges or features not listed, and product, vehicle or brand model names not given. If space remains, leave it as calm whitespace; never fill it with invented copy.

## Archetype: input

## Layout
- type: scrollable_column
- padding: default
- alignment: start
- responsive: any multi-column region MUST be mobile-first and collapse to a single column at narrow/phone widths — never a fixed multi-column grid with no single-column fallback.

## Composition (top → bottom)
1. **banner** (#form_draft_banner) — "form_draft_banner"
   - **button** (#form_draft_resume_button) — label: "Resume", on_click: { action: resume_saved_form }
   - **text_button** (#form_draft_discard_button) — label: "Discard", on_click: { action: discard_saved_form }
2. **text_field** (#name_field) — label: "Loan name"
3. **dropdown** (#kind_dropdown) — label: "Kind", items: [Personal, Mortgage, Auto, Student, Business, Other] (render EXACTLY these, in this order — do not rename, add, or drop any)
4. **decimal_field** (#principal_field) — label: "Original principal"
5. **decimal_field** (#principal_remaining_field) — label: "Principal remaining"
6. **decimal_field** (#annual_rate_field) — label: "Annual interest rate (%)"
7. **number_field** (#tenure_field) — label: "Tenure (months)"
8. **number_field** (#months_remaining_field) — label: "Months remaining"
9. **date_field** (#next_due_date_field) — label: "Next due date (YYYY-MM-DD)"
10. **decimal_field** (#total_paid_field) — label: "Total paid to date"
11. **hero_card** (#computed_preview) — description: "Read-only live preview: previewMonthlyEmi (computeMonthlyEmi) + 'Total interest: '."
12. **button** (#submit_button) — on_click: { action: submit }
13. **button** (#retry_button) — label: "Retry", visible_when: conditional (submit is Failed) — hide unless this state's demo data shows it
14. **button** (#dismiss_button) — label: "Dismiss", visible_when: conditional (submit is Failed) — hide unless this state's demo data shows it

## State-specific behavior
- Fully populated with the real demo content listed below.

## Content source manifest
- consumes: render these EXACT figures, invent none
- collection = loans
- dto = Loan
- table = banking_loans

## Components (vocabulary used in this prompt)
- banner
- button
- date_field
- decimal_field
- dropdown
- hero_card
- number_field
- text_button
- text_field

## Presentation (how this state is surfaced — SCREEN_PRESENTATION_ARCHETYPES)
- Container: full_screen.
- Render this as a FULL-SCREEN page (its own route): it fills the screen, the top app bar in ## Shell is its only chrome. No scrim, no sheet, no dialog.

## Shell (app-shell resolved for this state)
- Home: navigates to home
- Profile: navigates to profile
- Top app bar: SHOWN, leading back arrow when not a top-level destination. Render it as the screen's header row above the composition.
- Render MUST keep nav/bar elements consistent with the list above — present or absent, never partial.

## Tokens (design-tokens roles consumed)
- Colors: primary / secondary / surface / on-surface / on-surface-variant / error (M3 standard roles).
- Typography: body-large / title-large (M3 standard roles).
- Spacing: gap.sm / gap.md / gap.lg.
- ALL token references are by name from the uploaded design system — no hex literals, no inline size values.

## Self-Validation Checklist (MANDATORY)

Before returning the rendered mockup, verify ALL of these are true. If any fails, FIX the output and re-render.

- [ ] **Per-state shape:** render ONLY the "loan-addedit.content" state. Do not blend states.
- [ ] **Realistic content:** every label and figure realistic and of the same kind and magnitude as the samples; exact values may differ. No lorem, no numbered placeholders, no empty strings.
- [ ] **Token fidelity:** colors and spacing by design-system name. No invented hex, no invented size literals.
- [ ] **Component vocabulary:** every component maps to a named design-system component. Nothing off-system.
- [ ] **Archetype honored:** layout follows the "input" skeleton; composition order top to bottom.
- [ ] **App-shell parity:** nav / app bar / FAB match the resolved shell exactly, or are absent. Never partial.
- [ ] **Every affordance leads somewhere:** anything that looks interactive resolves to a real destination. Nothing decorative-but-clickable.
- [ ] **No em-dashes:** zero em-dash characters in copy you write, <title> included. Use a colon, comma or full stop. Quoted copy from this prompt is reproduced verbatim, punctuation included.
- [ ] **One shape system:** at most THREE distinct corner radii.
- [ ] **Responsive, phone-first (RULE-MOCKUP-RESPONSIVE-001):** compact is single-column; Tailwind md: gives a two-column / list-detail medium layout and lg: a capped multi-column expanded layout. No fixed-width root, no phone-width max-w cap.

If any of these fail and the fix isn't clear → halt rendering and surface "Self-validation failed at: {checkpoint}."

Return ONLY when all 10 checkpoints pass.

↑↑↑ MOCKUP PROMPT
