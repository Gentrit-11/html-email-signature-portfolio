# 05 — Medical Executive Signature

**HTML Email Signature Portfolio Project — Advanced Implementation**

---

## 1. Project Overview

A production-ready, multi-section HTML email signature for **Dr. Amelia Morgan, MD**, Consultant Cardiologist at **Aurelis Medical Center**, London.

This is the most structurally complex project in the portfolio, featuring six distinct signature sections built entirely with HTML tables and inline CSS. It demonstrates advanced email HTML layout skills including multi-column grids, labelled contact systems, an Outlook-compatible bordered CTA, and a medical disclaimer.

---

## 2. Target Industry

**Premium private healthcare.** Suitable for:

- Consultant physicians and specialist surgeons
- Medical directors and clinical executives
- Private clinic owners and practice managers
- Research-active clinicians who communicate with referrers, patients, and institutions

---

## 3. Design Concept

The signature communicates clinical authority through structure and restraint. A deep navy palette (`#0D1F3C`) and medical blue accent (`#1A5FA8`) establish a premium healthcare identity. The 3-column identity section (photo · doctor info · brand mark) creates executive presence, while the 2-column contact grid demonstrates information density without crowding.

### Signature Sections

| # | Section | Description |
|---|---------|-------------|
| 1 | Doctor Identity | Photo · Name · Title · Clinic · Brand Mark |
| 2 | Contact Grid | Two-column labelled layout — 6 contact items |
| 3 | Credentials | Qualifications · Memberships |
| 4 | Appointment CTA | Bordered call-to-action link (Outlook-safe) |
| 5 | Professional Links | LinkedIn · Research Profile · Clinic Website |
| 6 | Medical Disclaimer | Patient communication safety notice |

### Colour Palette

| Role | Hex |
|------|-----|
| Background | `#FFFFFF` |
| Deep navy (primary text) | `#0D1F3C` |
| Medical blue (accent) | `#1A5FA8` |
| Secondary text | `#6B7280` |
| Light label text | `#8A9BB0` |
| Divider lines | `#D4DCE8` |
| Disclaimer text | `#B0BAC8` |

---

## 4. HTML Email Limitations

Email clients enforce a constrained rendering environment by design:

- **No external resources** — stylesheets, scripts, and web fonts are blocked or stripped
- **Limited CSS support** — Flexbox, Grid, CSS variables, animations, and transitions are unsupported
- **Style block removal** — Gmail strips `<style>` blocks from the document `<head>` entirely
- **Image blocking** — many corporate Outlook environments block remote images by default
- **Word-based rendering** — Outlook Classic on Windows uses Microsoft Word as its layout engine, not a browser
- **Inconsistent defaults** — different clients apply different default fonts, spacing, and link colours

All design decisions in this project are made with these constraints in mind.

---

## 5. Table-Based Layout Strategy

The entire signature is built using nested HTML tables. No layout CSS is used.

### Top-level structure

Each signature section is a `<tr>` in the main 640px outer table:

```
Main Signature (640px)
├── Row 1: Doctor Identity — 3-column nested table
├── Row 2: Medical blue accent line — 2px full-width
├── Row 3: Contact Grid — 2-column nested table
├── Row 4: Credentials — full-width text rows
├── Row 5: CTA + Links — 3-column nested table
├── Row 6: Separator line
└── Row 7: Medical Disclaimer
```

### Section 1 — Identity column widths

```
105 + 15 + 1 + 15 + 357 + 15 + 1 + 15 + 116 = 640px
Photo  sp  sep  sp    Info   sp  sep  sp  Brand
```

### Section 2 — Contact grid widths

```
297 + 22 + 1 + 22 + 298 = 640px
Left  sp  sep  sp  Right
```

### Section 4 — CTA row widths

```
200 + 24 + 416 = 640px
CTA   sp  Links
```

Every table uses `cellpadding="0"`, `cellspacing="0"`, `border="0"`, and `role="presentation"`. Explicit `width` attributes are set on every column `<td>`.

---

## 6. Inline CSS Strategy

`<style>` blocks are not used anywhere in the signature. Every visual property — `font-family`, `font-size`, `color`, `line-height`, `padding`, `letter-spacing` — is applied directly via the `style` attribute on the relevant element.

This is the only technique guaranteed to survive the rendering pipeline of Gmail (which strips `<style>` blocks), Outlook (which applies limited CSS), and all other major email clients simultaneously.

`text-transform: uppercase` is applied inline on label cells AND the label text is written in uppercase directly in the HTML — belt-and-suspenders for maximum compatibility.

---

## 7. Outlook Classic Compatibility

Outlook Classic on Windows uses Microsoft Word as its rendering engine. Specific techniques used in this project:

| Challenge | Solution |
|-----------|----------|
| Background colours ignored | `bgcolor` HTML attribute + `background-color` CSS on all coloured cells |
| Coloured divider lines collapsing | `height="2"` or `height="1"` attribute + `font-size: 0; line-height: 0; mso-line-height-rule: exactly` |
| Line-height inconsistencies | `mso-line-height-rule: exactly` on every text-bearing cell |
| Image phantom space | `style="display: block;"` on all `<img>` elements + MSO conditional comment wrapper |
| Default link colour overrides | `color` and `text-decoration: none` set inline on every `<a>` |
| Font inheritance failing | `font-family` and `font-size` declared on every text element |
| Container width drift | MSO conditional comment wrapper: `<!--[if mso]><table width="640"...><![endif]-->` |
| Spacer cell height | `font-size: 0; line-height: 0; mso-line-height-rule: exactly` on all spacer `<td>` elements |
| CTA borders | Nested table border technique (outer table = border colour, 1px padding = border width, inner table = white background) — avoids `border-radius` and `box-shadow` |

### MSO conditional comments used

**Container width wrapper** — ensures Outlook renders the outer table at exactly 640px:
```html
<!--[if mso]><table width="640" align="left" border="0" ...><tr><td width="640"><![endif]-->
  [signature content]
<!--[if mso]></td></tr></table><![endif]-->
```

**Image cell** — prevents Outlook from adding phantom space below the photo:
```html
<!--[if mso]><table border="0" cellpadding="0" cellspacing="0" role="presentation"><tr><td style="font-size: 0; line-height: 0; mso-line-height-rule: exactly;"><![endif]-->
  <img ...>
<!--[if mso]></td></tr></table><![endif]-->
```

---

## 8. Outlook New Compatibility

Outlook New uses a more modern rendering engine than Outlook Classic, with improved CSS support. Key considerations:

- All inline styles apply correctly
- `bgcolor` attributes are respected alongside `background-color` CSS
- `mso-*` properties are safely ignored
- Table-based layouts render as intended
- The nested-table CTA border technique renders correctly

---

## 9. Gmail Compatibility

Gmail strips `<style>` blocks entirely and applies its own link colour overrides.

Solutions applied:
- All CSS is inline — Gmail cannot strip it
- Every `<a>` has `color` and `text-decoration: none` set inline — Gmail's default blue link styling is suppressed
- No web fonts used — Gmail falls back to Arial/Helvetica as intended

---

## 10. Apple Mail Compatibility

Apple Mail has the most modern rendering of all major clients:

- Full inline CSS support
- `bgcolor` and `background-color` both honoured
- Images load automatically (unless user has blocked them)
- Links render with inline `color` applied correctly
- `font-style: italic` renders correctly for the clinic specialty line

---

## 11. Image Handling

### Doctor photo
A public HTTPS placeholder (`placehold.co/105x125`) is used for portfolio demonstration. In production, replace with the doctor's actual hosted headshot:

```
Recommended: 105×125px (or 210×250px for 2× retina, displayed at 105×125)
Hosting:     Must be served over HTTPS
Format:      JPEG or PNG
```

### Every image includes
- `src` — absolute HTTPS URL
- `alt` — descriptive text: "Dr. Amelia Morgan, MD — Consultant Cardiologist, Aurelis Medical Center"
- `width` and `height` — prevents layout shift when images load
- `border="0"` — removes default link border
- `style="display: block;"` — removes phantom space beneath image in email clients

### When images are blocked
If the recipient's email client blocks remote images, all textual content remains fully visible:
- Doctor name, title, and clinic (in the info column)
- All contact details
- Credentials
- CTA and professional links
- Disclaimer

The photo area shows the alt text as a text fallback.

---

## 12. Clickable Links

| Element | Protocol | Destination |
|---------|----------|-------------|
| Direct phone | `tel:` | `tel:+442035550188` |
| Appointments | `tel:` | `tel:+442035550100` |
| Email | `mailto:` | `mailto:amelia.morgan@aurelismedical.com` |
| Website | `https://` | `https://www.aurelismedical.com` |
| Book Appointment | `https://` | `https://www.aurelismedical.com/appointments` |
| LinkedIn | `https://` | `https://www.linkedin.com/in/ameliamorgan` |
| Research Profile | `https://` | `https://www.aurelismedical.com/dr-amelia-morgan/research` |
| Clinic Website | `https://` | `https://www.aurelismedical.com` |

---

## 13. Medical CTA Implementation

The "BOOK AN APPOINTMENT →" CTA uses the nested-table border technique — the only method that reliably produces a visible border around a text link in Outlook Classic:

```
Outer table  (bgcolor = #1A5FA8 — the border colour)
└── td (padding: 1px — creates the 1px border effect)
    └── Inner table (bgcolor = #FFFFFF — content background)
        └── td (padding: 7px 14px — content spacing)
            └── <a> link (inline colour and no-underline)
```

Properties deliberately avoided for email compatibility:
- `border-radius` — ignored by Outlook
- `box-shadow` — ignored by Outlook
- `CSS transitions` — not supported in email
- `hover` pseudo-class — not supported in most email clients

---

## 14. Accessibility Considerations

- **Alt text**: The doctor photo includes a full descriptive alt text string
- **Font sizes**: No text below 9px except the disclaimer; all contact text at 12px
- **Colour contrast**: All primary text on white meets WCAG AA contrast requirements
- **Link text**: All links use descriptive text ("Research Profile", "Clinic Website") rather than generic "click here"
- **Semantic structure**: `role="presentation"` on all layout tables
- **Readable disclaimer**: The medical disclaimer at 9px is visually secondary but legible

---

## 15. Mobile Readability

The contact grid uses a labelled two-column layout rather than long single-line rows:

- **Left column**: Direct phone, email, website
- **Right column**: Appointments, Clinic 01, Clinic 02

Each value is short enough to display on a single line on most mobile email clients. At very narrow viewports (below ~640px), the signature will scale proportionally or enable horizontal scroll — standard expected behaviour for HTML signatures. No media queries are required for the signature to remain functional.

---

## 16. Known HTML Email Limitations

| Limitation | Impact on This Project |
|------------|------------------------|
| No `border-radius` in Outlook | CTA uses nested-table border technique instead |
| No CSS Grid or Flexbox | All layout via HTML tables |
| `<style>` block removed by Gmail | All CSS is inline |
| Image blocking in corporate Outlook | Descriptive alt text provided; all text content visible without images |
| `letter-spacing` trailing space in Outlook | Acceptable visual impact; used selectively on labels and brand name |
| `font-style: italic` not supported in some older clients | Falls back to normal weight; content hierarchy remains intact |

---

## Portfolio Skills Demonstrated

- **Complex multi-section table layout** — six signature sections in a single coherent structure
- **Nested table architecture** — 3-column identity, 2-column contact grid, and CTA row all use nested tables
- **Inline CSS mastery** — every style property applied inline; zero external dependencies
- **Outlook-safe spacing** — `<td>` padding used throughout; no margin reliance
- **Multi-column contact information** — labelled 2-column grid layout with 6 contact items
- **Email-safe CTA** — bordered call-to-action using nested table technique (no `border-radius`, no `box-shadow`)
- **MSO conditional comments** — container width wrapper and image cell fix for Outlook Classic
- **Image fallbacks** — descriptive alt text; signature readable without images
- **Clickable contact elements** — `tel:`, `mailto:`, and `https://` links with overridden default styling
- **Professional information hierarchy** — doctor name, title, clinic, credentials, CTA in clear typographic order
- **Healthcare-specific design** — premium medical palette, credential display, dual-phone system, medical disclaimer

---

## File Structure

```
05-Medical-Executive-Signature/
├── index.html      — Complete signature with browser preview wrapper
├── README.md       — This file
└── assets/
    └── README.txt  — Asset notes for production deployment
```

---

## Production Checklist

- [ ] Replace photo placeholder with actual hosted HTTPS headshot
- [ ] Confirm both phone numbers are correct
- [ ] Verify email and website URLs
- [ ] Test in Outlook Classic, Outlook New, Gmail, Apple Mail
- [ ] Test with images blocked — confirm all text content remains readable
- [ ] Verify `Book an Appointment` URL points to correct booking page
- [ ] Confirm LinkedIn and Research Profile URLs
- [ ] Review medical disclaimer text with clinic legal/compliance team

---

## Portfolio Distinction

| # | Project | Industry | Unique Features |
|---|---------|----------|-----------------|
| 01 | Corporate | Business | Classic structure |
| 02 | Minimal Creative | Agency | White space, dark monogram |
| 03 | Tech Developer | Software | Blue accent bar, `</>` code mark |
| 04 | Real Estate | Property | Photo, gold rule, T/E/W labels |
| **05** | **Medical Executive** | **Healthcare** | **6-section layout, 2-col contact grid, CTA, credentials, disclaimer** |

---

*Part of a professional HTML Email Signature Development Portfolio.*
*All names, contact details, clinic names, and URLs are fictional demo data.*
