# Hair Relaxer Landing Page — The National Injury Law Firm™, PLLC

Static HTML + CSS landing page for the chemical hair straightener / hair relaxer and cancer lawsuit, modeled on the firm's practice page:
https://nationalinjurylawfirm.com/practice-areas/chemical-hair-straightener-relaxer/

Built Dec 7, 2026 from the current framework (index-12/style-14 lineage) — HTML and CSS only, no PHP.

## Tone

Mature and trustworthy, with a slight feminine touch for the women this is for (mostly middle-age African American women who used hair relaxer products frequently for several years). Navy + gold, Georgia serif headlines, warm and dignified copy taken from the firm's own page. No graphic imagery, no hype.

## Palette (sampled from the rendered sample page, Dec 7, 2026)

| Role | Color | Source on the sample |
|---|---|---|
| Navy (headings, CTAs, footer) | #2D3072 | H1, header button, footer background |
| Darker navy (hovers) | #1E2148 | Darker shade of the sample navy |
| Solid gold (buttons, accents) | #AE9042 | "AVAILABLE NATIONWIDE" badge, Submit button |
| Brighter gold (gold text) | #D1A142 | Gold links, "CONTACT US TODAY" eyebrow |
| Near-black body text | #1D1E1D | Body text |
| Light warm off-white | #E5E3E2 | Faded courthouse-columns hero background |
| Light gray | #F1F1F1 | Form section background |
| Border gray | #E0DFDE | Light warm off-white/gray |

The hero is LIGHT (off-white with the sample's salon photo faded under a light overlay), not the framework's dark navy gradient. The "Do You Qualify" band and the closing CTA band are dark navy; the About and Time Limits bands are light.

## Branding converted to the sample's firm

- **The National Injury Law Firm™, PLLC** — header wordmark (text) + the firm's tagline "Feel The Power of Justice™" in gold italic script.
- Footer: firm name + "Based in Arizona" + "Helping Clients Feel The Power of Justice™ Nationwide."
- Footer disclaimer is the sample's own text, verbatim (the attorney-referral-service line).
- Copyright: "© 2026 The National Injury Law Firm™, PLLC. All rights reserved."

## Framework items carried over

- MTAA CIPA block (first in head), Meta Pixel 1238664640565416 + ViewContent.
- MTAA form embed `nf_3270a8a1b0e4425cb70e9f97f2fa5a3c`, formId 18 — this is the framework form, kept as the form placeholder (see below).
- Overflow form card (hangs past the hero) with the corrected flex fix: no fixed height on the card or frame, no height on the iframe (the embed's height attribute governs), 520px safety floor. Header phone rule carries `white-space: nowrap` (unused — the page is phoneless).
- Footer legal links are relative (`privacy-policy.html`, `disclaimer.html`), as on the framework.
- Stylesheet is `css/style.css?v=1`.

## Content (from the sample page, Dec 7, 2026)

- NIH 2022 study: 33,000+ women; frequent users (more than 4 times in the previous year) over twice as likely to develop uterine cancer. Display figure "2×".
- Chemicals evaluated for cancer risk: parabens, BPA, phthalates, cyclosiloxanes, formaldehyde, DEA, certain metals. Black women disproportionately affected.
- Over 9,000 plaintiffs (as of Aug 2024); MDL No. 3060, N.D. Ill.; Feb 2023 consolidated, Nov 2023 motion to dismiss denied (most defendants), 7,946 active cases as of Aug 2024, new plaintiffs can still join.
- Defendants named: L'Oréal USA, Dabur International, Namasté Laboratories, Strength of Nature, Strength of Nature Global, Godrej SON Holdings, House of Cheatham, PDC Brands, Parfums de Coeur.
- 5 qualifier cards from the sample's eligibility factors; 6 FAQ cards from the sample's questions.
- No filing-deadline date anywhere — the sample gives none, so the Time Limits section is general (state + diagnosis date). No date invented.
- The FAQ states plainly there are no hair relaxer settlements as of Aug 2024; the J&J $6.48B talc settlement is quoted as the sample states it (a talc example, not a hair relaxer figure).

## Dec 7 update — hero image (from the user's files)

Built from the user's updated files (`index-c3f01282.html`, `style-f1942ce2.css`),
which replace the Dec 7 morning delivery. His edits, kept as-is:

- Header logo is now the firm's image: `images/NILF-logo.webp` (370px wide).
  The file itself is NOT in this folder — he holds it; include it in `images/`
  when deploying, or the header logo will be broken.
- The hero trust badges (Free Consultation / 100% Confidential / No Fee
  Unless We Win) were removed.
- The MTAA form embed script was removed — `.form-frame` is now an empty
  placeholder. The form card, form fix, pixel, and CIPA block are untouched.
  Until a form is placed there, the hero shows a tall empty white card
  (the `.form-frame` 520px floor). The hair-relaxer multi-step form
  (`multi-step-form-hair-relaxer/`) or the MTAA embed can be wired in.

Hero image, added in the Denver Airport pattern: the uploaded portrait
(`Resilient_Portrait_in_Infusion_Care.png`, a woman in a headscarf resting
in an infusion chair) as a wide 16:9 crop, `images/hair-relaxer-hero-wide.webp`
(1254×705, top-anchored so the headscarf stays intact and the face sits
upper-middle). It sits in the left column below the headline and copy on
desktop (the form card spans both rows on the right) and below the form on
mobile, so the form stays near the top. The full portrait is kept as
`images/hair-relaxer-hero.webp`. Stylesheet bumped to `css/style.css?v=2`.

## Open items / placeholders

- **Form placeholder:** the MTAA embed is the generic framework form (formId 18). A hair-relaxer-specific multi-step form config (diagnosis, products used, years of use, etc., in the same pattern as the tobacco/Heltzer/overtime configs) can be built once the questions are confirmed — the embed stays in place until a lead endpoint is wired.
- **Logo:** the header now uses the firm's logo image `images/NILF-logo.webp` (his file — include it in `images/` when deploying).
- **Hero background:** the sample's own salon photo — https://nationalinjurylawfirm.com/wp-content/uploads/2024/08/hair-relaxer.webp — used as the faded hero background (a Black woman hairstylist straightening a client's hair). Swap the URL in `.section-parallax` to change it.
- **Parallax backgrounds:** the Qualify, About, Time Limits, and closing-CTA bands use `YOUR-IMAGE-URL-HERE` placeholders (the sample supplies no image for them).
- **Why section:** text-only — the sample supplies no team or attorney photo. A photo can be added in the Why section if the firm provides one.
- **Phoneless by design:** the rendered sample displays no phone number or street address anywhere (header, footer, homepage, Contact Us page) — only "Based in Arizona." If the firm has a number, add it to the header and footer.
- **Firm-name inconsistency on the sample:** the site itself uses three variants ("The National Injury Law Firm™, PLLC" / "The National Injury Lawyers™, PLLC" / "The National Injury Law Firm LLC") and carries a notice that it is "currently in development and under review" and "may contain inconsistencies." This page uses the header/footer/copyright name (The National Injury Law Firm™, PLLC) throughout.
- **No Disclaimer / Privacy Policy pages on the sample:** none are linked anywhere on the pages inspected, so the footer legal links are the framework's relative placeholders.

## Files

- `index.html` — the page (MTAA embed + pixel in head, form card in the hero).
- `css/style.css` — the framework CSS, colors only changed to the sample palette, plus the form flex fix and the appended Hair Relaxer rules (logo tagline, info card, FAQ cards).
- `images/` — empty; the hero image is the sample's URL, parallax images are placeholders.

## Deploy

Upload the contents of this folder (index.html, css/, images/) to the GitHub Pages repo root.
