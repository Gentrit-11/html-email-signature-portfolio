# 02 — Modern Minimal Signature

**HTML Email Signature Portfolio Project**

---

## Project Concept

A production-ready HTML email signature for **Sophie Bennett**, Creative Director at **Studio North** — a brand and digital design studio based in London.

The brief called for a signature that feels distinctly different from a traditional corporate design: clean, contemporary, and quietly premium. No heavy borders, no icon grids, no decorative elements. The design communicates sophistication through restraint — tight typographic hierarchy, generous white space, and subtle letter-spacing.

This project demonstrates that an email signature can carry strong brand character without visual noise.

---

## Design Approach

### Layout
A horizontal three-column structure:

```
[SB monogram]  |  Sophie Bennett
               |  Creative Director
               |
               |  STUDIO NORTH
               |  ──────────────────────────────
               |  +44 20 7946 0182 · sophie@studionorth.co · studionorth.co
               |  London, United Kingdom
               |  LinkedIn · Instagram
```

- **Left:** A 74×74px square monogram with white initials on a near-black background. This replaces the conventional circular avatar with something more editorial and typographic.
- **Centre:** A single 1px vertical rule in soft grey acts as a structural divider without adding visual weight.
- **Right:** A clean typographic stack — name dominant, title recessive, company name tracked out for a luxury-brand feel.

### Typography Decisions
- **Sophie Bennett** at 20px bold — the strongest element on the page, as instructed.
- **Creative Director** in grey — present but subordinate.
- **STUDIO NORTH** at 10px with 0.22em letter-spacing — a premium typographic treatment that evokes editorial and fashion brand identities.
- Contact information at 12px in mid-grey, with email and website in a muted steel blue (`#4A7FA5`) to draw attention to actionable links.
- Location and social links in light grey — present, but never competing.

### Colour Palette
| Role                | Hex       |
|---------------------|-----------|
| Background          | `#FFFFFF` |
| Primary text        | `#1A1A1A` |
| Secondary text      | `#999999` |
| Tertiary / location | `#C0C0C0` |
| Accent (links)      | `#4A7FA5` |
| Divider lines       | `#DEDEDE` / `#EAEAEA` |

---

## Technologies Used

- **HTML 4 / XHTML-compatible table markup** for layout
- **Inline CSS** for all visual styling
- **Web-safe font stack:** `Arial, Helvetica, sans-serif`
- **HTML character entities** for special characters (`&middot;`, `&mdash;`, `&rsquo;`)
- No external dependencies, frameworks, or scripts

---

## Why Table-Based HTML

Email clients do not render modern CSS layout models reliably. Flexbox and CSS Grid are ignored entirely by Outlook on Windows — the most widely used email client in professional environments. HTML tables were the standard layout mechanism for email long before web standards matured, and they remain the only reliable way to produce consistent, predictable layouts across every major email client.

Tables allow explicit control over column widths, vertical alignment, and cell spacing — all critical for a precisely proportioned signature.

---

## Why Inline CSS

Email clients strip `<style>` blocks from the `<head>` when rendering received messages. Gmail removes them entirely. Outlook applies only a subset of CSS rules and ignores class-based selectors in many configurations.

Inline CSS — applied directly to each HTML element via the `style` attribute — is the only technique guaranteed to survive the rendering pipeline of every major client. Every font declaration, colour, size, and spacing value in this signature is written inline for this reason.

---

## Outlook Compatibility Considerations

Outlook Classic (Windows) uses Microsoft Word as its rendering engine, which introduces several non-standard behaviours. This signature addresses them as follows:

| Issue | Solution |
|-------|----------|
| Background colours on `<td>` ignored | Both `bgcolor` attribute and `background-color` CSS applied |
| 1px divider rows collapse | `height="1"` attribute + `mso-line-height-rule: exactly` in CSS |
| Line-height inconsistencies | `mso-line-height-rule: exactly` applied to all text cells |
| Table cell padding defaults | `cellpadding="0" cellspacing="0"` on every table |
| Default link colour overrides | `color` explicitly set inline on every `<a>` element |
| Font inheritance failures | `font-family` and `font-size` declared on every text element |
| Layout drift | Explicit `width` set on all column `<td>` elements |

`role="presentation"` is applied to all layout tables to support screen readers and assistive technology.

---

## Clickable Contact Functionality

All interactive elements use standard HTML link protocols:

| Element | Protocol | Link |
|---------|----------|------|
| Phone | `tel:` | `tel:+442079460182` |
| Email | `mailto:` | `mailto:sophie@studionorth.co` |
| Website | `https://` | `https://www.studionorth.co` |
| LinkedIn | `https://` | `https://www.linkedin.com/in/sophiebennett` |
| Instagram | `https://` | `https://www.instagram.com/studionorth` |

Default browser link styling (blue underline) is suppressed by setting `color` and `text-decoration: none` inline on every anchor element — the only method that works reliably in Outlook, Gmail, and Apple Mail simultaneously.

---

## File Structure

```
02-Modern-Minimal-Signature/
├── index.html      — Complete signature with browser preview wrapper
├── README.md       — This file
└── assets/         — Reserved for future icon or image assets
```

---

## Target Dimensions

- **Signature width:** 560px
- **Monogram:** 74×74px
- **Total signature height:** ~120–130px (compact, suitable for live email use)
- **Preview container:** 640px (simulated email interface)

---

*Part of a professional HTML Email Signature Development Portfolio.*
*All contact details, names, and URLs are fictional demo data.*
