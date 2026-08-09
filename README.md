# HTML Email Developer Portfolio

**Created by Gentrit Sheremetaj**

---

A portfolio of hand-coded HTML email signatures and a functional promotional email advertisement. Each project demonstrates practical HTML email development techniques including table-based layouts, inline CSS, cross-client considerations, and functional contact and CTA links.

---

## Projects

### 01 — Corporate Signature

Traditional corporate email signature with a structured single-row layout, professional contact hierarchy, and clear typography suited to enterprise environments.

**Category:** Corporate

---

### 02 — Modern Minimal Signature

Clean, minimal creative-industry signature featuring a dark monogram block, restrained typography, and a white-space-forward contact layout.

**Category:** Creative / Minimal

---

### 03 — Tech Developer Signature

Developer-focused email signature with a blue accent bar, a code mark identifier (`</>`), and a structured layout suited to technology and software development roles.

**Category:** Technology

---

### 04 — Real Estate Signature

Premium real estate consultant signature featuring a headshot placeholder, a gold horizontal rule, T/E/W contact labels, and a warm luxury colour palette.

**Category:** Real Estate

---

### 05 — Medical Executive Signature

Advanced six-section signature for a private healthcare executive. Includes professional credentials, a consultation CTA button, MSO conditional comments for Outlook compatibility, and a regulatory disclaimer.

**Category:** Healthcare

---

### 06 — Functional Email Ad

A complete 11-section HTML promotional email advertisement. Includes a preheader, hero image, primary CTA, 2×2 services grid, metrics strip, dark navy featured section, secondary CTA, contact section, social links, and a compliant marketing footer with working View Online, Privacy Policy, and Unsubscribe links.

**Category:** Email Marketing

---

## Technical Approach

### Table-Based Layouts

All email projects use nested HTML `<table>` elements for layout rather than CSS Flexbox or Grid. This is required for compatibility with email clients — particularly Outlook Classic on Windows, which renders HTML using the Microsoft Word rendering engine and does not support modern CSS layout models.

### Inline CSS

Visual CSS properties (colour, font size, font family, line height, padding) are applied directly via the `style` attribute on each element. This is necessary because Gmail strips `<style>` blocks from the document `<head>` during rendering. The `<style>` block is used only for email client resets and responsive media queries, which are treated as progressive enhancement.

### No Modern Layout Techniques in Email

CSS Flexbox, Grid, CSS variables, and JavaScript are not used inside the email HTML files. These techniques are not reliably supported across the range of email clients that clients commonly use.

### Contact Links

- Phone numbers use `tel:` links for native call actions on supported devices.
- Email addresses use `mailto:` links to open the device mail client.
- Website links use absolute `https://` URLs.

### Cross-Client Considerations

Designs were built with common Outlook, Gmail, and Apple Mail HTML email constraints in mind. This includes:

- `bgcolor` attributes alongside `background-color` CSS for Outlook Classic background support.
- `border="0"`, `cellpadding="0"`, and `cellspacing="0"` on all tables for Outlook layout stability.
- MSO conditional comments (`<!--[if mso]>...<![endif]-->`) for Outlook container width control.
- `mso-line-height-rule: exactly` on text cells to prevent Outlook line-height inflation.
- `display: block` on all `<img>` elements to remove phantom whitespace.
- Bulletproof CTA buttons using `bgcolor` on `<td>` elements, not on `<a>` tags.

> **Note:** These projects were built as portfolio demonstrations following documented HTML email best practices. No live send testing in actual email clients was performed.

### Responsive Design

Each project includes a `@media` query as progressive enhancement. Email clients that support media queries (Apple Mail, Outlook New, many Android clients) receive a stacked single-column layout on narrow screens. Clients that do not support media queries (Gmail web, Outlook Classic) receive the full fixed-width table layout.

---

## Portfolio Homepage

Open `index.html` in the root of this repository to view the full portfolio with links to all six projects.

---

## File Structure

```
html-email-signature-portfolio/
├── index.html                        Portfolio homepage
├── style.css                         Portfolio homepage styles
├── README.md                         This file
├── 01-Corporate-Signature/
│   ├── index.html
│   ├── README.md
│   └── assets/
├── 02-Modern-Minimal-Signature/
│   ├── index.html
│   ├── README.md
│   └── assets/
├── 03-Tech-Developer-Signature/
│   ├── index.html
│   ├── README.md
│   └── assets/
├── 04-Real-Estate-Signature/
│   ├── index.html
│   ├── README.md
│   └── assets/
├── 05-Medical-Executive-Signature/
│   ├── index.html
│   ├── README.md
│   └── assets/
└── 06-Functional-Email-Ad/
    ├── index.html
    ├── README.md
    └── assets/
```

---

*All company names, contact details, URLs, and statistics within the project files are fictional demo data created for portfolio purposes.*
