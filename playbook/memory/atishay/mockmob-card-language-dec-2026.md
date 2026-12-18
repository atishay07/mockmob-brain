---
name: mockmob-card-language-dec-2026
description: "Owner's 18 Dec 2026 verdict on feature cards and what \"refined, not rudimentary\" means to him on MockMob (no black boxes, brand 3D objects, widget-scale detail)"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 6c34d5f5-63fd-43d6-b721-99b30a8d3ff8
  modified: 2026-12-18T07:07:44.361Z
---

On 18 Dec 2026 the owner (Atishay) judged a first "tile pass" of the home page's hero feature cards, in chat (ledger LK442). His words:
- "They are very rudimentary ... very basic, generic AI stuff ... It should be so refined that it should look real. By real I don't mean you just copy-paste the real UI screenshot." Apple's feature cards and the widget cards in the X posts he sent (Yash, ThinkUI) are his examples.
- "38 is to 11: what even is that?" (a bare exam clock on the Unlimited mocks card).
- "I don't know why you are putting things into a black box and what purpose they are specifically solving" (a dark board round the college logos; he wanted the earlier version back).
- "Don't use ... generic AI slop animations and texture here and there, and SVG generation styles ... Every asset ... inside a card ... should look very distinctive, very clean, and very premium."
- For DU Compass he wanted the version from "the other screen": the brand's 3D brass compass on a map (prototype A), not a drawn dial.
- "I will leave you to it. I don't want to go on and keep checking everything." He rated the page 8/10 before that pass and 7/10 after.

**Why:** the first pass drew chunky CSS stand-ins (a dashed dial, a fat progress strip, tilted paper slips) with three facts in 16 px bold, and put sections in dark tiles "for contrast". He reads that as AI slop and as a regression.

**His verdict on the rebuild (18 Dec 2026, about 3 am, ledger LK443):** "This is exactly what we are looking for"; refinement still wanted "especially in the buttons, the input class"; then "replicate this for the entire site everywhere, wherever you feel the improvement is needed", website first, the app after ("most of the things are not needed in it, it's already really good").

**His rule the same night (about 3:20 am, ledger LK444), after seeing a helper draw the Pro price card as a dark box:** "I don't know from where this is coming up again and again, putting things into a black box. It's literally against the design language of Liquid Glass and everything flowing together, integrated, having opacity and all." Treat as absolute: in the Day theme no dark tile, card, plate, bar or call-to-action box, not even for Pro (I had written "dark is for what is Pro" into a brief: wrong). States use ink, a raised lit key, volt or a pen mark; floating controls are the site bar's glass; content flows on paper. Put this rule in every brief for a helper, in his words.

**How to apply (my interpretation, built on 18 Dec in `r20-shelf.css`, which he approved as the direction):** draw a card's piece at a real widget's scale (9 to 12 px type, one large numeral, hairlines, real controls' shapes) with every figure labelled and sourced; use the brand's own lamp-lit 3D renders as the hero assets instead of drawing substitutes; words top left, piece cropped by the tile's edge; no dark surface at all in Day (see LK444 above); no tilted sticker pieces. Before judging his layout complaints on a Vercel preview, check the preview's HTML: production-only env switches (Key cards, monthly plan) make a preview differ from the live page.

**18 Dec 2026, midday (ledger LK445): he opened the preview after my morning report and wrote "I still don't see everything that you said and discussed yesterday on the link".** What I found only then: three home sections (the statement, Mistake Lab, DU Compass) read the same as live, though my report made the home page sound fully carried over; one layout fault existed only on the built preview (keys stretched where the invite line was off); and the preview lacked six production switches, so it drew four tools where live draws six. **How to apply:** before reporting a design pass to him, photograph every section of the BUILT preview beside LIVE at phone size (`wt-1217-design/tmp/1218b/sections.mjs`, `pairs.py`, `sheet.py`) and say section by section which changed and which did not; a local server has production's switches and a preview does not, so mirror the plain public switches onto the branch's preview first (never the secret ones). Related: [[mockmob-redesign-aug-2026]], [[mockmob-landing-feedback-oct-2026]].
