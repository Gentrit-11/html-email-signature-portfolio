# 04 — Real Estate Agent Signature

**HTML Email Signature Portfolio Project**

---

## 1. Project Name

**04-Real-Estate-Signature**
Client: Olivia Reynolds — Senior Real Estate Consultant, North & Co. Real Estate

---

## 2. Design Concept

A premium, trust-first email signature for a luxury real estate consultant. The design communicates personal authority, professional credibility, and brand elegance — all of which are essential in high-value property sales.

The visual treatment is deliberately restrained. A warm beige/gold palette references the materials of premium architecture (brass, marble, stone) without straying into decoration. The profile photo grounds the signature in personal trust. The thin warm gold accent rule creates a clear break between identity and contact information without relying on heavy borders or blocks.

---

## 3. Target Industry

**Luxury real estate.** This signature is suited for:

- Senior sales consultants and buyer's agents
- Property advisors and estate managers
- Real estate brokers and team leads at boutique agencies
- Independent luxury property consultants

---

## 4. Technologies Used

- **HTML table-based layout** with nested tables throughout
- **100% inline CSS** for all visual styling
- **Web-safe font stack:** `Arial, Helvetica, sans-serif`
- **Public placeholder image** via `placehold.co` (replace with hosted agent photo in production)
- **HTML character entities:** `&amp;`, `&rarr;`, `&middot;`, `&mdash;`, `&rsquo;`
- No external stylesheets, JavaScript, icon libraries, or frameworks

---

## 5. Why HTML Tables Were Used

Email clients — including Outlook Classic for Windows, which uses Microsoft Word as its rendering engine — do not support CSS Flexbox or CSS Grid for layout. Tables are the only layout mechanism that renders consistently across all major email clients.

This signature uses a single top-level three-column table:

```
[Photo 100px] [spacer 20px] [1px separator] [spacer 22px] [Info column 457px]
```

Total: 100 + 20 + 1 + 22 + 457 = 600px

The contact detail section uses a further nested two-column table inside the info column:

```
[Label 20px] [Value — auto width]
```

This label/value pattern creates a precise, organised contact layout that is distinct from all other projects in this portfolio. Every table uses `cellpadding="0"`, `cellspacing="0"`, `border="0"`, and `role="presentation"`.

---

## 6. Inline CSS Approach

Gmail removes `<style>` blocks entirely. Outlook applies only a limited subset of CSS from style blocks and ignores most class-based selectors. Inline CSS — applied directly via the `style` attribute on each element — is the only reliable approach that survives the rendering pipeline of every major email client.

Every font, size, colour, line-height, and padding value in this signature is declared inline. No class names or IDs are used within the signature code itself.

---

## 7. Outlook Compatibility Considerations

| Challenge | Solution |
|-----------|----------|
| Background colours on `<td>` being stripped | Both `bgcolor` HTML attribute and `background-color` inline CSS applied to all coloured cells |
| 2px gold accent bar collapsing | `height="2"` attribute on `<td>` + `font-size: 0; line-height: 0; mso-line-height-rule: exactly` in CSS |
| 1px separator collapsing | Same approach as above with `height="1"` |
| Default link colour overrides | `color` and `text-decoration: none` set inline on every `<a>` element |
| Font inheritance not cascading | `font-family` and `font-size` declared on every text-bearing element individually |
| Table column drift | Explicit `width` attributes set on every column `<td>`, summing exactly to container width |
| Spacer cells collapsing | `font-size: 0; line-height: 0; mso-line-height-rule: exactly` on all spacer cells |
| Italic rendering | `font-style: italic` applied inline on the tagline cell — reliable in all modern clients |

---

## 8. Image Compatibility Considerations

### Profile Photo
The agent photo uses a public HTTPS placeholder (`placehold.co`) for portfolio demonstration. In production, this should be replaced with the agent's hosted headshot served over HTTPS.

Every image in this signature includes:
- `src` — absolute HTTPS URL
- `alt` — descriptive fallback text ("Olivia Reynolds — Senior Real Estate Consultant")
- `width` and `height` — explicit pixel dimensions prevent layout reflow when images load
- `border="0"` — removes default link border in older clients
- `style="display: block;"` — prevents phantom space beneath image in some clients

### When Images Are Blocked
If the recipient's email client blocks remote images (common in corporate Outlook environments), the following information remains fully visible:
- Agent name (in the info column)
- Job title
- Company name and tagline
- All contact details
- CTA and social links

The alt text provides a text fallback within the image area itself. The signature is **fully readable without any images**.

---

## 9. Clickable Contact Elements

| Element          | Protocol   | Destination |
|------------------|------------|-------------|
| Phone            | `tel:`     | `tel:+13055550176` |
| Email            | `mailto:`  | `mailto:olivia@northcorealestate.com` |
| Website          | `https://` | `https://www.northcorealestate.com` |
| View Properties  | `https://` | `https://www.northcorealestate.com/properties` |
| LinkedIn         | `https://` | `https://www.linkedin.com/in/oliviareynolds` |
| Instagram        | `https://` | `https://www.instagram.com/northcorealestate` |

Default browser/client link styling (blue underline) is suppressed by applying `color` and `text-decoration: none` directly inline on every `<a>` element. This is the only method that works reliably across Outlook, Gmail, and Apple Mail simultaneously.

---

## 10. Mobile Readability Considerations

The contact section uses a two-column label/value table rather than placing all information in a single long horizontal line. Each row contains short, readable content:

```
T   +1 305 555 0176
E   olivia@northcorealestate.com
W   northcorealestate.com
    Miami, Florida
```

This stacked structure wraps gracefully on narrower screens and avoids the risk of contact information being cut off or running off-screen on mobile devices.

The profile photo is fixed at 100×120px and will not reflow. At very small screen widths, the signature will scale proportionally or scroll horizontally — standard expected behaviour for HTML email signatures. No media queries are required for the signature to remain functional and readable.

---

## Portfolio Distinction

| Project | Identity          | Palette              | Photo | Accent Style           |
|---------|-------------------|----------------------|-------|------------------------|
| 01      | Corporate         | Neutral              | No    | Corporate block        |
| 02      | Minimal Creative  | Warm white/grey      | No    | None — white space     |
| 03      | Tech Developer    | Cool blue/slate      | No    | 3px left blue bar      |
| **04**  | **Real Estate**   | **Warm beige/gold**  | **Yes** | **2px horizontal gold rule + labelled contacts** |

---

## File Structure

```
04-Real-Estate-Signature/
├── index.html      — Complete signature with browser preview wrapper
├── README.md       — This file
└── assets/         — Reserved for hosted agent photo and any future assets
```

---

## Production Checklist

Before delivering to client:

- [ ] Replace `placehold.co` photo URL with actual hosted agent headshot (HTTPS)
- [ ] Confirm all phone, email, and website links are correct
- [ ] Test in Outlook Classic, Outlook New, Gmail, and Apple Mail
- [ ] Verify images display correctly and alt text appears when blocked
- [ ] Check that `View Properties` URL points to the correct listings page
- [ ] Confirm LinkedIn and Instagram profile URLs are accurate

---

*Part of a professional HTML Email Signature Development Portfolio.*
*All names, contact details, company names, and URLs are fictional demo data.*
