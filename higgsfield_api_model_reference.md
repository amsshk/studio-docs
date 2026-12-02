# Higgsfield API: model settings reference (for our studio)

Source: docs.higgsfield.ai (public docs, read 2 Dec 2026) plus their docs assistant.
Purpose: what each model accepts, so OUR director AI can pick settings for the client.
We do NOT call api.higgsfield.ai. We buy the same models via fal or the makers.

---

## 1. How their system works (copy the design)

**Request lifecycle**
- Statuses: queued (cancelable) → in_progress (not cancelable) → completed | failed | nsfw | canceled.
- Every submit returns request_id, status_url, cancel_url. Save request_id; use the returned URLs.
- Idempotency-Key on every submit: 1–255 visible ASCII chars, UUID recommended. Retry after timeout/5xx with the SAME key. Same key + different params = 422. A replay may say "queued" even if done, so read status_url.
- Polling: start at 2 s, ×1.5 each time, max 10 s, with jitter. Set an app timeout.
- Webhooks: fire on completed, failed, nsfw. Must answer in 10 s. Standard Webhooks signature (webhook-id, webhook-timestamp, webhook-signature), 5-min tolerance. Retries for up to 2 h on network/5xx; 4xx not retried. Dedupe by webhook-id. Keep polling as fallback.

**Errors**
| Code | Meaning | Retry? |
|---|---|---|
| 400 | Invalid/rejected input | After fixing |
| 401 | Bad credentials | No |
| 403 | Insufficient balance | After adding funds |
| 404 | Not found | No |
| 409 | Still running | After it finishes |
| 422 | Validation / idempotency mismatch | No |
| 423 | Model temporarily blocked | Later |
| 429 | Queue full / endpoint limit | After Retry-After |
| 500 | Server error | Yes, backoff |
| 503 | Model disabled / not ready | Later, backoff |
Log X-Correlation-ID with request_id. Never parse error text.

**Capacity**
- Main limit = concurrency per account (some models have their own). Over the limit → accepted as queued, starts automatically.
- Queue limit = multiple of concurrency; each batch output counts. Full → 429 account_queue_full, nothing created or charged.
- No remaining-capacity headers. Use a worker pool sized to concurrency.

**Uploads**
- POST /files/generate-upload-url → PUT to upload_url with returned headers → pass public_url to model. URL valid 1 h. Uploads deleted within 7 days.
- Types: images jpeg/jpg/png/webp/gif; audio wav; video mp4. Size limits are per model.

**Retention**
- Outputs kept max 7 days from finish (expires_at returned). Can shorten per request (3600 s up to account max). DELETE removes data now. → We copy every output to our R2 immediately.

**Billing (their model = our promise)**
- Amount reserved at acceptance; charged only on success.
- failed, nsfw, timed-out and canceled-while-queued → refunded automatically. 429 queue-full → never charged. Idempotent replays → not charged again.
- POST /estimate/{model} with the same params → exact USD price for the account. (We build our own: the price line before Generate.)
- Their balance expires 1 year after top-up. OURS NEVER EXPIRES (selling point).
- Model timeout → marked failed, not charged.

**Other**
- No automatic model fallback (we add one: e.g. Kling fails → Wan).
- "Exclude data from training" is OFF by default (turn it on with every provider that has it).
- No public SLA numbers; status page shows 90-day uptime.
- Docs say nothing on commercial rights of outputs, data regions, C2PA.
- Org roles: Admin / Member. Keep 2+ admins.

---

## 2. Their "director" products (what to build ourselves)

**Cinema Studio 4.0** (`higgsfield/cinema-studio/4.0`)
- Prompt + optional creative controls. Omit a control = their director AI chooses it.
- era: 1960s, 1980s, 1990s, 2000s, 2020s
- genre: epic, drama, noir, comedy, horror, action
- light: silhouette, practicals, window, overhead-fall, contre-jour, soft-cross
- pacing: chaotic, dynamic, calm, single-shot
- camera_lens: clean-sharp, anamorphic, vintage-anamorphic, warm-vintage, halation-vintage
- camera_model: modern, 35mm-film, 8mm-film, dv-camcorder
- camera_aperture: f14-wide-open, f4-moderate, f11-deep-focus
- camera_movement (33): snorricam, robot-arm, tilt-up, rack-focus, tilt-down, pov, pan-left, crane-up, pan-right, crane-down, side-tracking, pedestal-up, pedestal-down, handheld, tracking, drone-orbit, dolly-zoom, aerial-pullback, static-shot, bullet-time, whip-pan, slow-zoom-in, arc-left, slow-zoom-out, arc-right, truck-right, dolly-in, truck-left, dolly-out, slider-right, crush-zoom, slider-left, helicopter-shot
- color_palette: ~52 named looks (e.g. neon-rain-at-midnight, gasoline-sunset, pink-velvet, favela-gold, bioluminescent-night)
- duration 4–30 s; resolution 480p/720p only; aspect 16:9, 4:3, 1:1, 3:4, 9:16, 21:9; audio on by default
- refs: up to 30 images, 10 videos, 10 audio, 50 total; prompt tokens like <<<image_1>>>
- Limits match Seedance 2.5 exactly → likely Seedance 2.5 + a prompt director (our guess, not confirmed).

**Ads Studio** (`higgsfield/ads-studio/v1.0`)
- Brief → 1–8 ad concepts → images rendered with GPT Image 2.5 Flare (OpenAI), fixed 2k, PNG.
- Inputs: prompt (brief, 1–8000 chars), niche (≤1000), language (free text), target_audience (≤2000), batch_size 1–8, up to 10 product image URLs.
- aspect: 1:1, 4:5, 5:4, 16:9, 9:16, 4:3, 3:4, 21:9, 3:2, 2:3, 2:1, 1:2, 3:1, 1:3.
- Price example ~$0.084/image; token rates: text in $5/M, cached $1.25/M, text out $10/M, image in $8/M, cached image in $2/M, image out $30/M.
- Product/label preservation NOT guaranteed.
- → We can build the same: LLM writes concepts from the client's business info → image model.

**Marketing Studio Image** (2.0 Alpha, 2.5 Flare, 2.5 Sunburst)
- Flare: prompt ≤5000; quality low/medium/high/xhigh/max; resolution 1k/2k/4k; aspect auto, 1:1, 3:2, 2:3, 4:3, 3:4, 16:9, 9:16, 21:9; up to 16 ref images (1–2 with preset enhancement: product first, person second); presets from GET /marketing-studio/image/presets.

**Soul ID (character training)** (`/v1/custom-references`)
- 1–100 photos → trained character; poll until completed; use as custom_reference_id in SOUL generation. Training concurrency limited (429 + Retry-After).
- → Our equivalent: LoRA/character training on fal or open models.

**SOUL V2** (their own image model): aspect 9:16, 16:9, 4:3, 3:4, 1:1, 2:3, 3:2; 720p/1080p; batch 1 or 4; style_id from a styles catalog; character reference strength 0–1.

**Genjutsu** (their own video tools)
- Motion transfer / Object swap: source video ≥4 s (trimmed to 30 s), 1–8 images, prompt ≤10,000, 480p/720p/1080p (default 720p). Object swap: ≥409,600 px per frame.
- Restyle: video + preset_id (catalog), up to 5 character images, video ≤200 MiB, images ≤64 MiB. Price ≈ $0.318/s (480p), $0.681/s (720p), $1.632/s (1080p), rounded up per second.
- → Our version: openjutsu (MIT) or Kling motion control.

---

## 3. Rented models: settings

| Model / workflow | Duration | Resolution (default) | Aspect | Audio | Key inputs / notes |
|---|---|---|---|---|---|
| **Wan 3.0** image-to-video | 2–30 s (5) | 480/720/1080p (**1080p**) | 16:9, 4:3, 1:1, 3:4, 9:16, adaptive | on | first frame + optional end frame; enable_thinking |
| **Wan 3.0** reference-to-video | 2–30 s (5) | 480/720/1080p (1080p) | same | on | up to 10 images, 5 videos (30 s total), 5 audio (WAV/MP3), **1 document (pdf/docx/pptx/xlsx/md) or 1 web page link** |
| **Wan 3.0 Prime** | 2–30 s (5) | 480/720/1080p (1080p) | same | on | separate endpoints; differences not documented |
| **Seedance 2.5** text/image/ref | 4–30 s (5) | 480/720/1080p (**720p** → set 1080p) | 16:9, 4:3, 1:1, 3:4, 9:16, 21:9 (image route follows image) | on | refs 30 img / 10 vid / 10 audio, 50 total; bitrate standard/high |
| **Seedance 2.5** video-edit | from source | 480/720/1080p (720p) | follows source | on | source video + up to 9 more videos, 30 images, 10 audio |
| **Seedance 2.5** video-extend | 4–30 s (5) | 480/720/1080p (720p) | follows source | on | source video + refs |
| **Kling 3.0** std/pro/4K/turbo (text & image) | 3–15 s (5) | set by endpoint (4K endpoint exists) | 16:9, 9:16, 1:1 | sound on/off | prompt ≤2,500; **multi-shot 1–6 shots**, each ≤512 chars, 1–15 s; last frame; saved "elements" |
| **Kling 3.0 Motion Control** pro/std | follows source (3–30 s) | – | – | keep original yes/no | character image ≤10 MB, 300–65,536 px, ratio 0.4–2.5; video >100 MB compressed |
| **Kling 2.6 Motion Control** pro/std | follows source (3–30 s) | – | – | keep original yes/no | same as above |
| **Kling O3** image-reference | 3–15 s (5) | mode std/pro/4k | 16:9, 9:16, 1:1 | off by default | images, elements, first/last frame, multi-shot 1–6, shot_type customize/intelligent |
| **Kling O3** video-reference | 3–10 s (5) | mode std/pro | 16:9, 9:16, 1:1 | – | exactly 1 video, ≤4 images, ≤4 elements |
| **Kling O3** video-edit | from source (3–15.5 s, ≤200 MB) | std/pro/4k | – | – | 1 video, ≤4 images, ≤4 elements |
| **Kling Omni** (4 workflows) | not on overview page | | | | same four workflows as O3 |
| **Kling 2.5 Turbo** pro/std | 5 or 10 s | – | – | – | cfg_scale, negative prompt |
| **MiniMax H3** image-to-video | 5–15 s (5) | **2K only** | auto + 21:9…9:16 (follows image) | no field | prompt ≤7,000 used; aigc_watermark |
| **Hailuo 2.3** standard | 6 or 10 s | – | – | – | prompt_optimizer on by default |
| **Grok Video 1.5** ref-to-video | 1–15 s (5) | 480/720/1080p (480p) | auto, 1:1, 16:9, 9:16, 4:3, 3:4, 3:2, 2:3 | audio ref | ≤7 ref images; **reference mode max 720p**; image_url OR refs, not both |
| **HappyHorse 1.1** image-to-video | 2–15 s (5) | 720/1080p (1080p) | not documented | not documented | first frame only |
| **LTX-2.5** fast/pro, **PixVerse V6** | workflow pages not read | | | PixVerse: optional sound | |

**Image models (rented):** Grok Image 2.0, Ideogram 4, Qwen Image 3 (text-to-image + edit 1–3 refs), Recraft V4.1 (+Pro, Utility 1K with palette/background controls, Utility Pro), Z-Image Turbo.

---

## 4. What this means for our studio

1. **Our director AI** = Cinema Studio's controls, but hidden. Client says "luxury perfume ad"; AI picks genre, light, camera move, palette, then writes the model prompt.
2. **30 s clips → Wan 3.0 or Seedance 2.5.** Kling 3 and Grok max 15 s. MiniMax max 15 s and 2K only.
3. **Always send 1080p** (Seedance and Genjutsu default to 720p, Grok to 480p).
4. **Product ads → Kling multi-shot (up to 6 scenes)** or Seedance refs.
5. **"Auto first ad from your business" → Wan 3.0 reference-to-video accepts a web page link or a PDF/PPTX.** Feed it the client's website or menu.
6. **Ads images → copy Ads Studio:** brief + niche + language + target audience → 1–8 concepts → image model. Arabic via the language field.
7. **Characters → our own training** (Soul ID equivalent) and Kling "elements".
8. **Billing:** reserve → charge on success → auto refund. Our price check endpoint. Credits never expire.
9. **Reliability:** idempotency keys, polling 2 s ×1.5 to 10 s, signed webhooks, copy outputs to R2, our own fallback model.
