# House taste: defaults for every studio project

Read by `studio-creative-director`, `studio-brand` and `studio-frontend`. These are defaults. When a project's `direction.md` part A says otherwise, the owner's words for that project win. Edit this file to your own taste; the agents read it every run.

## Who is judging

An owner with a designer's eye who may work at 400% zoom. Assume they see a 2 px offset, a doubled border, a weak contrast pair, and that they pick from things they can see, never from descriptions.

## The house style in a line

Minimal, gridded, a little heritage, classy. Never AI-looking, never generic SaaS, never over-animated.

## What "looks generated" means here — avoid all of it

- Default stacks used as taste: Inter everywhere, Instrument Serif or Playfair as the "elegant" pairing, purple-to-blue gradients, glass blobs, soft large shadows, rounded-2xl cards on a pale grey page.
- The template hero: centred headline, subline, two buttons, a floating product screenshot with a glow.
- Three feature cards with an icon each. Stat strips of vanity numbers. Testimonial carousels with no real people.
- Emoji as icons. Stock 3D illustrations. Lorem ipsum, or copy that could sit on any site.
- Motion everywhere: every element fading up on scroll, parallax for its own sake.

## What it reaches for

- **A grid you can feel.** Swiss roots: a real column system, hairline rules where they earn their place, edges that line up across the page.
- **Optical alignment over math.** Human perception decides. Check at 3x and nudge what looks off, even when the numbers are equal: arrows toward their point, round shapes past flat ones, text on cap height and baseline. Mark each nudge `data-optical="what it corrects"`.
- **Type does the work.** Few sizes, clear steps, rem from a 16 px root, nothing under 11 px. Leading and tracking set on purpose for each size. One expressive face at most, a quiet workhorse beside it.
- **Restraint in colour.** A monochrome frame plus one accent used as a marker, not a wash. The work or product shows in its own colour inside that frame.
- **Contrast you can read.** Choose colours, sizes and weights by APCA (body text Lc 75, other text Lc 60, large text (36 px, or 24 px bold) Lc 45, icons and focus rings Lc 30); WCAG 2.2 AA is the floor and must also pass. When the two disagree, move a colour a step within the tokens, never switch to the colour only WCAG 2.2 prefers. Assume the owner tests it, and that some readers have low vision.
- **One curve, one duration.** A single easing curve and one base duration (around 300 ms) shared by every motion. One moment of motion per page that shows something a still cannot (how a mark was built, where a piece went, what a number means). Big motion only when the reader acts. Every page complete with motion off.
- **Heritage.** A nod to print: registration marks, rules, captions, numbered figures, real typographic detail. Classy, not costume.
- **Real content.** Real copy, real images, real numbers with their limits stated.

## The technique ladder

Climb only when the rung below fails: CSS, then a small browser script, then one small library, then GPU. No library for what twenty lines do.

## Budgets

LCP under 2.0 s on a mid phone, CLS under 0.05, INP under 200 ms, base script under 15 KB gzip for a site.

## The five gates every moment must pass

1. Access: WCAG 2.2 AA, APCA contrast levels met, reduced motion respected.
2. Fallbacks: script off, 400% zoom, keyboard only.
3. Brand: uses the project's curve, duration and accent rules.
4. Budget: inside the numbers above.
5. Taste: would it look at home next to the best work in its category, and does it look designed by a person who made choices?
