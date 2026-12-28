# Review Change Log

Target: https://taushikportfolio.vercel.app/
Repository: tnex0734-ops/PORTFOLIO
Branch: portfolio-review-fixes

## Implemented in this branch
- Added a tools-use sentence under “Tools I Use”, replacing animation-focused explanatory copy with a description of actual workflow.
- Added an optional compact mobile heading mode and applied it only to “Experience”.
- Preserved the current visual style, content structure, palette, type system, poster artwork, and motion treatment.

## Already present in the target source
- The requested tool names have distinct mappings in src/components/BrandIcon.tsx (including Figma, GPT, Lovable, Miro, Next.js, Claude, Canva, and Antigravity). Verify the rendered marks before changing existing brand assets.
- The website Experience data already contains The Regiment, Acquiq, RamScript Private Limited, and UIUX Hyderabad, with roles and dates.

## Still pending
- PrepBlitz still points to a Lovable preview URL. Replace it only after the owner provides the real published app URL.
- The target website has no Achievement section/heading, so the Achievement mobile-heading item from the review for the separate taushikux build is not applicable here.
- BestPortfolio is external to this repository. Use BESTPORTFOLIO_WORK_HISTORY.md for manual entry; external profile changes have not been made.

## Verification status
- Source-level changes have been applied to this branch.
- A local dependency install, TypeScript check, production build, and browser QA have not yet been run in this environment.
