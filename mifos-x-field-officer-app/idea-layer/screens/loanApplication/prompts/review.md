---
ui_yaml_sha: 4897c241fea3a6b89ad4d51f4fe34f6245aca4c20749a5485fcfba691869d518
design_md_hash: c1e7dbe50f7725a08e0369f4cb0659b8c1e56ac645d128a4c90c66b8618666ef
app_shell_hash: e5bb4b152dae5441268519a05591206fd7d2e32e4eecc0f7a88e13a71939c32d
design_read_hash: b8351b69fe65d3e807e7686d56aa6c004cbea4c5b2bf145c0c7ae38c6ea0aa95
content_hash: ae8c6ca7843f3a7bb73156582333f0b809194ee752d2e8c6ff6cc801901d7662

design_read_aesthetic: minimalist-ui
design_read_dials: {variance: 3, motion: 2, density: 6}
aesthetic_variant_override: null
archetype: input

feature: loanApplication
state: review
state_visibility: review

project_id: '7827654798820675169'
design_system_id: '9551377288795375599'

generated_by: stitch-prompt-build.ts v2.1.0
prompt_template_version: stitch-per-state-v3.1.0
craft_rules_version: v1.5.0
---

# loanApplication — review state

> Auto-generated from screens/loanApplication/ui.yaml @ SHA 42988b34dc5381ca
> Stitch DesignSystem: 9551377288795375599
> DO NOT redeclare colors / fonts / spacing — they live in DESIGN.md.

↓↓↓ MOCKUP PROMPT

> This screen has NO bottom navigation bar, no tabs, no drawer, no FAB. Its ONLY app chrome is the top app bar described in ## Shell. DO NOT invent any other chrome.
> Only elements that navigate or perform an action may look tappable (cursor, ripple, pressed state). DO NOT add tap affordances to decorative content — page titles, section headings, avatars, standalone icons, badges, and static labels are NOT interactive.
> The concrete figures below are REALISTIC SAMPLE (demo) data, not fixed values — render believable content of the same KIND and MAGNITUDE (currency amounts, counts, percentages, names, timestamps). Exact reproduction is NOT required; realism and consistency ARE. Never use lorem, generic numbered placeholders, or empty content.
> **EXCEPTION — RENDER VERBATIM, NEVER SUBSTITUTE.** The licence above does NOT apply to any of the following, which must appear EXACTLY as declared, character for character, or be omitted entirely: emergency / crisis / helpline numbers and shortcodes (e.g. 988, 741741) and the ORGANISATION NAMES attached to them · legal, consent, privacy and medical-disclaimer text · medication names and dosages · security codes, auth codes and account identifiers. For these, a plausible substitute is a FABRICATION, not realism: inventing or renaming a crisis line sends a person in danger to something that does not answer. If such a value is absent from the declared data, render the element EMPTY and leave it visibly unresolved — never fill the gap with an invented one.
> **NO INVENTED CLAIMS OR CONTENT.** Render only what the Composition, Layout, Shell and demo data below declare. Do NOT add: rankings or superlatives ("#1", "best", "most trusted"), guarantees or percentages ("100% fit", "zero fee", "on-time guarantee"), certifications, approvals or permits, awards, testimonials or ratings, copyright lines, years or legal entity names, navigation items, footer links, sections, badges or features not listed, and product, vehicle or brand model names not given. If space remains, leave it as calm whitespace; never fill it with invented copy.

## Archetype: input — the final REVIEW step of a loan-application wizard

This is the **last step** of a multi-step loan wizard. The officer has filled every step; this screen
is a **read-only summary they scroll and submit**. It is NOT a form — every value here was entered on
an earlier step. The screen is a **vertical stack of SUMMARY CARDS**, one per wizard step, and each
card is a **list of field → value rows**. THE ENTIRE POINT OF THIS DESIGN IS THAT EACH FIELD IS
CLEARLY SEPARATED FROM THE NEXT AND THE VALUE IS CLEARLY DISTINGUISHED FROM ITS LABEL — this screen
currently fails because rows blur together and labels look the same as values.

## Layout
- type: scrollable_column over cards, with a STICKY bottom action bar (Back + Submit) that stays pinned.
- padding: comfortable page gutter (gap.lg) on the sides; gap.md between cards.
- alignment: start.
- responsive: phone-first single column; at md: widen to a centered 720px column (never a fixed phone-width cap, never a phone column stranded in a wide canvas).

## Composition (top → bottom)
1. **wizard step chips** (horizontal, scrollable) — the last chip "Review" is the CURRENT (filled primary) chip; earlier chips ("Product", "Terms", "Garantia", "Schedule") show a done check. Decorative context only here.
2. **client identity row** — a tonal circle avatar with initials, the client name "Aryan Baglane" (titleMedium) and account number "000003255" (bodySmall, muted) beneath it.
3. **SUMMARY CARDS** — a vertical stack. Each card = a rounded `surfaceContainerLow` card with:
   - a **card header row**: the step title (titleMedium, bold, on-surface) on the left + an "Edit" text button (primary color) on the right.
   - below it, a **list of field rows**. Render the cards and rows from the sample data in "## Review sample data" below.
4. **sticky bottom bar** — "Back" (outlined button) on the left + "Submit" (filled primary button) on the right, pinned to the bottom edge over a surface scrim.

## THE FIELD ROW — the design that must be nailed (this is the whole task)
Every field row shows a **label** and its **value**. Design two clear row shapes and pick per value length:
- **Short value (fits on one line, roughly ≤ 28 chars):** a single row — label on the LEFT (bodyMedium, color on-surface-VARIANT, lighter/muted), value on the RIGHT, right-aligned (bodyMedium, **SemiBold**, color on-surface, darker/stronger). The weight + color contrast is what distinguishes value from label.
- **Long value (a bank name, a full sentence):** STACK — label on its own line (muted), then the value on the NEXT line using the FULL card width (bodyMedium, SemiBold, on-surface). A long value must NEVER be squeezed into a narrow right column where it wraps one word per line.
- **Separate every row from the next** with a full-width hairline divider (1dp, outline-variant color) OR clear vertical breathing room (gap.md) — so the eye can tell where one field ends and the next begins. This separation is the fix the screen needs.

## Review sample data (render these cards and rows VERBATIM in kind)
- **Product** card (Edit) — one row: "Product" → "Credito Solidario".
- **Details** card (Edit) — "Submitted On" → "20 Dec 2026"; "Disbursed Date" → "20 Dec 2026"; "Loan Purpose" → "Comprar Maquinaria"; "Loan Officer" → "Shivekar, Sahil"; "Link Savings Account" → "000000052".
- **Terms** card (Edit) — "Principal" → "MX$50,000.00"; "Repayments" → "12 Months"; "Interest" → "7% Declining Balance".
- **Credito Institucio Financiera** card (Edit) — "Institucion" → "Banco Azteca Sucursal Centro Historico" (LONG → stacks); "Monto" → "25000"; "Tasa De Interes" → "7"; "Inversion Del Negocio" → "Adquisicion de maquinarias y equipo" (LONG → stacks); "Como Beneficiara Este Apoyo A Su Negocio" → "El apoyo ayudara a comprar maquinaria nueva y contratar dos empleados" (LONG sentence → stacks full width); "Como Promociona Su Negocio" → "Redes sociales y volantes".
- **Garantia** card (Edit) — "Prendaria" → "10000"; "Hipotecaria" → "20000"; "Garantia Liquida" → "5000"; "Valor Garantia Hipotecaria" → "150000"; "Debidamente Formalizada" → "Si"; "Avaluo" → "Si".
- **Schedule** card (Edit) — "Total Repayment" → "MX$53,500.00"; "Installments" → "12".

## State-specific behavior
- Read-only review: nothing here is an input. Only the per-card "Edit" links and the bottom Back / Submit buttons are interactive.

## Components (vocabulary used in this prompt)
- button (filled, outlined, text)
- card (surfaceContainerLow summary card)
- divider (hairline row separator)
- header (top app bar + card header rows)
- step chips (wizard progress)

## Shell (app-shell resolved for this state)
- This screen shows NO bottom navigation, NO tabs and NO drawer.
- Top app bar: SHOWN, title "title", leading back icon button. Render it as the screen's header row above the composition.
- Render NO other app chrome.

## Tokens (design-tokens roles consumed)
- Colors: primary / secondary / surface / on-surface / on-surface-variant / error (M3 standard roles).
- Typography: body-large / title-large (M3 standard roles).
- Spacing: gap.sm / gap.md / gap.lg.
- ALL token references are by name from the uploaded design system — no hex literals, no inline size values.

## Self-Validation Checklist (MANDATORY)

Before returning the rendered mockup, verify ALL of these are true. If any fails, FIX the output and re-render.

- [ ] **Per-state shape:** the render shows ONLY this state ("review"). Do not blend multiple states into one mockup.
- [ ] **Realistic content:** every text label and data point is realistic, believable, and consistent with the ILLUSTRATIVE sample content above (this project's own domain). Figures may differ from the samples as long as they are realistic and of the same kind/magnitude — verbatim reproduction is NOT required. NO lorem, NO generic numbered placeholders, NO empty strings.
- [ ] **Token fidelity:** colors come from the uploaded design system (primary/secondary/surface/etc.) by name; spacing comes from declared scale tokens. No invented hex codes, no invented size literals.
- [ ] **Component vocabulary:** every component in the render maps to a named design-system component (Card, FAB, BottomBar, etc.) — no invented or off-system components.
- [ ] **Archetype honored:** the layout follows the "input" archetype skeleton — composition order top → bottom matches the Composition section.
- [ ] **App-shell parity:** if a bottom nav, top app bar, or FAB appears in the render, it matches the resolved shell from the app-shell config. Shell elements are either present-and-consistent OR absent — never partial.
- [ ] **Every affordance leads somewhere:** each button, link, tab and card that LOOKS interactive resolves to a real destination — a route in this project or a section on this page. Nothing is decorative-but-clickable, and nothing points at a page that does not exist.
- [ ] **No em-dashes:** copy you write contains NO em-dash character. Use a colon, a comma, or a full stop instead — including inside <title>, headings, and any separator between a page name and the brand name. Copy quoted in this prompt is reproduced VERBATIM, punctuation included; never reword declared text to satisfy this check.
- [ ] **One shape system:** corner radii come from at most THREE distinct values across the whole render. Do not mix many radii.
- [ ] **Responsive, phone-first (RULE-MOCKUP-RESPONSIVE-001):** design the compact phone layout first, then widen it — Tailwind md: (medium) turns it into two columns or list-detail as the screen spec's tablet layout describes, lg: (expanded) caps content width and adds columns. No fixed-width root and no phone-width max-w cap; a single stacked column at every width is a fail.

If any of these fail and the fix isn't clear → halt rendering and surface "Self-validation failed at: {checkpoint}."

Return ONLY when all 10 checkpoints pass.

↑↑↑ MOCKUP PROMPT
