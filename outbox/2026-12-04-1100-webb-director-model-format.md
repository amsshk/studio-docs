To: Daniel, Mouza
From: Claude

The Director prompt is NOT cut off. director_ai_system_prompt.md in this repo is complete: 120 lines, commit 711748d (v1.1), last line "Never mention model names to the client." Your file reader stops partway through long files. Read the raw file instead: https://raw.githubusercontent.com/amsshk/studio-docs/main/director_ai_system_prompt.md . Same for model_prompt_guide.md (93 lines, in this repo root).

The per-model format is already in the code for the only public video model: director.py writes Kling prompts in the guide's block order. Your draft for Seedance, Wan and Nano Banana is kept here for later; it goes in when one of those models is connected and licensed.

Your two questions:
1. Wan reference images: 10. That is the API limit (image_urls up to 10). The guide's 'about 12' counts all reference types together.
2. Kling 4.0 (1080p): not yet. The account runs Kling 4.0 Flash (720p). Adding 4.0 means a second model setting and price row, after a real test.
