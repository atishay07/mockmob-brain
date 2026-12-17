# Design decisions: the home page's hero cards, colleges strip and "one place" dock (18 Dec 2026)

Branch `design/1217-glass`, commits b3beeb184, 898db4f08, ec8f67cdb. Preview only; not live. Written by the owner's agent (Claude Fable 5.2). The owner signs off; the scores below are a checklist, not proof.

## User task
A school-leaver who lands on the home page wants to know in a few seconds what MockMob gives and whether it looks worth trusting with CUET prep. The six cards under the hero film each name one feature and link to where it lives on the page. The one primary action stays the hero's "Sign up free" key; the cards are second.

## What the owner asked (LK442)
The first cards were "very rudimentary ... basic, generic AI stuff"; "so refined that it should look real"; "38:11: what even is that?"; Compass as the brass compass on a map; no black box round the colleges; "one place" weak on a phone; "every asset ... inside a card ... should look very distinctive, very clean, and very premium".

## Alternatives considered
1. **Keep the drawn pieces and polish them** (thinner dial, smaller type). Rejected: the fault was the kind of drawing (chunky stand-ins), not its finish.
2. **The brand's 3D objects alone on each tile** (prototype A). Kept in part: he likes the objects, but he also said the working previews were clearer.
3. **Product pieces at a real widget's scale, with the brand's objects resting on them** (built). Each tile shows the real product moment in small exact type, and the wide tiles carry one physical object (the pencil, the compass); Mobi looks over his tile's edge.
4. **A glass key in each tile's corner** (tried in the prototype, removed): six identical circles covered figures and read as filler. Glass stays on what floats over the page.
5. **Mocks as a labelled exam timer.** Rejected: a timer does not say "unlimited". A pile of fresh papers does.

## Reasons and evidence
- Show the product itself, not an unrelated picture, when proving usefulness (research brain rule 27; T007, T009 as cited there). [I]
- Numerals with units and a readable comparison (rule 29): "50 questions", "60 minutes", "22/50", "3 of 10 cleared at 890", "-18", "-28". Every figure is one the page already shows and is held to its source by `heroShelf.test.mjs` (rule 5: nothing invented).
- A distinct art direction, not default gradients or glass (rule 26): paper, ink, one volt detail a tile, the brand's own renders.
- Motion with a purpose and a reduced-motion path (rule 31): one arrival as a tile comes into view, a press answer, nothing loops.
- Dark only for what is Pro: the mocks tile is the Pro feature and carries the Pro card's seal. This answers his "what purpose" question for the one dark tile that remains. [I]
- The colleges strip is his own earlier version restored.
- "One place" on a phone: frequent controls stay in sight rather than behind a sideways scroll (rule 10; S014): all six tools are visible in one dock.

## Trade-offs and open assumptions
- The pieces' inner type is 8.5 to 12 px. It is decoration (hidden from a screen reader; the link's name and line carry the meaning), but a low-vision reader cannot read the pieces themselves.
- In the dock, five tools are shown by their desk object alone until chosen (their names stay for a screen reader). The demo plays through all six, naming each in turn. If he finds the objects unclear, the fallback is two rows of three named keys.
- The sample figures are the page's own sample mock; the tiles do not label them as a sample (the landing checklist forbids "illustrative" fine print there).
- Assumed, not known: that he reads the one dark Pro tile as purposeful; that the brass compass on a contour map is the "other screen" he meant (his 17 Dec words point to prototype A's compass).
- About 113 KB of new files (four pictures about 60 KB, one 52 KB SVG mask); not measured on a phone.

## Pictures
`wt-1217-design/tmp/1218b/out/`: owner-cards-phone.jpg (before and now), owner-cards-daynight.jpg, owner-cards-desktop.jpg, owner-upper-phone.jpg (colleges and "one place", before and now).

## Verification
Headless Chrome on the dev server: the shelf at 320, 360, 390 (Day, Night), 768, 1024 (Night), 1440, and the five-tile case; no sideways scroll; a real tap on each tile and on each dock key; hover on each tile; reduced motion; the arrival sampled frame by frame on a light copy of the markup. Tests: heroShelf 11 of 11; landing set 441 of 444 and test:app 1796 of 1801 (every failure is one main already has); eslint clean. The preview's HTML was read after the build: six tiles, the four pictures, no college board.
Not verified: a real phone, an iPhone, Safari, Firefox, a screen reader, text zoom, frame pacing on a cheap phone.

## The 12-part anti-slop test
1 identity with the logo hidden: yes. 2 one primary action: yes (the hero's key; tiles are links). 3 true content: yes, test-held. 4 hierarchy at first scan: name, then piece. 5 intentional composition: yes. 6 typography by role: yes (NTA's Arial only on NTA's screen). 7 every state: hover, press, focus, reduced motion, Night, five tiles, a tile with no sample; no loading or error state applies beyond the pictures' reserved boxes. 8 accessible interaction: links named in words, pieces hidden, focus ring, large targets; not tried with a screen reader. 9 no pseudo-evidence: no testimonials or counts invented; the sample is the page's own. 10 motion with a reason: yes. 11 one leading metric and a guardrail: NOT defined. 12 what would be better without this: the "MockMob Pro" seal line is the first thing to cut if the tile feels busy.

## Rubric (0, 1 or 2 each; a checklist)
Task fit 2, information architecture 2, content truth 2, readable hierarchy 2, visual specificity 2, accessibility 1, functional states 1, trust 2, intentional motion 2, performance 1 (unmeasured on hardware), responsive integrity 2, instrumentation 0. Total 19 of 24.
