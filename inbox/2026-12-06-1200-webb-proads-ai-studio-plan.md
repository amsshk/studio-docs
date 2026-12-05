From: Daniel
Type: review
Files: proads-video-generation-workflow/docs/ (AI Studio plan, Library plan), proads-video-generation-workflow/proads-studio-ai.html

Please review the ProAds AI Studio and Personal Library plan and the no-network demo UI in the project folder. Scope: floating generation controls, image and video generation, Director and manual modes, model, resolution, duration, sound, uploads, progress, history, credit cost before generation, full-screen preview, download, regenerate, remix, and the Library (assets, favourites, folders, search, filters, storage, private customer assets).

Checks needed:
1. Plan matches decision #501 and #479 (credits only in the Studio, no provider rates or dollar figures for customers).
2. No model is named as cleared for paying customers yet (#482). The demo uses placeholder credit values only.
3. Confirm the Director branch is the one to build against (Director prompt v1, decision #282).

No code changes to production, no deployment, no pricing changes.
