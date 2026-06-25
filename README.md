# Abusara Jewelry (Adnan & Omar) — مجوهرات أبوسارة

Demo website built by **ARO Solutions** as an agency pitch.

| | |
|---|---|
| **Business** | Abusara Jewelry (Adnan & Omar) — مجوهرات أبوسارة (عدنان وعمر) |
| **Category** | Jewelry store |
| **Pitch type** | `site` |
| **Build date** | 2026-06-25 |
| **Demo URL** | https://aro-software.github.io/demo-abusara-jewelry/ |
| **Locale** | Arabic-first, full RTL (`<html lang="ar" dir="rtl">`) |

## About this build
A single-page, static demo (no backend, no build step) for a family-run jeweller in
Swefieh with a Khalda branch (4.9★, 141 reviews). Art direction: ivory/cream parchment,
classic warm gold, deep-emerald accent; timeless serif (Amiri) + graceful Kufi (Reem Kufi)
paired with Cormorant Garamond for Latin accents. The two-brothers heritage is the quiet
through-line.

### Sections (in order)
1. **Hero** — Arabic wordmark «مجوهرات أبوسارة», 4.9★ badge, primary CTAs
2. **نبذة (About)** — the Adnan & Omar family story
3. **المجموعات (Collections)** — six categories (engraved bracelets, engagement rings, bridal sets, chains, gifts, bespoke)
4. **المعرض (Gallery)** — three real store photos (`assets/photo-1…3.jpg`)
5. **ساعات العمل والموقع (Hours + Map)** — hours (open til 9 PM), two branches, Google Maps `<iframe>`, directions button
6. **تواصل معنا (Contact)** — prominent WhatsApp CTA, phone (tel:), Instagram
7. **Footer** — «صُمّم بواسطة ARO Solutions» + Khalili Jewellery portfolio proof + `Demo by ARO Solutions`

### Technical
- Mobile-first, designed at 375px, ≥44px tap targets, no horizontal scroll, `clamp()` fluid type.
- Tasteful 60fps motion (transform/opacity only): hero entrance, IntersectionObserver reveals,
  sticky condensing header, smooth-scroll nav, gentle gallery zoom + hero parallax.
  Fully `prefers-reduced-motion` safe.
- Local assets only (`assets/`), no hotlinking. No consent trackers, no localStorage-dependent core.

### Contact wired
- WhatsApp: `https://wa.me/962799070487`
- Phone: `tel:+962799070487`
- Instagram: `https://instagram.com/abusarajewelry`

---
Demo by ARO Solutions · https://aro.solutions
