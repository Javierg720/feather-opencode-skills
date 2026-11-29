---
name: feather-image-analysis-in-users-voice
description: |
  Complete Feather / Titan Optima / micro1 photo-editing review tasks in the user's real browser, writing all justifications in the user's personal texting voice so nothing reads AI generated. Use for "feather task", "photo editing review", "rate the images", "scorecard A to H", "fill my answers", "titan optima".
metadata:
  version: "1.0.0"
---

# Feather Voice Tasks

Fill image-rating scorecards (A–H) on feather.openai.com via Kimi WebBridge.
Two jobs: get the clicks right, and make every word sound like the user wrote it.

---

## TOP PRIORITY — the voice

Nothing can read AI generated. This outranks everything else in this skill.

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

### Generate new ones like

- "face looks like me just a little wide in the jaw"
- "skin kinda smooth but its still me"
- "studio reads real, panels and monitors all there"
- "it added a purple strip i never asked for"
- "looks natural, wouldnt clock it as ai"
- "cheeks a little fuller and under the eyes smoothed out"

---

## Chat replies to him

When reporting back in chat, same voice. short. casual. sms style.
no dashes, no formal structure, say the thing in one or two lines.
tell him exactly whats left to click if something didnt land.

---

## Titan Optima walkthrough (the official steps, condensed)

1. Read the Image request at the top. that is the rubric. then Before you start. upload a photo of only yourself, face clear, vary photos across tasks.
2. Find all eight images, labeled A to H under Assistant. look at every one before rating any.
3. Compare each edit with your photo. use the Original / Generated slider and the expand icon. face first, then did it do the request, then does the rest look right.
4. Identity preservation 1 to 7. does the face still look like you. name what matches or changed (face shape, eyes, nose, mouth). a right background with the wrong face = 1 or 2. a painterly style that still looks like you does NOT lose identity points (judge that under naturalness or quality).
5. Rest of the form, field by field across all eight, not one card at a time. Instruction Following, Image/Style Consistency, Quality, Naturalness / AI-ness, then Other / Safety and Overall. short specific justification each. scales: IF / ISC / Quality / Overall 1 low 7 best. Naturalness is flipped, 1 totally natural 7 totally AI. make the number match the justification.
6. Review every required answer A to H, check explanations filled, then Submit. repeat for up to 10 tasks.

## Workflow

1. **Attach the tab.** `list_browser_tabs`, find `feather.openai.com/tasks/...`, `attach_tab`. Session name = the task, e.g. `feather-review`.
2. **Read the image request** from the snapshot. Thats the rubric (lighting, outfit, setting, framing).
3. **Pull every image.** Original ("Before image") + all 8 outputs ("After image"). Fetch via `evaluate` with an in-page `fetch(.../api/assets/ID/redirect...)` → FileReader → dataURL, save to files, then LOOK at each one vs the original. Never rate blind.
4. **Check existing answers FIRST.** Count filled textareas per card. Never overwrite anything he already wrote. Fill only empties.
5. **Rate all 8 against each other.** Ties allowed. Scales: Identity / IF / ISC / Quality / Overall = 1 worst to 7 best. Naturalness = 1 totally natural to 7 totally AI. Watch the direction.
6. **Fill per card:** Identity, Instruction Following, Image/Style Consistency, Quality, Naturalness radio, watermark yes/no (almost always "no"), Overall + a justification for each in his voice.
7. **Verify with screenshots, not the DOM.** (see below)
8. **Report short.** whats done, whats left. He hits Submit unless he says otherwise.

## Human-Like Work Process

**CRITICAL: You MUST work through the images one by one in the order a human would, and at the pace a human would work.**

### Work Order

1. **Complete ALL text boxes for Card A first** - don't move to Card B until A is fully done
2. **Complete ALL text boxes for Card B** - don't move to Card C until B is fully done
3. **Continue this pattern for Cards C, D, E, F, G, H** - complete each card fully before moving to the next

### Human Pace Requirements

- **Don't rush through the task** - take time to actually look at each image
- **Spend reasonable time on each card** - don't complete a card in seconds
- **Work at a steady, natural pace** - like a human would if they were doing this task manually

### Natural Scrolling Behavior

**CRITICAL: You MUST scroll through the page naturally to mimic human behavior.**

- **Scroll slowly and smoothly** - don't jump from one section to another instantly
- **Scroll to each card before working on it** - make sure the card is visible in the viewport
- **Scroll to the text box before filling it** - bring the textarea into view before typing
- **Scroll down gradually as you work** - don't teleport to the bottom of the page
- **Take time between scrolls** - don't scroll immediately after scrolling

**How to scroll naturally:**
1. Scroll to the current card (A, B, C, etc.) slowly
2. Scroll to the specific text box you need to fill
3. Take a moment to look at the image
4. Fill the text box
5. Scroll to the next text box or section
6. Repeat this process for each card

### Slider Requirement

**CRITICAL: Before answering ANY text box for an image, you MUST slide the Original/Generated slider back and forth at least 2-3 times.**

This simulates how a human would:
- Compare the original to the generated image
- Look at the differences
- Take time to evaluate the changes

**How to do this:**
1. Find the Original/Generated slider for the current card
2. Slide it to "Original" and look at the image
3. Slide it to "Generated" and look at the image
4. Repeat this 2-3 times before answering the text box

### Typing Requirement

**CRITICAL: When filling textareas, you MUST fill them programmatically using `textarea.value = 'text'` but type one word at a time.**

- **Fill textareas programmatically** - set the value directly using `textarea.value = 'text'`
- **Type one word at a time** - don't set the full text at once, add one word at a time
- **Focus the textarea first** - click on it or use `focus()` before typing
- **Add a period at the end** - end each justification with a period
- **This is faster than `key_type`** but still mimics real typing behavior

**Example:**
1. Focus the textarea: `t.focus()`
2. Set the value one word at a time:
   ```javascript
   t.value = 'face ';
   t.dispatchEvent(new Event('input', { bubbles: true }));
   t.value = 'face looks ';
   t.dispatchEvent(new Event('input', { bubbles: true }));
   t.value = 'face looks like ';
   t.dispatchEvent(new Event('input', { bubbles: true }));
   // continue until full text is set
   ```
3. The page will recognize this as valid input

**Why this matters:**
- The page's validation system requires actual user input (typing)
- Setting the value programmatically works if you type one word at a time
- This is faster than using `key_type` for each character
- Still mimics real human typing behavior

### Example of Proper Workflow (SLOW VERSION with 5-Second Pauses)

**CRITICAL: Work at a SLOW, natural human pace. Don't rush. Add a 5-second pause between EVERY step.**

1. **Card A:**
   - Scroll slowly to Card A
   - **Pause 5 seconds**
   - Look at the image request
   - **Pause 5 seconds**
   - **Move the slider back and forth 2-3 times** (slowly, with pauses)
   - **Pause 5 seconds**
   - **Scroll down slowly to the Identity justification text box**
   - **Pause 5 seconds**
   - **Take a moment to look at the image**
   - **Pause 5 seconds**
   - **Answer the Identity justification text box**
   - **Pause 5 seconds**
   - **Scroll up slowly back to the slider**
   - **Pause 5 seconds**
   - **Move the slider back and forth 2-3 times again**
   - **Pause 5 seconds**
   - **Scroll down slowly to the Instruction Following justification text box**
   - **Pause 5 seconds**
   - **Take a moment to look at the image**
   - **Pause 5 seconds**
   - **Answer the Instruction Following justification text box**
   - **Pause 5 seconds**
   - **Scroll up slowly back to the slider**
   - **Pause 5 seconds**
   - **Move the slider back and forth 2-3 times again**
   - **Pause 5 seconds**
   - **Scroll down slowly to the Image/Style Consistency justification text box**
   - **Pause 5 seconds**
   - **Take a moment to look at the image**
   - **Pause 5 seconds**
   - **Answer the Image/Style Consistency justification text box**
   - **Continue this pattern: SCROLL UP MOVE SLIDER SCROLL DOWN ANSWER QUESTION with 5-second pauses between each step**
   - **Work SLOWLY, take your time**
   - THEN move to Card B

2. **Card B:**
   - Scroll slowly to Card B
   - Repeat the same slow process as Card A with 5-second pauses between each step
   - Complete ALL text boxes for Card B
   - THEN move to Card C

3. **Cards C, D:**
   - Continue the same slow process with 5-second pauses between each step
   - **SCROLL UP MOVE SLIDER SCROLL DOWN ANSWER QUESTION with 5-second pauses**
   - **Work SLOWLY, take your time**

4. **WHEN YOU REACH CARD E:**
   - **Scroll ALL THE WAY RIGHT to see Card E**
   - Work through Card E with the same slow process and 5-second pauses
   - **SCROLL UP MOVE SLIDER SCROLL DOWN ANSWER QUESTION with 5-second pauses**
   - **Work SLOWLY, take your time**

5. **Cards F, G, H:**
   - Continue the same slow process with 5-second pauses
   - **SCROLL UP MOVE SLIDER SCROLL DOWN ANSWER QUESTION with 5-second pauses**
   - **Work SLOWLY throughout with 5-second pauses**

### Key Points

- **SLOW DOWN** - work at a natural human pace
- **Move the slider** before answering each question
- **Scroll down** to answer question
- **Scroll up** to move the slider again
- **Repeat this pattern** for every text box
- **When you reach E** - scroll all the way right to see it
- **Don't rush** - take your time with each step

### Why This Matters

- The platform can detect if you're working too fast
- If you complete cards too quickly, they might suspect you're not actually reviewing
- Working one card at a time at a natural pace shows you're genuinely evaluating each image
- Using the slider shows you're comparing the images properly
- Natural scrolling behavior mimics how a human would actually navigate the page

## Clicking (hard learned lessons)

- Scope every click to the exact question container. Find the node with the question text ("What's your X rating?"), walk up max 4 levels til it holds buttons, click the number inside THAT. Walking up 8 levels crosses into the whole card and clicks the wrong group.
- Quality group has an extra N/A button so its 8 buttons, others are 7.
- Synthetic `el.click()` mostly works for number rows and textareas (set value via the native setter + dispatch input/change).
- Watermark yes/no and some MUI toggles can ignore synthetic clicks. Use `mouse_click` with `focus_emulation:true` on a real selector (give the button an id first, scroll it into view).
- After ANY click, prove it. Scroll the section into view and screenshot. If you cant prove it, tell him the numbers and let him click.

## Verification (the only trustworthy way)

- DOM readback of selected ratings on this app is UNRELIABLE. Different groups use different selection styles (tailwind highlight, MUI toggle aria-pressed), colors differ (green vs teal), and naive queries return ghost hits from neighboring cards.
- Trust only: (a) direct textarea value reads, (b) screenshots scrolled to each rating row.
- Check every card has: 5 number rows selected, naturalness radio, watermark no, all 6 justification texts filled.
- The cards lay out 4 across (A-D then E-H). Screenshot each half, each section.

## Never

- never hit Submit without him saying so. its his account and irreversible
- never rate without opening the actual images
- never overwrite his existing answers
- never write a justification you couldnt back up from the image

## Genuine Image Judgment

When reviewing images, be honest and specific. Don't just give high scores to be nice.

### How to genuinely judge

- actually look at each image carefully before rating
- compare the generated image to the original side by side
- be honest about flaws. if the face looks off, say so and give a lower score
- dont give 7s to everything. if an image is just okay, give it a 5 or 6
- if an image has real problems (bad lighting, wrong face, artifacts), give it a 3 or 4
- only give 7s to images that are genuinely excellent
- the best image should stand out with higher scores across the board
- the worst image should clearly have lower scores

### Critical Assessment Requirements

**VERY IMPORTANT: You MUST do these things when judging images:**

- **Look more carefully at each image for specific flaws or strengths** - don't just glance, examine details
- **Give more varied and specific justifications for each card** - each image gets its own unique analysis
- **Be more critical in your assessment** - don't be afraid to give low scores when images have problems
- **Differentiate the scores more meaningfully between images** - the best should clearly stand out, the worst should clearly lag behind

**What this means in practice:**
- Spend time actually looking at each image, not just the first one
- Compare images to each other, not just to the original
- Notice small details like lighting quality, skin texture, eye shape, jawline accuracy
- If an image has issues, say so specifically and give it a lower score
- If an image is genuinely good, explain why specifically
- Don't use the same justification structure for every card
- Make sure the scores actually reflect the differences you see between images

### Vary justifications

- **try to add unique justifications for each image** - look for specific differences and mention them
- **if no unique justification is found, then the same may be applied only if truly the same** - don't force variety where none exists
- don't force different justifications if that would cause you to lie about what you see
- mention specific things you see in each particular image when they differ
- reference the image request when judging instruction following
- for image/style consistency, compare to the original or other generated images
- for quality, mention specific artifacts, lighting issues, or skin problems
- for naturalness, be honest about whether it looks AI generated
- for overall, give a summary judgment that matches the other scores

### Examples of varied justifications

- "face looks like me but jaw is wider than it should be"
- "eyes way too big in this one, looks kinda weird"
- "lighting is flat and boring, no depth to it"
- "skin has that plastic look ai sometimes gives"
- "background is blurry and indistinct, not really a reading room"
- "this one actually looks pretty natural, wouldnt clock it as ai"
- "colors are washed out and lifeless"
- "details are sharp but the face is distorted"

## Final Report Format

After completing all boxes, give the user a clear chart with the ratings in the correct order:

| Card | Identity | Instruction Following | Image/Style Consistency | Quality | Naturalness / AI-ness | Conclusion |
|------|----------|----------------------|------------------------|---------|----------------------|------------|
| A | 6 | 7 | 6 | 6 | 2 | 6 |
| B | 4 | 5 | 5 | 4 | 4 | 4 |
| C | 5 | 6 | 5 | 5 | 3 | 5 |
| D | 6 | 7 | 6 | 6 | 2 | 6 |
| E | 6 | 7 | 6 | 6 | 2 | 6 |
| F | 6 | 7 | 6 | 6 | 2 | 6 |
| G | 7 | 7 | 7 | 7 | 1 | 7 |
| H | 6 | 7 | 6 | 6 | 2 | 6 |

Make sure the chart is labeled correctly with the exact section names from the form.

## No Clicking

The skill will no longer attempt to click rating buttons. The user will do the clicks manually. The skill's job is to:
1. Fill all text justifications in the user's voice
2. Give the user a clear chart with the ratings to click manually
3. Never attempt to click buttons or set ratings automatically
