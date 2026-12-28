# Master Prompt — Taushik Portfolio Review Fixes

You are editing the existing Next.js portfolio in this repository. Complete the reviewer-requested changes with the smallest possible code diff.

## Target and source of truth

- Target website: https://taushikportfolio.vercel.app/
- Repository: https://github.com/tnex0734-ops/PORTFOLIO
- Working branch: portfolio-review-fixes
- Framework: Next.js, React, TypeScript, Tailwind CSS, Framer Motion.
- The current website is an editorial / paper-inspired portfolio with warm pale-pink paper, deep ink, vivid red accents, oversized display typography, thin borders, hand-drawn details, poster artwork, and subtle motion.
- The current target is the simpler “Tools I Use” portfolio. Do not copy the separate orbit/laptop layout from taushikux.vercel.app.

## Non-negotiable design direction

Preserve the existing visual language and layout. Do not redesign the website, change its palette, replace typography, restructure sections, add new sections, change navigation, alter project cards, replace poster artwork, or introduce a new component library. Keep animations and spacing unless a specific fix requires a small adjustment. The result should look like the same portfolio, simply more polished and responsive.

## Reviewer checklist and implementation status

### 1. PrepBlitz launch destination — still needs the real published URL

The current source contains a Lovable preview destination:
https://id-preview--c1e34932-22ce-4676-86af-7f1ab15467b7.lovable.app

Replace it in src/lib/content.ts only after the owner supplies the actual public, published PrepBlitz URL. Do not guess a Lovable slug, use the preview link, invent a Vercel URL, or link to a login page. After replacing it, verify that the link opens the published app without requiring the visitor to sign in to the builder. Keep the existing project card and "Launch app" treatment.

Required value before this item can be completed:
[INSERT VERIFIED PUBLISHED PREPBLITZ URL]

### 2. Tool brand logos — inspect, preserve and verify

The target website already renders tool marks through src/components/BrandIcon.tsx. The existing component has distinct mappings for Figma, GPT, Lovable, Miro, Next.js, Claude, Canva, and Antigravity, plus the other tools used in this portfolio. Verify the actual rendered icon for each requested brand at desktop and mobile sizes. Do not replace all icons with a generic triangle, placeholder glyph, or identical icon. Retain the existing brand assets and custom paths where they are already correct. Do not change the current tool list or poster artwork unless a concrete mismatch is found in the target build.

### 3. Mobile heading fit

The Experience heading has been given an opt-in compact mobile size through the mobileCompact prop in src/components/SectionHeading.tsx. Keep the change scoped to Experience; do not globally shrink all section headings. Check at 390px and 320px viewport widths. Ensure the full word is visible, no clipping or horizontal overflow occurs, and desktop/tablet sizes remain unchanged.

The target taushikportfolio website currently has no Achievement section or Achievement heading. Do not invent or add a new Achievement section just to satisfy wording from a review written for a different portfolio build. If this site later gains that heading, apply a similarly scoped mobile-only size adjustment.

### 4. Tools explanatory copy

The Tools I Use section now contains a concise sentence describing practical use rather than describing an animation:

“I use these tools to explore ideas, shape product experiences, build design systems, and bring thoughtful interfaces from concept to launch.”

Keep it directly beneath the existing heading/underline, using the site's current text colour, type scale, and spacing. Do not describe orbiting, animation, a workstation, or the motion of the icons.

### 5. BestPortfolio profile work history

The website's Experience section already lists all four entries. The external BestPortfolio profile is not part of this codebase. Use the copy-ready entries in BESTPORTFOLIO_WORK_HISTORY.md to populate that profile. Do not claim the external profile has been updated unless it is actually updated through an authenticated, supported workflow.

## Work history to enter

Use the exact employer, role and date values in BESTPORTFOLIO_WORK_HISTORY.md. Preserve the same wording consistently with the live portfolio unless the profile requires a different date format.

## Quality assurance

Before considering the work complete:

1. Run npm run check and npm run build.
2. Review the diff and confirm only the targeted files and requested documentation changed.
3. Open the deployed preview at 390px and 320px widths; inspect the Experience heading and Tools section.
4. Verify each requested tool uses its own identifiable mark in the actual rendered page.
5. Verify PrepBlitz opens the real public app after the verified URL is inserted.
6. Confirm all four work-history entries are present in the website and then separately confirm they were entered in the external profile.
7. Confirm no unrelated layout, colour, type, illustration, animation, or content regressions were introduced.

## Current changes already made on this branch

- src/app/page.tsx: added the concise tools-use sentence; opted the Experience heading into a compact mobile size.
- src/components/SectionHeading.tsx: added the optional mobileCompact prop so heading sizing can be changed only where requested.
- .github/workflows/export-source-bundle.yml: exports the full repository (including static assets) as a GitHub Actions ZIP artifact when a pull request targets master.

Do not deploy or merge while the PrepBlitz destination remains the Lovable preview URL. First obtain and verify the actual published URL, complete the replacement, run checks, then submit the changes for final review.
