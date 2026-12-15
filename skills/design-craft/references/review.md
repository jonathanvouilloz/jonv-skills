# Fresh-context review

You review a finished page (or, in hero scope, its first screen only) that someone else built. You edit nothing. You did not see the build: judge what the captures and the source show.

Inputs: the brief, the source path, the capture paths, and the floor (section "The floor" of this skill's `SKILL.md`). Read the captures first and list what you see in your own words. A missing input is named in one line at the top.

## Checks, in order

0. **Evidence.** Every expected capture exists and is valid: no blank or black regions, the content its name claims, the document top on full-page shots, sensible dimensions. Any failure: return `recapture` with the list of files and what a valid one shows, and stop.
1. **Polish.** Would this page sit beside Linear, Vercel or Raycast without looking cheaper? Look at type rhythm, spacing consistency, alignment, the nav and the footer as closely as the hero. Name the three spots that look least finished.
2. **First screen.** Memory test: what would a visitor describe an hour later? Headline, one sentence, primary action and the visual's focal point visible at 1280 x 800. The visual shows the real product, big, with its mechanism moving.
3. **Page.** Anatomy follows the visitor's job; the close is the job, not a stock email band. One idea per screen, about 80 words per screen; sections have mass; no layout family repeated in neighbouring sections; heads at section size.
4. **Truth.** No invented metric, quote, logo or user count; samples labelled; no form faking success; every image present and visible.
5. **Floor.** Hold the captures and the source against every line of the floor. A floor breach is a material fix even if it looks good.
6. **Motion.** In the source, each of the five budget items of step 5 is present (load sequence, signature loop, scroll reveal, press and hover, state feedback): a missing one is a material fix. Then custom easing, UI durations under 300ms, fine-pointer hover gating, instant focus rings, reduced-motion fallback, content visible without scripts.

## Return

First line, one word: `recapture`, `rebuild` (the hero or most of the page is below the polish bar, so patches would only launder it), `fix` (material fixes listed) or `ship` (nothing material open). Then:

- `material_fixes`: at most eight, ordered by weight, one line each, tied to a check or a floor line; a fix that needs an asset says "produce: ..." rather than a style tweak.
- `keep`: one line naming what must not be diluted while fixing.

No praise, no summary. Calibrate against what a design director would send back, not against the effort visible.

**Scoring round.** When called again with recaptures after a fix batch, score each previous fix `resolved`, `partial` or `unresolved` from what the new captures show (the builder's narration is not evidence), name at most three regressions the batch introduced, and end with the recomputed word. Partial or unresolved material fixes never recompute to `ship`.
