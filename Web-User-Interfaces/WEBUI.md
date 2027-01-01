# Web User Interface (Web UI) Guidelines for CloudBSD Applications

This document provides guidelines for developing modern, secure, and accessible Web UIs for CloudBSD applications.

## 0. Role of the Web UI

The web UI is the **view**. It presents state and passes messages to a backend controller. It does not contain domain logic, secrets, or direct access to databases, queues, or LLM providers. See [MVC and Isolation](../Architecture/MVC.md). Backends are not publicly reachable unless you are deliberately exposing an API.

## 1. Frontend Standards

### Framework
- **Angular**: The primary frontend framework for CloudBSD web user interfaces (the view). React is not the standard. The backend stays Go or another allowed systems language; see `Languages/LANGUAGES.md`.
- **TypeScript**: The programming language for that frontend. Do not ship a new CloudBSD web UI in plain JavaScript when Angular/TypeScript can be used.
- **Styling**: **Tailwind CSS** is required for layout, spacing, and breakpoints so every UI is desktop and mobile friendly. Do not ship a desktop-only layout with no small-screen treatment. Component styles may add what Tailwind cannot, but breakpoints and page chrome go through Tailwind.
- **Design and prototyping artifacts**: UI wireframes, mockups, and screens are **SVG**, kept in-repo as `.svg` files. The live product is the Angular + Tailwind application. Do not use ASCII art for UI mockups. Architecture diagrams remain Mermaid; do not replace those with SVG.

Small static admin pages (a login form and a few screens with no build step) are allowed when a full Angular app would be disproportionate. They must still use responsive Tailwind (or equivalent utility breakpoints), accessibility, security, and HTTPS. Prefer Angular once the UI has real application state (multiple views, forms, live data).

### Progressive Enhancement
- **Responsive Design**: Every UI must work on phone, tablet, and desktop. Use Tailwind breakpoints (`sm`/`md`/`lg`). Stack navigation and tables on small screens; do not rely on horizontal scroll as the only mobile story.
- **Progressive Enhancement**: Ensure core functionality is available to all users, regardless of browser capabilities.

## 2. Accessibility (A11y)

### WCAG Compliance
- **Standard**: All web interfaces must aim for WCAG 2.1 Level AA compliance.
- **Semantic HTML**: Use native HTML elements where possible (e.g., `<button>` for actions, `<a>` for navigation).
- **ARIA**: Use WAI-ARIA labels and roles only when semantic HTML is insufficient to describe complex components.

### Keyboard Accessibility
- **Full Navigation**: All features and interactive elements must be accessible via keyboard alone.
- **Focus Indicators**: Provide clear, high-contrast focus states for all interactive elements.

## 3. Security

### Authentication and Session Management
- **Root Path (`/`)**: The root path of the application server MUST present the **login page**, or **redirect to login**. A public landing page is not a substitute. Login at `/` is law.
- **Session Redirects**: Automatically redirect users to the login page when a session is invalid or has expired.
- **Login UX**: Identifier, eye-icon show/hide password (inside the field; not a Show/Hide text button), remember username, factory bootstrap wizard, and password-manager rules are law. See [Login UX (LAW)](#8-login-ux-law).

### Input Validation
- **Sanitization**: Never trust user input. Sanitize all data before displaying it in the browser to prevent XSS.
- **Protection**: Implement robust protections against common web vulnerabilities, including CSRF and XSS.

### Data Transmission
- **HTTPS Only**: All production traffic must be encrypted using TLS/SSL.
- **Test Mode**: Provide a configuration to toggle between HTTP and HTTPS for local development and testing environments.
- **Content Security Policy (CSP)**: Implement a strict CSP to mitigate XSS attacks.
  - Defined exceptions are permitted for trusted third-party scripts and styles in specific development modes.

## 4. Performance

### Optimization
- **Asset Minification**: Use build tools to minify CSS, JavaScript, and images.
- **Lazy Loading**: Use lazy loading for images and non-critical resources to speed up initial page loads.
- **Bundle Size**: Actively monitor and minimize JavaScript bundle sizes to reduce time-to-interactive.

### Core Web Vitals
- **Metrics**: Optimize for the following key metrics:
  - **LCP (Largest Contentful Paint)**: Measure loading performance.
  - **INP (Interaction to Next Paint)**: Measure interactivity.
  - **CLS (Cumulative Layout Shift)**: Measure visual stability.

## 5. UI evidence (LAW)

A Web UI task is not complete until there is evidence the UI works. Compile-only and "I ran it" are not evidence.

- **Tool:** Playwright or equivalent. If the tool is not installed, find one or make one; skipping because a required tool is missing is a defect.
- **Assertions:** Elements are where they belong (visible, labeled, at the expected route). Do not only screenshot; assert.
- **Viewports:** Desktop and mobile. Tailwind breakpoints (`sm`/`md`/`lg`) must be covered.
- **Artifacts:** Save screenshots, traces, and the HTML report. Commit representative screenshots for UI proof, or store the report as a CI artifact or clearly named path (`artifacts/playwright/`).
- Login at `/` must be in the suite.
- Login UX must be in the suite: identifier accepts a regular username **and** an email address; eye-icon show/hide on password fields (open eye = visible, slashed = hidden; not a Show/Hide text button); remember-username checkbox plus `autocomplete=username`; factory path does not prompt the browser to save `admin:admin`; first-login wizard fields (login id, display name, new password + confirm, optional tenant/org name) and `autocomplete=new-password` / `autocomplete=name`; wizard can rename the factory `admin` login id; wizard reappears when setup is incomplete, the factory password is still in use, or required config is still placeholder. Wizard MUST NOT collect street address, phone, country, or birthday.

## 6. Visual identity (LAW)

CloudBSD apps look like https://cloudbsd.org. REVYTECH products look like https://revytechinc.com (same family).
Angular + Tailwind UIs MUST use these tokens, taken from live CSS. Do not invent palettes.

### CloudBSD
- Brand blue: `#00529B`
- Slate: `#0f172a`
- Error: `#D32F2F`

### REVYTECH
- Navy: `#001a33` / `#002a55` / `#013a73`
- Blue: `#0066cc` / `#004a99`
- Cyan accent: `#00d4ff`
- Light: `#f8fafc`

### Type
- Headings: Outfit
- Body: Inter (as on revytechinc.com)

Put tokens in Tailwind theme config (`colors`, `fontFamily`), not ad-hoc hex in templates.
Screenshots stored as evidence MUST look like those sites, not a generic admin theme.

### Official optional themes

The default chrome stays CloudBSD/REVYTECH. The ONLY additional official palettes allowed are **Miami Cyberpunk** and **HackMiami**; a UI MAY offer those two as selectable themes; no ad-hoc palettes. This section is the canonical token table in these guidelines; the installed skills `cloudbsd-brand` and `hackmiami-branding` (revytechinc/skills: `skills/cloudbsd-brand/SKILL.md` and `skills/hackmiami-branding/SKILL.md`) mirror it for agents.

#### Miami Cyberpunk

Contrast minima are measured against `elevated`, the least favourable of the three grounds (`#070312`, `#120a2a`, `#1b1140`).

| Token | Hex | Used for | Min contrast vs elevated |
|-------|-----|----------|----------------|
| ground | `#070312` | page background | background |
| surface | `#120a2a` | panels, cards | background |
| elevated | `#1b1140` | raised surfaces, menus, dialogs | background |
| border | `#2d1e5c` | DECORATIVE hairlines only; never the sole control edge | 1.2-1.4:1 |
| violet | `#9d84ff` | control borders, inputs, menu outlines, panel boundaries, links | 5.98:1 |
| neon cyan | `#00e5ff` | primary highlight and focus ring | 11.37:1 |
| hot magenta | `#ff2d95` | secondary / CTA | 5.05:1 |
| sunset orange | `#ff8735` | accent | 7.30:1 |
| text | `#f8f4ff` | body text | 16.14:1 |
| muted | `#b8a9d9` | secondary text | 8.09:1 |
| error | `#ff6b81` | error text and state | 6.39:1 |
| success | `#4ade80` | success text and state | 10.04:1 |
| warning | `#ffd166` | warning text and state | 12.13:1 |

- **Fonts:** Oxanium display; Inter UI and body. Fonts are self-hosted WOFF2 files vendored in the product repo with their SIL OFL license files; no `fonts.googleapis.com` / `fonts.gstatic.com` link at runtime, CSP `font-src 'self'`.
- **Motifs:** neon art-deco geometry, sunset/ocean horizon with palm silhouettes, subtle scanline/CRT.
- **Glow:** only on accents and borders, never on body text.
- **Panel boundaries:** cards, menus and dialogs use `violet` or a non-decorative elevation shadow for their edge; the decorative `border` token is never the sole panel or control edge.
- **Ownership and source:** owner-defined REVYTECH official theme (Mark LaPointe, 2026-12-31), no external site; tokens owned by `cloudbsd-brand` (`skills/cloudbsd-brand/SKILL.md`) and mirrored here, with this section as law. Re-check against this table and the contrast numbers.
- **Replaced token:** the old electric violet `#7a5cff` is replaced by `violet` `#9d84ff` (single token for links and control borders) because it failed AA on surface/elevated; never reintroduce `#7a5cff`.

#### HackMiami

Contrast minima are measured against `elevated`, the least favourable of the three grounds (`#000`, `#0b0b0b`, `#14171d`).

| Token | Hex | Used for | Min contrast vs elevated |
|-------|-----|----------|----------------|
| ground | `#000` | page background | background |
| surface | `#0b0b0b` | panels, cards | background |
| elevated | `#14171d` | raised surfaces, menus, dialogs | background |
| border | `#21252d` | DECORATIVE hairlines only; never the sole control edge | 1.17-1.37:1 |
| control-border | `#ffa15c` | inputs, menu outlines, control boundaries, panel boundaries | 8.98:1 |
| text | `#ffffff` | body text | 17.95:1 |
| muted | `#8a8a8a` | secondary text | 5.20:1 |
| accent | `#ff8735` | CTA, links | 7.49:1 |
| accent-bright | `#ffa15c` | hover, control border | 8.98:1 |
| accent-glow | `#ffb37a` | illustration glow | 10.24:1 |
| focus | `#ffb37a` | focus ring | 10.24:1 |
| accent-dim | `#d9691f` | secondary accent | 5.12:1 |
| HM orange | `#f47c20` | wordmark / brand illustration fill | illustration fill |
| demon orange | `#ff7900` | demon illustration only | illustration fill |
| logo orange | `#f48b00` | logo asset fill | illustration fill |
| error | `#ff6b6b` | error text and state | 6.47:1 |
| success | `#6ee7a8` | success text and state | 11.67:1 |
| warning | `#ffd166` | warning text and state | 12.45:1 |

- **Fonts:** Oxanium display; Sora body. Self-hosted WOFF2 files vendored in the product repo with their SIL OFL license files; no `fonts.googleapis.com` / `fonts.gstatic.com` link at runtime, CSP `font-src 'self'`.
- **Ownership and source:** HackMiami tokens and assets are owned by `hackmiami-branding` (`skills/hackmiami-branding/SKILL.md`) and mirrored here; https://hackmiami.cloudbsd.ai is authoritative for asset bytes/URLs and corroborates the palette, https://hackmiami.com corroborates the accent (`#ff8735`). Where the live site disagrees with this section, this section wins and the site is stale; report the mismatch. Hex fills for brand art (`#f47c20`, `#ff7900`, `#f48b00`) are provenance only: never recolor the vendored PNGs.

#### HackMiami assets and scope

- **Official demon:** https://hackmiami.cloudbsd.ai/brand/beastie-hugs-hm.png (720x720, 465022 bytes, sha256 `0caca6594dfe871774d64bbb23302c70d57cd7987b57fd3f91654a876472bf91`, black + `#ff7900` beastie/devil hugging the HM mark). Decorative illustration only (alt="" aria-hidden where ornamental), on EFI/framebuffer/large theme surfaces.
- **Official product-header/web wordmark asset:** https://hackmiami.cloudbsd.ai/brand/logo.png (256x256, 36406 bytes, sha256 `07ef148b59b102e31e159790c05cbc40e3c7861d3123a0a3d4a874f02fb0d44f`).
- **Circular HM logo for BIOS/text-mode:** from cloudbsd-desktop `profiles/hackmiami/branding/logos/logo.png`.
- Never redraw, recolor, or substitute any of them.
- Graphics surfaces (web, EFI/framebuffer/GOP): official wordmark image only (never a styled text stand-in), carrying the accessible name `alt="HackMiami"`; the demon is decorative and uses `alt=""` / `aria-hidden="true"` where ornamental. Legacy VGA text-mode uses the plain wordmark as text (the one exception to the image-only rule; no image or alt exists there); the circular HM logo is for BIOS/framebuffer text-mode ASCII splash, not a PNG in VGA text mode.
- **Year mark:** written literally as `%27` (percent sign then 27; see `hackmiami-branding`), never `'27`, `` `27 `` or a bare 27. When rendered as text, it is presentational: mark it `aria-hidden="true"` and expose the lockup with an accessible name such as `aria-label="HackMiami 2027"`; the literal `%27` must never appear in an accessible name.
- **Vendoring:** vendor the PNGs into the product repo (for example `assets/brand/`) and ship them locally, verifying the sha256 values above at build time; runtime fetches from hackmiami.cloudbsd.ai are forbidden and the URLs are provenance only. Brand art is owned by HackMiami and vendored with permission; fonts are SIL OFL with license files.
- **Scope:** these asset and wordmark rules apply ONLY to HackMiami-branded products/pages. Any product may offer the HackMiami palette as a theme without the demon or wordmark assets.
- **Product brand wins:** where rule 29 applies (login product brand), the product brand wins, and a selected theme never overrides the containing product's brand or wordmark.

#### Requirements by surface

- **Web UI:** WCAG 2.1 AA (4.5:1 text, 3:1 UI components and focus), desktop and mobile, visible focus, `prefers-reduced-motion` honored (glow and scanline stop), tokens in the Tailwind theme config, accessible names on brand images.
- **TUI:** default CloudBSD/REVYTECH. The official optional themes use these xterm-256 mappings, and contrast must be kept; no WCAG-web or responsive claims apply to a TUI.
  - HackMiami: ground 16, surface 232, elevated 234, border 235 (decorative), text 231, muted 245, accent 209, control-border 215, focus 216, accent-dim 166, error 203, success 79, warning 221.
  - Miami Cyberpunk: ground 232, surface 234, elevated 235, border 237 (decorative), violet control-border/link 141, focus 51, text 231, muted 146, cyan 45, magenta 198, sunset orange 209, error 204, success 78, warning 221.
  - Default CloudBSD/REVYTECH TUI: ground 234, text 231, accent 25, error 203, success 79 (keep contrast; brand blue `#00529B` has no exact xterm-256 equivalent, so a TUI carries the brand by name).
- **Firmware (BIOS/EFI/framebuffer):** asset placement only, as above; no WCAG or responsive requirements.

## 7. Extra UI refinement through a gateway model (LAW)

**Never use agy (Antigravity CLI) for anything: not as a review voice, not as a fallback, not as a coding agent (owner order, repeated many times; restated 2026-11-10 2:51 AM CT).** The ordered chain is: a gateway model at `https://llm.cloudbsd.org/v1` (for example `dgx/minimax` or `dgx/default`); if that model or the gateway is unavailable, another live gateway model; then Ollama Cloud; then free models through the `opencode-free-model-shim`. Never agy.

Consult that independent interface review for extra polish on **any user interface** — not only this Angular + Tailwind view. Examples include web, TUI, desktop, mobile web, operator recovery console, and a future GUI; those examples are not a closed list. Screenshot, iterate, keep evidence. Purpose: prettier UI, closer to https://cloudbsd.org / https://revytechinc.com.

- **How:** run the review through the ordered chain above. A panel that counted agy as a member must be rebuilt without it, not reported as degraded because agy failed.
- **Scope:** the reviewer must not touch backend, APIs, or business logic. View layer only (CSS, components, widgets, layout, chrome).
- **Not a substitute:** Playwright + visible text + theme tokens remain required. The model review is extra refinement, not a replacement for tests or evidence.
- **Theme stays CloudBSD/REVYTECH by default:** navy `#001a33` / `#002a55` / `#013a73`, blue `#0066cc` / `#004a99`, cyan accent `#00d4ff`, light `#f8fafc`, Outfit headings, Inter body, CloudBSD brand blue `#00529B`. The official optional themes are Miami Cyberpunk and HackMiami (see [Official optional themes](#official-optional-themes)); a selected theme never overrides the product brand; no ad-hoc palettes.

This is the same single law as in `AGENTS.md` rule 28, `TUI/TUI.md`, and `Desktop/DESKTOP.md`.

## 8. Login UX (LAW)

The product brand on the login screen is **top-level REVYTECH** (looks like https://revytechinc.com). CloudBSD is the platform; do not put CloudBSD as the product kicker. Use REVYTECH tokens (navy `#001a33` / `#002a55` / `#013a73`, blue `#0066cc` / `#004a99`, cyan accent `#00d4ff`, light `#f8fafc`, Outfit headings, Inter body). See [Visual identity](#6-visual-identity-law).

This is the same login law as `AGENTS.md`.

### Identifier

- The login identifier MAY be a **regular username OR an email address**, like most sites.
- Do not require email-only. Do not reject a valid username because it is not an email. Do not reject a valid email because it is not a "username" token.

### Password fields

- Every password field MUST have a **show/hide** control (toggle visibility).
- That control is an **eye icon inside the password field**, not a Show/Hide text button. Open eye = password visible; slashed eye = password hidden.
- The control is keyboard-accessible and labeled (WCAG 2.1 AA).

### Remember username

- The login screen MUST offer remember/save username: a **checkbox** plus `autocomplete="username"` on the identifier field.
- Do **not** remember the factory password. Never persist `admin`/`admin` as a saved password (password manager, local storage, or any credential-save API).

### Factory bootstrap and first-login wizard

- Factory bootstrap credentials MAY be `admin` / `admin` for a one-box install. That pair boots the box; it is not the lasting operator identity.
- After that factory sign-in, the app MUST force a **first-login wizard** that changes the password, lets the operator rename the login id away from `admin`, and completes required setup **BEFORE** the browser password manager is invited to save credentials.

Wizard fields (this product; usual SaaS collect — email or username, password, optional display name):

| Field | Required | Rules |
|-------|----------|-------|
| Login id | Yes | Username **OR** email, like most sites. Not locked to `admin`. Operator MAY rename the factory admin to anything (`mark`, `mark@revytechinc.com`, etc.). `autocomplete="username"`. |
| Display / real name | Yes | One field. `autocomplete="name"`. |
| New password | Yes | Eye icon inside the field (open = visible, slashed = hidden); not a Show/Hide text button. `autocomplete="new-password"`. |
| Confirm password | Yes | Same eye-icon show/hide. `autocomplete="new-password"`. |
| Tenant / org display name | Optional | Org label only. |

- **Do not collect** street address, phone, country, or birthday. Address is later/never for this product.
- Wizard password fields use `autocomplete="new-password"`. Never put `autocomplete="current-password"` on the factory password field.
- Detect and **re-show the wizard** when any of these is true:
  - setup is incomplete
  - the factory password is still in use
  - required config is still a placeholder
- Browsers MUST NOT be prompted to save `admin:admin`. That pair is a well-known leaked password and triggers browser leaked-password warnings. Do not use `autocomplete="current-password"` on factory login; do not call a credential-save API; complete the wizard first. Invite the password manager only after the wizard has set the new login id and new password.
