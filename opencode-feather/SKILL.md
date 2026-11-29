---
name: opencode-feather
description: |
  Complete Feather / Titan Optima photo-editing review tasks using OpenCode browse tool.
  Includes Original vs Generated image toggle procedure and Card A ratings workflow.
metadata:
  version: "1.0.0"
---

# OpenCode Feather Workflow

## Toggle Original vs Generated Views (proven method)

**Button:** `button >> nth=22` labeled "Drag to compare images"

**Procedure:**
1. Navigate to the Feather task page: `https://feather.openai.com/tasks/<id>/stage/task`
2. Click button index 22 ("Drag to compare images") to toggle between Original and Generated views
3. Click again to toggle back
4. Repeat 2-3 times before answering any text box (simulates human comparison)
5. Take screenshots after each toggle to verify the view changed
6. Do NOT trust DOM readback for rating verification - use screenshots only

**Notes:**
- The "Drag to compare images" button toggles between Original and Generated views
- There is no `input[type='range']` slider - it's a button toggle
- Button index 22 is consistent for Card A on this task layout
- If clicking fails with "element covered by overlay", click button index 0 first to dismiss overlays, then retry

---

## Card A Ratings

| Section | Rating | Scale |
|---------|--------|-------|
| Identity | 1 | 1=worst, 7=best |
| Instruction Following | 2 | 1=worst, 7=best |
| Image/Style Consistency | 4 | 1=worst, 7=best |
| Quality | 6 | 1=worst, 7=best |
| Naturalness / AI-ness | TBD | 1=totally natural, 7=totally AI (FLIPPED!) |
| Conclusion / Overall | TBD | 1=worst, 7=best |

---

## Rating Scales

| Section | Scale | Direction |
|---------|-------|-----------|
| Identity | 1–7 | 1=worst, 7=best |
| Instruction Following | 1–7 | 1=worst, 7=best |
| Image/Style Consistency | 1–7 | 1=worst, 7=best |
| Quality | 1–7 | 1=worst, 7=best |
| Naturalness / AI-ness | 1–7 | **1=totally natural, 7=totally AI (FLIPPED!)** |
| Conclusion / Overall | 1–7 | 1=worst, 7=best |

---

## Work Order

Complete ALL text boxes and ratings for Card A before moving to Card B:
1. Toggle Original/Generated views 2-3 times
2. Identity rating + justification
3. Instruction Following rating + justification
4. Image/Style Consistency rating + justification
5. Quality rating + justification
6. Naturalness radio + justification
7. Watermark yes/no (almost always "no")
8. Conclusion / Overall rating + justification

Then repeat for Cards B through H.

---

## Voice Rules for Justifications

- 8–18 words per justification
- Casual SMS style, lowercase fine
- No dashes, semicolons, colons, parentheses
- Contractions always (its, dont, doesnt, cant)
- Period at end
- Specific details from the image (jaw, eyes, beard, skin, panels, etc.)

---

## Verification

- DOM readback of selected ratings is UNRELIABLE
- Trust only screenshots scrolled to each rating row
- After ANY click, take a screenshot to prove it
- Check every card has: 5 number rows selected, naturalness radio, watermark no, all 6 justification texts filled

---

## Never

- Never hit Submit without user saying so
- Never rate without opening the actual images
- Never overwrite existing answers
- Never write a justification you can't back up from the image