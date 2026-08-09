# 01-Corporate-Signature

**Daniel Carter — Managing Director | NOVA GROUP**
*HTML Email Signature — Portfolio Project*

---

## Design Concept

A clean, authoritative corporate email signature built for a premium Business & Consulting client. The design uses a dark navy (`#1B2D4F`) and warm gold (`#C4952A`) palette to convey trust, professionalism, and executive presence — without any decorative excess.

**Layout:** Two-column structure — logo/monogram on the left, personal and contact details on the right, separated by a 1px vertical rule.

**Visual hierarchy:**
1. Full name (20px bold navy — immediate authority)
2. Job title (10px uppercase gold — role clarity)
3. Company & sector (10px uppercase gray — brand context)
4. Contact details (P / E / W / L labels with gold accent bars)
5. Social links + "Schedule a Call" CTA button

**Design details:**
- 4px navy top bar + 2px gold bottom bar frame the signature
- Each contact row uses a 3px gold vertical bar as a refined accent
- "Schedule a Call" uses the bulletproof button pattern (navy background, white uppercase text)
- Light gray disclaimer footer at base — standard in corporate correspondence
- Monogram placeholder (`NG` in Georgia serif on navy) marks where the hosted logo goes in production

---

## Technologies Used

| Technology | Purpose |
|---|---|
| Table-based HTML layout | Multi-column layout compatible with all email clients |
| Inline CSS only | Survives style-stripping by Gmail, Yahoo, and Outlook |
| `bgcolor` HTML attribute | Fallback background color for Outlook Classic |
| `width` / `height` HTML attributes | Enforces dimensions in Outlook's Word rendering engine |
| `mso-line-height-rule: exactly` | Locks cell heights in Microsoft Outlook |
| `role="presentation"` on tables | Accessibility — prevents screen readers treating layout tables as data |
| Web-safe font stack | Arial, Helvetica, sans-serif — installed on all platforms |
| Bulletproof button pattern | `<a>` inside `<td bgcolor>` for reliable clickable buttons |

---

## Email Client Compatibility

| Email Client | Rendering | Notes |
|---|---|---|
| Outlook Classic 2016 | Full | MSO-safe patterns throughout |
| Outlook Classic 2019 / 2021 | Full | — |
| Outlook 365 (Windows) | Full | — |
| Outlook New (Windows & macOS) | Full | — |
| Gmail Web | Full | — |
| Gmail iOS / Android | Full | — |
| Apple Mail macOS | Full | — |
| Apple Mail iOS | Full | — |
| Samsung Mail | Full | — |
| Yahoo Mail Web | Full | — |

---

## Why Table Layouts & Inline CSS?

Email clients are not browsers. Two critical constraints drive every technical decision in HTML email:

**1. Outlook Classic uses Microsoft Word as its rendering engine.**
It does not support Flexbox, CSS Grid, `position`, `float`, `border-radius`, `box-shadow`, or most modern CSS layout properties. The only reliable multi-column layout mechanism available across all Outlook versions is HTML `<table>`. This is a non-negotiable constraint, not a stylistic preference.

**2. Gmail, Yahoo Mail, and most webmail clients strip `<head>` styles.**
Any CSS in a `<link>` stylesheet or a `<style>` block in `<head>` is completely removed before the email is displayed. Only styles applied directly with `style=""` attributes on individual elements survive this process. Consequently, every style rule in this signature is written inline.

Additional practices used here for maximum compatibility:
- `bgcolor` attribute alongside `background-color` CSS (Outlook Classic ignores CSS `background-color` on some elements)
- `width` and `height` attributes alongside CSS equivalents (Outlook requires HTML attributes, not just CSS, to enforce dimensions)
- `mso-line-height-rule: exactly` on height-sensitive cells to prevent Outlook from adding extra whitespace
- `font-size: 0; line-height: 0` on decorative spacer cells to collapse them correctly

---

## File Structure

```
01-Corporate-Signature/
├── index.html     Complete signature with browser preview wrapper
├── README.md      Project documentation (this file)
└── assets/        Placeholder directory for logo and icon image files
```

---

## Production Deployment Checklist

1. Open `index.html` in a browser to preview
2. Copy the HTML between `▶ BEGIN EMAIL SIGNATURE` and `◀ END EMAIL SIGNATURE`
3. Paste into your email client's HTML signature editor

Before delivering to the client:

- [ ] Replace the `NG` monogram table with a hosted `<img>` tag (absolute public URL)
- [ ] Replace text-based social icon buttons with hosted PNG icon images
- [ ] Update LinkedIn URL to the client's actual company profile
- [ ] Update X (Twitter) URL to the client's actual handle
- [ ] Verify all href links: `tel:`, `mailto:`, `https://`
- [ ] Confirm all images are served from a publicly accessible CDN (no authentication)
- [ ] Test rendering in Outlook Classic, Outlook New, Gmail, and Apple Mail
- [ ] Send a test email to yourself before deploying to the client

---

*Part of an HTML Email Signature Developer Portfolio*
