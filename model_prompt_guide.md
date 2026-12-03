# How to write prompts per model (from Higgsfield's own guides)

Sources: Higgsfield blog prompt guides for Kling 4.0/3.0 and Seedance 2.5, the Wan 3.0 page, the Seedance help-centre page and the Nano Banana Pro prompt guide (read 4 Dec 2026). Summarised in our own words. Use this inside the Director so our prompts match the structure Higgsfield uses.

---

## Rules for every model

- Command style, no chit-chat ("please", "I want").
- Be specific: "matte black perfume bottle with gold cap", not "a bottle".
- One main action and one camera move per shot.
- Put timings on beats when the clip has more than one: "0–2s …, 2–5s …".
- End with what we hear (or "no music, no dialogue").
- End with locks: what must NOT appear (no text, no logos, no extra people, no distortion).
- Invented faces only. Never a real person.
- Test cheap first (480p or 720p), then render the final.
- If a result is off, change one thing at a time.

---

## Kling 4.0 / 3.0

**Block order** (use only the blocks the scene needs; simple clips need just the first three):
1. **Scene:** what happens and how long, in 1–2 sentences.
2. **References:** tag each asset with @ (e.g. @product, @model) and say what it does, never what it looks like (the reference already defines the look).
3. **Camera:** lens, distance, one move per shot.
4. **Action timing:** what happens in each time range.
5. **Physics:** how bodies, cloth, hair, liquid and objects move.
6. **Lighting:** source, direction, palette.
7. **Audio:** sounds wanted, or an explicit "no music, no dialogue".
8. **Locks:** what must not happen.

**Kling 3.0:** 3–15 s. Up to 5–6 shots (Auto or Custom). Each shot: one action, one move. Three events = three shots. Tag an element in every shot it appears in. With an end frame, describe motion that can arrive at that frame.

**Kling 4.0:** 3–30 s (Higgsfield's version), up to 10 keyframes, up to 15 references, shots worked out from the prompt, audio with voice in 9 languages, 720p/1080p. With keyframes, let the frames fix the key moments and use the prompt for action and camera between them. For edits, say what changes AND what stays the same. Note: the Flash variant we have connected is 720p only.

**Best use:** short social clips with sound, multi-shot product stories, matching the pacing of an existing video, editing a finished clip.

---

## Seedance 2.5

**One continuous text block with labelled sections, in this order:**
1. **FORMAT MODE line** at the top: number of segments, number of hard cuts, total length, real-time motion, and audio limits (how many spoken lines, music yes/no, no subtitles).
2. Global style
3. Scene
4. Characters (invented faces, exact wardrobe and props)
5. Location
6. First frame and blocking (who stands where; left/right fixed across cuts)
7. **Segments:** "0.0s to 3.0s, SEGMENT 1" + shot type + action, ending with "HARD CUT" where a cut belongs. Exact timestamps for events inside a segment.
8. Optics: lens as field of view in degrees + camera distance in metres.
9. Camera: height in metres, one move per segment (dolly, handheld, locked-off, orbit).
10. Physics
11. Lighting: main source, direction, hard/soft, how it falls; secondary sources and when they change. Colour as shares, e.g. 60/30/10.
12. **Audio last:** ambience, timed sound effects, spoken lines with timestamps. Default: no music, no dialogue unless needed.

**Locks Seedance needs:** identity, wardrobe, props and location held across cuts; who may NOT move; lens fixed per segment; count locks ("exactly two people"); no text, subtitles, logos or extra people.

**Short version** (Higgsfield help centre): subject and action → setting and lighting → camera move → mood. Camera words it understands directly: dolly in, truck left, arc shot, push in, pull back wide, handheld follow, crane up, orbital move.

**Settings:** up to 30 s, up to 1080p, 9:16 to 21:9, up to 50 references, 24 fps real-time.

---

## Wan 3.0

- Reads the prompt as a **shot list**: write one line per shot and it cuts between them (wide, insert, reverse, low angle, crane). Up to 6 linked shots with sound in one pass.
- Up to ~12 references at once (character, product, location, style frame); mention them with @.
- Natural language, plain description.
- Best for: long takes up to 30 s, several characters on screen, multi-shot sequences with the same face, light and location.
- Can take a document or website link as reference (our "ad from your business" feature).

---

## Nano Banana (images)

**Elements:** subject, composition, action, location, style.
- Specific subject, not generic.
- Composition = the virtual camera (shot scale, angle).
- State the aspect ratio as numbers (e.g. 4:5) and the shot scale.
- Camera realism: lens focal length, aperture, shutter speed.
- Text in the image: put the exact words in double quotes and name the font style.
- Negative list: what to exclude (distortion, extra fingers, warped labels).
- One action per image; lock the seed to keep a series consistent.

---

## What this changes in our Director

1. Pick the prompt FORMAT by model: Kling → blocks; Seedance → FORMAT MODE + timed segments; Wan → one line per shot; Nano Banana → subject/composition/style + quoted text.
2. Always add timings, audio line and locks.
3. For product ads: tag the product as @product, describe only its motion, and lock "keep label and shape exactly as reference".
4. Previews at low resolution use the same prompt, so the final matches.
