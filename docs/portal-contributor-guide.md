# Portal contributor guide

The Multiverse portal is a static GitHub Pages experience with animated SVG assets and a reduced-motion fallback.

## Good contribution areas

- improve keyboard or touch interaction;
- improve SVG semantics or text alternatives;
- fix responsive layout issues;
- improve reduced-motion behaviour;
- document a visual-system component;
- strengthen the Pages quality gate.

## Before opening a pull request

1. Run the repository quality checks.
2. Test the portal at desktop and mobile widths.
3. Check that every changed SVG remains valid XML.
4. Verify that animation remains understandable with reduced motion enabled.
5. Confirm that internal links still point to the profile portal.

## Pull request evidence

Include:

- the user problem;
- the affected asset or page;
- browsers and viewport sizes tested;
- accessibility or reduced-motion considerations;
- a screenshot or short recording for visual changes.

Keep the portal cinematic but readable. Prefer focused changes that improve clarity, reliability, or accessibility over adding decorative motion alone.