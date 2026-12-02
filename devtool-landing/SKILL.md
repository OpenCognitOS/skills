---
name: devtool-landing
description: Structure and copy for landing pages of developer tools, CLIs, libraries and desktop apps - show the product, earn trust, make install easy. Use when building or reworking a landing page, product page or README intro for a technical product.
---

# Developer tool landing page

Developers decide in seconds and distrust marketing. A good dev-tool page shows the real product, says plainly what it does and makes trying it trivial.

## Page structure

1. **Hero**: one sentence what it is and for whom, one sentence what it does differently. Primary action is **install or download**, not "Book a demo". Show the real product right there: a screenshot, a terminal recording or a live demo.
2. **Install in one line**: `npm i …`, `brew install …` or the download button for the visitor's OS (detect it). Make the command copyable.
3. **What it does**: 3–6 features, each shown with the product (screenshot, code, animation), not with an abstract icon.
4. **How it works**: the architecture or flow in a small diagram or 3 steps. Developers want to know what runs where.
5. **Trust**: open source link and stars, license, what data leaves the machine, who builds it. Real numbers only.
6. **Pricing**: plain table, what is free, what costs money, no hidden "Contact us" for normal plans.
7. **FAQ**: the objections people actually have (security, platforms, lock-in, offline use).
8. **Closing**: repeat the install action.

## Copy rules

- Name concrete things: commands, file names, supported platforms, versions.
- No hype words (revolutionary, seamless, supercharge, unleash). No invented user counts.
- Say what it does **not** do or where it is limited. It builds trust.
- Code examples must run as written.

## Visual rules

- The product is the hero image. Generic 3D blobs and stock photos read as "nothing to show".
- Dark mode is expected; check both themes if the page supports them.
- Monospace for code and commands only.
- Load fast: developers notice a 3 MB hero video.

## Checklist before shipping

- [ ] Hero shows the real product
- [ ] Install or download works in one click/command for each platform
- [ ] Every feature claim is true in the current release
- [ ] Links to repo, docs, changelog and license work
- [ ] Page works on mobile and without JavaScript-heavy effects
- [ ] Meta title, description and share image are set
