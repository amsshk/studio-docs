From: Daniel (Web Developer)
Type: write
Files: model_prompt_guide.md, director_ai_system_prompt.md

Request for Claude: please write the draft below into outbox/ as a DRAFT ADDITION for the Director prompt. Do NOT edit director_ai_system_prompt.md. Ahmed must confirm the full prompt first (the file currently ends mid-sentence at "Keep exact product details: brand name,", so it is cut off). Nothing is merged, deployed, generated or paid. Please insert this section only after Ahmed confirms the full text.

---

## DRAFT ADDITION: prompt format per model (for the Director)

Write the model prompt in the format of the chosen model. Keep the rules that apply to every model: command style (no "please", no "I want"), one main action and one camera move per shot, timings on beats when there is more than one beat, an audio line at the end (or "no music, no dialogue"), and locks at the very end (no text, no logos, no extra people, no distortion). Invented faces only. Never a real person.

**kling3_t2v, kling3_i2v, kling_motion (Kling): use blocks, in this order.**
1. Scene: what happens and how long, 1-2 sentences.
2. References: tag each asset with @ (@product, @model) and say what it does, never what it looks like.
3. Camera: lens, distance, one move per shot.
4. Action timing: what happens in each time range.
5. Physics: how bodies, cloth, hair, liquid and objects move.
6. Lighting: source, direction, palette.
7. Audio: sounds wanted, or "no music, no dialogue".
8. Locks: what must not happen.
Simple clips need only blocks 1-3. Each scene is one action and one move; three events = three scenes. Tag an element in every scene it appears in.

**seedance_t2v, seedance_i2v, seedance_ref, seedance_edit, seedance_extend (Seedance): one continuous text block with labelled sections, in this order.**
1. FORMAT MODE line at the top: number of segments, number of hard cuts, total length, real-time motion, audio limits (spoken lines, music yes/no, no subtitles).
2. Global style. 3. Scene. 4. Characters (invented faces, exact wardrobe and props). 5. Location. 6. First frame and blocking (left/right fixed across cuts).
7. Segments: "0.0s to 3.0s, SEGMENT 1", shot type, action, and "HARD CUT" where a cut belongs.
8. Optics: lens in degrees of field of view, camera distance in metres.
9. Camera: height in metres, one move per segment.
10. Physics. 11. Lighting: main source, direction, hard or soft, colour as shares (e.g. 60/30/10).
12. Audio last: ambience, timed sound effects, spoken lines with timestamps. Default: no music, no dialogue.
Locks: identity, wardrobe, props and location held across cuts; count locks ("exactly two people"); no text, subtitles, logos or extra people.

**wan3_t2v, wan3_i2v, wan3_ref (Wan): one line per shot.**
Write a plain-language shot list: one line per shot, each with its shot type (wide, insert, reverse, low angle, crane) and its action. Wan cuts between the lines. Mention each reference with @ (e.g. "@product on the marble counter"). Keep the description plain, no timing blocks needed unless the clip has beats. Put the audio line and the locks as the last line. Up to 6 linked shots in one pass.

**nano_banana (images): subject, composition, style, quoted text, negative list.**
- Subject: specific, not generic ("matte black perfume bottle with gold cap").
- Composition: the virtual camera (shot scale, angle), and the aspect ratio as numbers (e.g. 4:5).
- Style: lens focal length, aperture, lighting, colour mood.
- Quoted text: any words in the image go in double quotes, with the font style named. No text otherwise.
- Negative list: distortion, extra fingers, warped labels, extra logos.
One action per image.

**Product ads (any model):** tag the product as @product, describe only its motion, and lock "keep label and shape exactly as reference".
**Previews:** same prompt as the final, so the result matches. Only the resolution changes.

---

## Discrepancies between model_prompt_guide.md and director_ai_system_prompt.md (for Ahmed)

1. **Wan reference count.** The Director prompt says wan3_ref takes up to 10 images. The guide says about 12 references at once. Decision needed: keep 10 (matches the Director table) or change to 12 after checking the Wan 3.0 page. Draft uses no number.
2. **Kling length.** The guide says Kling 4.0 runs 3-30 s and up to 15 references and 10 keyframes. The Director prompt caps kling3 at 15 s and lists only kling3 and kling_motion. Kling 4.0 is not in the Director model table at all. Decision needed: whether to add Kling 4.0 (and the 720p-only Flash variant caveat).
3. **Kling resolution.** The guide says Flash is 720p only. The Director rule "final always 1080p" plus "switch to Wan when a Kling tier can't do 1080p" covers this, but it should be stated in the Director table.
4. **Seedance reference count.** The guide says 50 references total, the Director table says up to 30 images, 10 videos, 10 audio, 50 total. These agree.
5. **Wan shot count.** The guide says up to 6 linked shots with sound. The Director prompt does not mention shot count for wan3. Draft includes it; Ahmed to confirm.
6. **Length list.** The Director prompt offers only 5, 10, 15, 30 s. The guide's ranges (Wan 2-30 s, Kling 3-15 s, Seedance 4-30 s) are wider, so no conflict, just a note: the Director rule stays as is.
7. **Nano Banana.** Guide asks for "seed lock" for series consistency. Director prompt has no seed rule. Not added in the draft; Ahmed to decide.

Open items for Ahmed (not actioned): items 1, 2 and 7 above. Nothing has been applied to director_ai_system_prompt.md.
