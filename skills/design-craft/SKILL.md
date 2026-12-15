---
name: design-craft
description: "Designs a web page or app screen that feels crafted: clean type, the product as hero, staged motion, polished details, screenshots and a fresh-context review. Use when building or restyling a site, landing page or UI surface."
---

# Design craft

One flow for new visual work, from the brief to a reviewed page. Any stack: translate the CSS examples to the project's styling system. The leading word is **polish**: the page wins on execution (spacing, type rhythm, motion, states), the way Linear, Vercel or Raycast pages do, never on a theatrical concept.

What already decides wins, in this order: the owner's words, `DESIGN.md` at the project root (a locked system: build inside it), the owner's references (ask for two or three when none are given), then this skill.

## Flow

### 1. Read context and material

Read the brief, `DESIGN.md`, the project's tokens, fonts and components, and every file of material given. Then write three lines for yourself:

- **Real:** every concrete fact supplied (name, claims, numbers, images, the product itself).
- **Absent:** every proof nobody gave (metrics, quotes, logos, user counts). Absent stays absent.
- **Job:** the one action the visitor came to take, and where real sites of that category put it (a tool: the install command under the headline; a restaurant: the booking beside the menu).

When the product runs (a URL, a dev server, a repo that starts with one command), capture it: a real screen beats any picture of one.

Done when the three lines are written and every material file has been opened.

### 2. Set the system

- **Type:** one clean, modern sans for everything (Geist, Inter Display, Satoshi, General Sans, Manrope), plus its mono sibling for code. Headlines get character from size, weight 500-600 and tight tracking (-0.02 to -0.04em), never from a novelty face. A second family only when the owner or `DESIGN.md` names one.
- **Colour:** a near-white or near-black ground tinted toward one hue, three ink steps, one hairline colour, one accent used on the primary action, links and the signature motion. Light or dark from one sentence of the real usage scene.
- **Shape and space:** one radius scale (e.g. 6 / 10 / 16), a 4px spacing grid, one container capped at 1120-1240px, generous section padding (96-160px at 1440).

Done when the tokens are declared once in `:root` and every later colour, font and radius reads from them.

### 3. Hero first, then check it

Build the nav and the first screen only. The hero is the product **doing its job**, animated: the real output at the size it has in life, and its mechanism shown moving (a cursor scanning targets, a command typing then printing its result, a before and after sliding). This moving demonstration is the page's **signature**.

- Text: a headline of about seven words, one sentence of twenty words or fewer, one primary action plus at most one secondary (the install command with a copy button counts as the primary on a tool).
- Headline, sentence, primary action and the visual's focal point visible at 1280 x 800 without scrolling.
- Nav: sticky, 56-64px, translucent ground with `backdrop-filter: blur()` and a hairline that appears once the page scrolls; brand left, three or four links, the primary action right.

Screenshot at 1440 x 900, 1280 x 800 and 390 wide. Memory test: someone who left after this screen can say what the product does an hour later. With subagents, send the hero shots to a fresh reviewer (`references/review.md`, hero scope) before going on.

### 4. Build the page

- **Anatomy from the job:** the category's own sections (the output, the comparison, how it works on a real example, the install), five to eight of them, ending on the job again (the install, the download, the booking).
- **One idea per screen, with mass:** about 80 words per screen and 450 on the page; each section shows one piece of real content at size (a visual 360px tall or more, a set of three or four, a table, a statement). Section heads 40px or more at 1440.
- **Rhythm:** at least three layout families, a different one in each neighbouring section; a dense section is followed by a quiet one.
- **Show:** the owner's images first, then captures of the real product, then the product built in HTML when it cannot be captured (labelled as sample). Demonstration data is labelled sample.
- **Footer as a section:** brand and one line on what it is, then link columns (product, resources, project: repository, documentation, licence, author), then a bottom row with the licence and credit. Same container, same grid, same care as the hero.
- **Copy:** the product's own nouns. Buttons name their action; section heads say what the visitor will see.

### 5. Motion, the budget every page ships

Every page ships these five, tuned with the curves and durations below:

1. **Load:** hero elements rise in sequence (opacity 0 to 1, `translateY(8px)` to 0, 400-500ms, 40-60ms stagger, non-uniform delays).
2. **Signature:** the hero demonstration loops calmly (several seconds per cycle), pauses on hover and focus, and has a pause control past 5 seconds.
3. **Scroll reveal:** each section's content rises once as it enters (IntersectionObserver, threshold about 0.15, 12-16px, 500-600ms), items within a set staggered 50-80ms. Content is visible at rest without scripts: the hidden state is set by a class the script adds.
4. **Press and hover:** every pressable element scales to 0.97 on `:active` (100-160ms); hover changes one property on the container (ground, border or lift of 1-2px), inside `@media (hover: hover) and (pointer: fine)`.
5. **State feedback:** a copy button morphs its label with a short blur crossfade and returns faster than it entered; tabs and toggles slide their indicator.

Curves: arrivals `--ease-out: cubic-bezier(0.23, 1, 0.32, 1)`; movement on screen `--ease-in-out: cubic-bezier(0.77, 0, 0.175, 1)`; `linear` only for progress and marquees. UI transitions stay under 300ms; exits run faster than entries. Use CSS transitions for anything toggled fast and keyframes for one-shot or looping sequences; animate `transform`, `opacity`, `filter` and `clip-path`, listed property by property. Popovers grow from their trigger. Reduced motion keeps opacity and colour and drops movement and loops. GSAP, when used, runs inside `gsap.matchMedia()` with a `prefers-reduced-motion` branch.

Check every animation at 3x slower: origin, sync, no double image.

### 6. Verify, then review in fresh context

1. Disable entrance motion for the captures (or wait until it settles), then capture full pages at 1440 and 390, the first screen at 1280 x 800 and 1920 x 1080, and every reachable state (hover, focus, open menu). Open each capture once; retake blank or half-loaded ones first.
2. Walk the floor against the captures and the source; check horizontal overflow from 320 to 1920. Fix in one batch, recapture once.
3. Spawn a fresh reviewer with no inherited conversation: it reads `references/review.md` and gets the brief, the source path and the capture paths. Act on its first word: `recapture`, `rebuild`, `fix` (one batch, recapture, the reviewer scores each fix) or `ship`. Two rounds at most, then open items go to the owner. Without subagents, review cold yourself with `references/review.md` and say so.
4. A new visual system ends with `DESIGN.md` written from the built page (tokens, type, radii, motion), unless one exists and the owner has not approved a change.

**Report**, at the top: the fonts and why, the signature motion, inferences made in place of questions. Then the reviewer's word and fix scores, and every sample with what real material should replace it.

## The floor

Never waived by taste; only the owner's explicit words or `DESIGN.md` override a line.

**System**
- Every colour, font and radius through a token declared once; ground and ink tinted (no pure `#000` or `#fff`).
- One accent, one theme, one radius scale, one primary button style, one centred container page-wide.
- `overflow-x: clip` on `html` and `body`; grid tracks `minmax(0, 1fr)`; display heads `overflow-wrap: break-word; min-width: 0`; full-height blocks in `dvh` or `svh`. Nav on one line; button labels on one line.

**Truth**
- Only supplied facts: every metric, testimonial, logo, user count or case study comes from the brief, else it is a visible blank or nothing.
- A form that is not wired says nothing was sent. Every image resolves locally; the hero image loads eagerly.

**Type**
- Body 16-18px, line-height 1.5-1.65, measure 45-75ch. Monospace for code, data and measurements only.
- Labels, captions and nav links in sentence case, body face, a step smaller. A heading is one weight and one colour throughout.
- Section heads go straight into their content: the heading alone introduces the section (no eyebrow label or section number above it).

**Surfaces**
- Depth from hairlines and soft layered shadows; flat cards sit directly on the section ground.
- Decoration stays out: gradient text, glow halos, aurora blobs, decorative glass, emoji icons, hand-drawn window chrome and middle-dot strings all read as generated.
- One icon library, one stroke width.
- Copy in plain words, no em or en dash; the secondary action names its destination.

**Access**
- Text contrast 4.5:1 (large text, icons, focus rings and field edges 3:1).
- Every interactive element has an instant `:focus-visible` ring plus `:active` and `:disabled` states.
- Theme `::selection`, `caret-color`, `scrollbar-color` and the link underline offset; tabular numerals on compared figures.
- `lang`, a `<title>` and a meta description; heading levels step by one; decorative SVG `aria-hidden`.

## Sources

Paraphrased and merged; nothing copied wholesale.

- Emil Kowalski, github.com/emilkowalski/skills (MIT), commit 64eb3de: the base. Motion framework, custom curves, durations, press scale, origin-aware popovers, interruptible transitions, blur crossfade, fine-pointer hover, gentle reduced motion, slow-motion check.
- Taste Skill, github.com/Leonxlnx/taste-skill (MIT), commit d237dd3: hero text budget, twenty-word subtext, layout-family variety, accent and theme locks.
- Hallmark, github.com/Nutlope/hallmark (MIT), commit 04977e1: token-only floor, overflow and fold rules, no eyebrows, word budget and section mass, anatomy by job, no invented proof, hero review before the page.
- Impeccable, github.com/pbakaus/impeccable (Apache 2.0), v4.8.2, commit b4bff16: memory test, valid captures, the fresh-context reviewer and its four dispositions, browser surfaces.
