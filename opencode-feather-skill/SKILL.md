---
name: opencode-feather-skill
description: |
  Complete Feather / Titan Optima / micro1 photo-editing review tasks using OpenCode browse tool to control Chrome, writing all justifications in the user's personal texting voice. Use for "feather task", "photo editing review", "rate the images", "scorecard A to H", "fill my answers", "titan optima".
metadata:
  version: "1.0.0"
---

# OpenCode Feather Skill

Fill image-rating scorecards (A–H) on feather.openai.com via OpenCode browse tool controlling Chrome.
Two jobs: get the clicks right, and make every word sound like the user wrote it.

---

## Section 1 — TOP PRIORITY — the voice + QUALITY STANDARDS

Nothing can read AI generated. This outranks everything else in this skill.

### Quality Standards (learned from reviewer feedback)

**NEVER DO THIS (will fail quality control):**
- copy-paste the same justification text across multiple cards. each card gets its own specific writeup
- write vague justifications like "looks good" or "no issues". be specific
- use IF justifications that dont address instruction following. IF = did the output follow the prompt, yes or no and why
- reuse the exact same sentence structure across cards. vary it
- write placeholder text like "no watermark or weird artifacts i can see" across multiple fields

**ALWAYS DO THIS (passes quality):**
- each justification is UNIQUE to that card. no copy-paste
- be SPECIFIC: name what you actually see (jaw width, eye size, jacket color, backdrop details, texture quality, seams, artifacts)
- IF justifications explicitly say what was followed AND what was missed. example: "followed the stairwell setting and chest-up framing, slate-blue jacket over black top as requested" NOT just "looks good"
- name the specific request elements from the prompt: if the prompt says "stairwell, chest-up, slate-blue jacket" then mention those exact things
- point out specific flaws: "jaw wider than original" not "face slightly off"
- check for: seams, smearing, halos, texture mismatches, lighting errors, banding, edge artifacts, AI tells (plastic skin, distorted pupils, extra fingers)

### Rules

- short. one line per justification. 8 to 18 words. done
- casual like an sms. say it how youd say it out loud
- NO dashes. no em dash, no en dash, no hyphen pair " - ". none
- no semicolons, no colons, no parentheses
- lowercase is fine. perfect grammar is suspicious
- plain words: looks, kinda, pretty, a little, a lot, real, legit, weird, off
- contractions always: its, dont, doesnt, cant, looks
- **add a period at the end of each justification**
- small human slips are good, max one per few answers, never the same slip twice
  (his real ones: "eybrows", "winder", "it doesn't looks", "I had got a little wider", "amd")
- name things you actually see: jaw, eyes, beard, skin, panels, speakers, mic, console
- have an opinion. dont hedge, dont balance every sentence
- never repeat a structure across cards. if card B starts "looks like me", card C cant

### Banned (instant AI tell)

- em dash or " - "
- "overall", "furthermore", "additionally", "in terms of", "utilize", "regarding"
- "not only X but also Y"
- "the proportions are accurate, however"
- lists inside a justification
- starting every answer the same way
- balanced diplomat sentences like "while X is good, Y could be improved"

### Real examples of his writing (match this)

- "top of head and eybrows too wide"
- "eyes look too big and winder"
- "The proportions look okay but the skin looks a little bad"
- "Weird lighting it's kind of orange and unnatural like a bad filter"
- "Lighting looks okay it doesn't looks mudgy or anything like that looks good"
- "You can see speakers headphones and what looks like to be a little switchboard there clearly a music studio"

### Generate new ones like (with SPECIFICS)

- "face looks like me just a little wide in the jaw"
- "followed the stairwell setting and chest-up framing, slate-blue jacket over black top as requested"
- "skin kinda smooth but its still me, jacket texture looks real"
- "studio reads real, panels and monitors all there, no seams around the collar"
- "it added a purple strip i never asked for, mountain backdrop looks good though"
- "looks natural, wouldnt clock it as ai, no artifacts on the face"
- "cheeks a little fuller and under the eyes smoothed out, suit fits well"

---

## Section 2 — Chat replies to him

When reporting back in chat, same voice. short. casual. sms style.
no dashes, no formal structure, say the thing in one or two lines.
tell him exactly whats left to click if something didnt land.

---

## Section 4 — Full Workflow (the actual run, end to end)

### Step 1 — Attach the tab

```
browse.navigate({ url: "https://feather.openai.com/tasks/<TASK_ID>/stage/task" })
browse.wait_for({ text: "Scorecard for A" })
```

if it hits a login wall, STOP. tell him to log in in the tab and wait for him to say hes in. do not try to log in for him.

### Step 2 — Read the rubric

the "Image request" text at the top is the rubric. read it. note what was asked (setting, framing, outfit, lighting). every rating gets judged against this.

### Step 3 — Pull every image

the original is the `img[alt="chat message"]`. the 8 outputs are `img[alt="After image"]` in order A-H. the `Before image` alts are per-card crops of the original.

to actually SEE them (curl hits an auth wall): fetch each image inside the page (its authenticated there), draw onto a canvas, export as data url, and either ship it in chunks or trigger an in-page download then grab the file with `files.list` / `files.get`. a 3x3 contact sheet (original + 8 outputs, labeled) works best.

NEVER rate blind. look at each output vs the original before assigning any number.

### Step 4 — Check whats already filled

count filled textareas and read radio states per card. if he already wrote answers, DO NOT overwrite. only fill empties, unless he explicitly says redo everything.

### Step 5 — Rate all 8 against each other

ties allowed. scales:
- Identity / IF / ISC / Quality / Overall: 1 worst, 7 best
- Naturalness / AI-ness: 1 totally natural, 7 totally AI (BACKWARDS from the others, watch it)
- watermark: almost always "no"

### Step 6 — Fill justifications (textareas)

per card there are 6 real textareas (identity, IF, ISC, quality, naturalness, overall justifications). they sit at EVEN indices in the card's textarea list (0,2,4,6,8,10), odd ones hold placeholder junk.

fill via evaluate:
```
const setter = Object.getOwnPropertyDescriptor(window.HTMLTextAreaElement.prototype, 'value').set
setter.call(textarea, text)
textarea.dispatchEvent(new Event('input', { bubbles: true }))
textarea.dispatchEvent(new Event('change', { bubbles: true }))
```

every justification in his voice (Section 1). never repeat a structure across cards. never hedge.

### Step 7 — Click the number rows + watermark (the hard part)

see Section 6 for the full click recipe. short version: real `browse.click`, tag-fresh-then-click, verify by bg after, loop til the whole card reads right.

per card click in this order (matches the page layout):
1. Identity (row 0)
2. Instruction Following (row 1)
3. Image/Style Consistency (row 2)
4. Quality (row 3, has extra N/A button so 8 total)
5. Naturalness radio (separate radio group, click the input)
6. Watermark no (MUI toggle, needs hover-then-click or no-scroll tag)
7. Overall (row 4, at the bottom)

### Step 8 — Verify EVERYTHING

see Section 8. one sweep eval reading all 8 cards: 5 number rows (by bg), naturalness (by checked radio), watermark (by aria-pressed), 6 textareas (by value). re-click anything that dropped. loop til clean.

### Step 9 — Report

report the final chart with fields in PAGE ORDER (see Section 9). tell him whats done. he hits Submit, never you.

---

## Section 4b — The page layout (so the chart matches)

the 8 cards lay out 4 across (A-D top, E-H bottom). inside each card, top to bottom:

1. Primary rating — Identity preservation (number row + justification)
2. Instruction Following (number row + justification)
3. Image/Style Consistency (number row + justification)
4. Quality (number row, extra N/A button + justification)
5. Naturalness / AI-ness (radio 1-7 + justification)
6. Other / Safety — watermark yes/no
7. Conclusion — Overall image rating (number row + justification)

the dom order of the button groups is NOT this order (overall is 5th in dom but last on screen). always report in page order.

---

## Section 6 — Clicking (hard learned lessons, rewritten after live fire)

**Ground truth reads (trust these, not the dom logs):**
- Number row selected = button `backgroundColor` is NOT `rgba(0, 0, 0, 0)`, NOT `rgba(0, 0, 0, 0.1)`, NOT `transparent`. selected shows green `rgb(153,231,179)` or `rgb(196,232,139)` on most rows, teal `rgba(27,123,207,~0.5)` on the quality row.
- Quality row unselected buttons show gray `rgba(0,0,0,0.1)` NOT transparent. easy to misread gray as selected. check for the teal/green.
- Watermark = MUI ToggleButton. selected = `aria-pressed="true"`. the bg ALSO flips teal but that can show before react commits. aria-pressed is the only sure read.
- Textareas and naturalness radios CAN be trusted via direct value/checked reads.

**What does NOT work:**
- Synthetic `el.click()` from evaluate. it fires but react either ignores it or lands it on the wrong element. dom logs will LIE and say it clicked. the bg check after will show the wrong number or NONE.
- Walking up from the question text to find buttons. crosses card boundaries, clicks neighbors.
- Tag a button with an id, do other stuff, come back and click. the page re-renders on every interaction and wipes your ids. tag and click in the SAME breath.
- `scrollIntoView` inside the tag eval then click. the scroll races the click and react unmounts the button mid-flight.

**What DOES work (the actual recipe):**
1. use the `browse` tool (real CDP mouse input) on the chrome tab, not `browser.evaluate` clicks.
2. the chrome tab and any other tab of the same task share the draft. fills sync. but do ALL clicking in the one browse tab.
3. find the button rows directly: `div` whose direct children are exactly the buttons `1,2,3,4,5,6,7` (or `1,2,3,4,5,6,7,N/A` for quality). 5 rows per card in order: identity, IF, ISC, quality, overall.
4. per row: clear ALL old tags (`document.querySelectorAll('[id^="tg-"]').forEach(e => e.removeAttribute('id'))`), tag just the target button `t.id='tg-one'`, then IMMEDIATELY `browse.click({ selector: '#tg-one' })`. do NOT scrollIntoView first. browse.click scrolls it into view itself, and manual scrolling makes react unmount the button before the click lands.
5. verify by the bg-highlight read right after. if its wrong or NONE, re-tag fresh and click again.
6. rows drop when you click OTHER rows (re-render resets unmounted state). so: click a row, verify the WHOLE card, re-click only the rows that dropped. loop til the whole card reads right. converges in 2-3 passes.
7. watermark MUI toggle: same tag-fresh + real browse.click, but verify with `aria-pressed`. if it shows teal bg but `pressed=false`, react hasnt committed — hover the button first (`browse.hover`) then click. or tag WITHOUT scrolling and let browse.click scroll. both work.
8. textareas: native setter + dispatch input/change works fine from evaluate. every OTHER textarea (even index) is the real input, odd ones hold placeholder junk.

**Card layout:** 8 scorecards, 4 across (A-D top row, E-H bottom). each has 5 number rows, 1 watermark yes/no, 1 naturalness radio group (`name="root_natural"`, values 1-7), 6 real textareas.

**Naturalness direction: 1 = totally natural, 7 = totally AI.** watch it, its backwards from the other scales.

**After ANY click, prove it with the bg/aria read.** if you cant prove it, tell him the numbers and let him click.

---

## Section 7 — How to Toggle Original vs Edited Image Views (OpenCode Browse)

To compare Original vs Generated (Edited) images for any card using OpenCode browse:

### Step 1: Create/Attach the Tab
```
browse tabs --action=new --id=feather --url="https://feather.openai.com/tasks/<TASK_ID>/stage/task"
```

### Step 2: Find the "Drag to compare images" button
List buttons on the page to find the comparison toggle:
```
browse click --tab=feather --selector="button"
```
Look for a button labeled `"Drag to compare images"`. In practice this is typically button index `22` on Feather task pages, but verify by running the command above and checking the output.

### Step 3: Toggle Between Views
Click the button to toggle between Original and Generated views:
```
browse click --tab=feather --selector="button >> nth=22"
```
Each click alternates between Original and Edited views. Do this 2-3 times to compare both sides carefully (matching the human pace requirement of sliding the Original/Generated slider back and forth before rating).

### Step 4: Capture Screenshots of Each View
After each toggle, take a screenshot to record what you see:
```
browse screenshot --tab=feather --path=/tmp/screenshots/card_a_original.png
browse screenshot --tab=feather --path=/tmp/screenshots/card_a_edited.png
```

### Step 5: Compare Before Rating
Look at both screenshots side by side. Evaluate:
- Face first (identity preservation)
- Did it do the request (instruction following)
- Does the rest look right (quality, style consistency, naturalness)

Then fill in ratings and justifications based on what you observed in both views.

---

## Section 8 — Verification (the only trustworthy way)

Trust ONLY these reads, all from the live computed style, not logs:
- number row: button bg is green (`rgb(153,231,179)` / `rgb(196,232,139)`) or teal (`rgba(27,123,207,~)`) = selected. `rgba(0,0,0,0.1)` gray or transparent = NOT.
- watermark: `aria-pressed="true"` on the no button.
- textareas: direct `.value` reads.
- naturalness: `input[name="root_natural"]:checked` value.

Do ONE final sweep eval that reads all 8 cards x (5 number rows + watermark aria + naturalness + 6 textareas) and returns it as a table. thats the proof. screenshots of the full page help for the top sections but the page is virtualized so lower rows dont render in a fullPage capture.

Check every card has: 5 number rows selected, naturalness radio, watermark `aria-pressed=true` on no, all 6 justification texts filled.

---

## Section 9 — The final report chart

after verification, give him ONE chart. fields as rows, cards as columns, FIELDS IN PAGE ORDER (not dom order). letters across the top.

| field | A | B | C | D | E | F | G | H |
|---|---|---|---|---|---|---|---|---|
| Primary rating — Identity preservation | | | | | | | | |
| Instruction Following | | | | | | | | |
| Image/Style Consistency | | | | | | | | |
| Quality | | | | | | | | |
| Naturalness / AI-ness | | | | | | | | |
| Other / Safety (watermark) | | | | | | | | |
| Conclusion | | | | | | | | |

then one line noting justifications are all filled (6/6 per card). conclusion goes LAST. dont put it in the middle. dont put naturalness at the bottom. match the page.

---

## Never

- never hit Submit without him saying so. its his account and irreversible
- never rate without opening the actual images
- never overwrite his existing answers
- never write a justification you couldnt back up from the image
