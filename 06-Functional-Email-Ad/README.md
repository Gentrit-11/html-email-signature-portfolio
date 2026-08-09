# 06 — Functional HTML Email Ad

**HTML Email Signature Portfolio Project — Promotional Email**

---

## Project Overview

A complete, functional HTML promotional email advertisement for **Nexora Digital**, a fictional premium technology and digital agency based in Los Angeles, California.

This project demonstrates professional HTML email development beyond email signatures — a full marketing email with multiple content sections, functional CTAs, a dark hero section, a 2×2 services grid, a metrics strip, and a compliant marketing footer. All content is coded as email-safe HTML and designed to communicate its message effectively even without images or advanced CSS.

This project was created as a portfolio demonstration. All company names, contact details, and URLs are fictional.

---

## Features

- **600px email-safe layout** — centered in a preview wrapper; core content at a standard email width
- **Table-based structure** — nested HTML tables throughout; no Flexbox, Grid, or JS
- **Inline and scoped CSS** — visual styles applied inline on every element; `<style>` block used only for resets and the responsive media query
- **Preheader text** — hidden preview text using the `display: none; max-height: 0; overflow: hidden` technique, padded with zero-width non-joiner characters to suppress inbox preview bleed
- **Functional CTA links** — three distinct clickable CTAs using absolute HTTPS URLs
- **`tel:` integration** — phone number links to a native call action on supported devices
- **`mailto:` integration** — email address links open the device mail client
- **Responsive image handling** — hero image uses `width: 100%; max-width: 600px; height: auto;` for proportional scaling; `display: block` removes phantom whitespace
- **Outlook considerations** — `bgcolor` attribute used alongside `background-color` CSS; `cellpadding="0"`, `cellspacing="0"`, `border="0"` on all tables; MSO conditional wrapper for container width; `mso-line-height-rule: exactly` on text cells; `mso-table-lspace: 0pt; mso-table-rspace: 0pt` reset in style block
- **Gmail compatibility** — all visual CSS is inline; no reliance on `<style>` block rendering
- **Apple Mail compatibility** — inline CSS, `border-radius` on CTA buttons, and CSS `border-left` on service cards render correctly
- **Mobile readability** — `@media screen and (max-width: 620px)` provides progressive enhancement for smaller screens
- **Accessible image alt text** — hero image includes a descriptive `alt` attribute; no essential copy is placed inside images
- **Marketing email footer** — includes copyright notice, reason for contact, and compliant links (View Online, Privacy Policy, Unsubscribe)

---

## Email Client Targets

Designed with common HTML email compatibility constraints in mind:

- **Outlook Classic (Windows)** — table-based layout, `bgcolor` attributes, `mso-*` properties, MSO conditional comment for container width
- **Outlook New** — inline CSS applies correctly; `mso-*` properties safely ignored
- **Gmail** — all CSS is inline; no dependency on `<style>` block rendering
- **Apple Mail** — full inline CSS support; `border-radius` and progressive CSS enhancements render

> No direct testing in live email clients was performed for this portfolio demonstration. The implementation follows documented HTML email best practices for each client listed above.

---

## Technical Decisions

### Tables instead of Flexbox / Grid
Email clients — particularly Outlook Classic on Windows, which renders HTML using Microsoft Word — do not support CSS Flexbox or Grid. All layout is built with nested `<table>` elements using explicit `width` attributes that sum exactly to the container width.

### Inline CSS prioritised
Gmail removes `<style>` blocks from the document `<head>` during rendering. All visual properties — colour, font size, font family, line height, padding — are applied directly via the `style` attribute on each element. The `<style>` block is used only for email client resets (which are not stripped) and the responsive media query (which is progressive enhancement).

### Web-safe fonts
`Arial, Helvetica, sans-serif` is used throughout. This stack renders consistently across all email clients without requiring external font loading. Web font `@font-face` declarations are not supported in most email environments.

### Critical content as HTML text
The main headline, all contact details, CTAs, and service descriptions are written as HTML text — not embedded in images. If the recipient's email client blocks remote images, every key piece of campaign content remains visible.

### Absolute HTTPS image URLs
The hero image uses an absolute `https://placehold.co/...` URL. In a production deployment this would be replaced with a hosted image URL. Relative paths (e.g. `./assets/image.jpg`) are not valid in email HTML because the email client has no local context to resolve them.

### CTA button implementation
CTA buttons use the `bgcolor` HTML attribute and `background-color` CSS on the `<td>` element — not on the `<a>` tag. This is the standard bulletproof email button technique: Outlook Classic respects `<td>` background colour and padding, so the button renders as a clickable coloured block. The `border-radius` is progressive enhancement and does not appear in Outlook Classic.

### `border-left` on service cards
The 3px blue left border on service cards uses CSS `border-left` on the `<td>` element. This renders correctly in Outlook New, Gmail, and Apple Mail. Outlook Classic does not reliably render CSS borders on `<td>` elements — the content and background colour of each card remain fully visible.

---

## Email Sections

| # | Section | Description |
|---|---------|-------------|
| — | Preheader | Hidden inbox preview text with zero-width padding |
| 1 | Header | Text wordmark (NEXORA DIGITAL) + clickable website URL |
| 2 | Hero Image | 600×220px placeholder; scales on mobile |
| 3 | Hero Copy + CTA | Campaign headline, supporting copy, primary CTA button |
| 4 | Value Statement | Centred secondary headline and supporting text |
| 5 | Services 2×2 | Four service cards in a 2-column table grid |
| 6 | Metrics Strip | Four statistics in a 4-column row |
| 7 | Featured Message | Dark navy section with contrasting headline and CTA |
| 8 | Secondary CTA | White section with soft text CTA |
| 9 | Contact | Company name, location, phone, email, and website |
| 10 | Social Links | LinkedIn, Instagram, Behance (text links) |
| 11 | Footer | Copyright, reason-for-contact, View Online / Privacy / Unsubscribe |

---

## Clickable Links

| Element | Protocol | URL |
|---------|----------|-----|
| Website (header) | `https://` | `https://www.nexoradigital.com` |
| START YOUR PROJECT | `https://` | `https://www.nexoradigital.com/start` |
| LET'S TALK | `https://` | `https://www.nexoradigital.com/contact` |
| EXPLORE SERVICES | `https://` | `https://www.nexoradigital.com/services` |
| Phone | `tel:` | `tel:+13105550185` |
| Email | `mailto:` | `mailto:hello@nexoradigital.com` |
| Website (contact) | `https://` | `https://www.nexoradigital.com` |
| LinkedIn | `https://` | `https://www.linkedin.com/company/nexoradigital` |
| Instagram | `https://` | `https://www.instagram.com/nexoradigital` |
| Behance | `https://` | `https://www.behance.net/nexoradigital` |
| View Online | `https://` | `https://www.nexoradigital.com/email/view` |
| Privacy Policy | `https://` | `https://www.nexoradigital.com/privacy` |
| Unsubscribe | `https://` | `https://www.nexoradigital.com/unsubscribe` |

---

## Responsive Behaviour

The email is functional at all screen widths without the media query. The `@media screen and (max-width: 620px)` block provides progressive enhancement:

| Element | Desktop | Mobile (≤620px) |
|---------|---------|-----------------|
| Email container | 600px fixed | `width: 100%` |
| Content padding | 30px horizontal | 20px horizontal |
| Hero headline | 32px | 24px |
| Service columns | 2-column grid | Stacked full-width |
| Service spacer | 30px gap td | Hidden |
| Metrics | 4-column row | Scales proportionally |

---

## Portfolio Skills Demonstrated

- HTML Email Development
- Promotional Email Design
- Table-Based Multi-Section Layout
- Inline CSS Mastery
- Preheader Text Implementation
- Outlook Classic Compatibility
- Functional Bulletproof CTA Buttons
- Responsive Email Design (Media Query)
- Accessible Email Structure
- Email Marketing Footer
- `tel:`, `mailto:`, and `https://` Link Integration
- Responsive Image Handling
- Cross-Client Considerations

---

## File Structure

```
06-Functional-Email-Ad/
├── index.html      — Complete promotional email with browser preview wrapper
├── README.md       — This file
└── assets/
    └── README.txt  — Asset notes for production deployment
```

---

## Production Checklist

- [ ] Replace `placehold.co` hero image with actual hosted HTTPS image (600×220px or 2× retina at 1200×440px)
- [ ] Replace all `nexoradigital.com` URLs with actual domain
- [ ] Confirm phone and email contact details
- [ ] Update `unsubscribe` link to comply with CAN-SPAM / GDPR requirements
- [ ] Test in Outlook Classic, Outlook New, Gmail, Apple Mail before sending
- [ ] Test with images blocked — confirm all copy and CTAs remain readable
- [ ] Validate HTML at validator.w3.org

---

## Portfolio Distinction

| # | Project | Type | Key Features |
|---|---------|------|--------------|
| 01 | Corporate | Signature | Classic single-row layout |
| 02 | Minimal Creative | Signature | White space, dark monogram |
| 03 | Tech Developer | Signature | Blue accent bar, `</>` code mark |
| 04 | Real Estate | Signature | Photo, gold rule, T/E/W labels |
| 05 | Medical Executive | Signature | 6-section layout, credentials, CTA, disclaimer |
| **06** | **Functional Email Ad** | **Promotional Email** | **11-section full marketing email, hero, 2×2 services, metrics strip, dark CTA section, compliant footer** |

---

*Part of a professional HTML Email Development Portfolio.*
*All names, contact details, company names, statistics, and URLs are fictional demo data.*
