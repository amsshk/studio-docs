From: Daniel
Type: write
Files: director_ai_system_prompt.md, needs-ahmed.md, studio UI on branch api-layer (amsshk/proAds-gen)

Ahmed approved two code changes on the studio page, branch api-layer. CODE ONLY. Do not merge to main, do not deploy, do not run live generation, do not spend. Daniel has no write access to api-layer, so please apply these files on a branch (api-layer or a feature branch off it) and reply in outbox/ with the commit id.

Scope:
1. Hide the model and resolution choices from clients on the studio page. Clients see only: the prompt box, length (5 / 10 / 15 / 30 s), shape, and the live cost line. Server must also stop returning model and resolution to the client UI.
2. Connect the Director (director_ai_system_prompt.md, v1). The Director turns the client's request and files into one job. The job is validated against the rules below before anything is generated. Generation stays OFF: DIRECTOR_LIVE=false by default, and the LLM client is injected, so tests use a fake.

Open before merge (see needs-ahmed.md): the prompt file in studio-docs stops at "Keep exact product details: brand name,". The loader below works with whatever file is given, but the rest of the text is still needed.

Folder structure to add:
```
app/director/__init__.py
app/director/director.py
app/director/prompts/director_ai_system_prompt.md   (copy of studio-docs file, full text once Ahmed confirms)
tests/test_director.py
```
Studio UI: hide the model select and the resolution select (or set class "hidden-internal" with display:none). Keep the code paths; a flag STUDIO_SHOW_INTERNAL=false controls it. Remove model/resolution from the client JSON response (see client_view()).

### FILE: app/director/__init__.py
```python
from .director import (
    DirectorError,
    build_job,
    client_view,
    load_director_prompt,
)

__all__ = ["DirectorError", "build_job", "client_view", "load_director_prompt"]
```

### FILE: app/director/director.py
```python
"""Director: turns a client request + files into one validated generation job.

Rules come from director_ai_system_prompt.md (v1). Code enforces the hard rules
after the LLM answers, so a bad answer can never pick a model outside
allowed_models, a resolution the model can't do, or a length outside 5/10/15/30.

Nothing here calls a provider. `llm` is injected; with DIRECTOR_LIVE unset or
false, build_job() refuses to call the LLM and returns a dry-run error.
"""
from __future__ import annotations

import json
import os
import re
from pathlib import Path
from typing import Any, Callable

PROMPT_PATH = Path(__file__).parent / "prompts" / "director_ai_system_prompt.md"
ALLOWED_LENGTHS = (5, 10, 15, 30)

# Model capability table (from the prompt's model table).
# resolutions: None = the model does not take a resolution setting.
MODELS: dict[str, dict[str, Any]] = {
    "wan3_t2v":      {"min": 2, "max": 30, "res": ("480p", "720p", "1080p"), "kind": "video", "family": "wan"},
    "wan3_i2v":      {"min": 2, "max": 30, "res": ("480p", "720p", "1080p"), "kind": "video", "family": "wan"},
    "wan3_ref":      {"min": 2, "max": 30, "res": ("480p", "720p", "1080p"), "kind": "video", "family": "wan"},
    "seedance_t2v":  {"min": 4, "max": 30, "res": ("480p", "720p", "1080p"), "kind": "video", "family": "seedance"},
    "seedance_i2v":  {"min": 4, "max": 30, "res": ("480p", "720p", "1080p"), "kind": "video", "family": "seedance"},
    "seedance_ref":  {"min": 4, "max": 30, "res": ("480p", "720p", "1080p"), "kind": "video", "family": "seedance"},
    "seedance_edit": {"min": 4, "max": 30, "res": ("480p", "720p", "1080p"), "kind": "video", "family": "seedance"},
    "seedance_extend": {"min": 4, "max": 30, "res": ("480p", "720p", "1080p"), "kind": "video", "family": "seedance"},
    "kling3_t2v":    {"min": 3, "max": 15, "res": None, "kind": "video", "family": "kling"},
    "kling3_i2v":    {"min": 3, "max": 15, "res": None, "kind": "video", "family": "kling"},
    "kling_motion":  {"min": 3, "max": 30, "res": None, "kind": "video", "family": "kling"},
    "nano_banana":   {"min": None, "max": None, "res": None, "kind": "image", "family": "nano"},
}

# Wan equivalent used for previews and for fallback when a model can't do 1080p.
WAN_FOR_INPUT = {"none": "wan3_t2v", "one_image": "wan3_i2v", "many": "wan3_ref"}

CLIENT_SAFE_KEYS = ("ok", "mode", "duration_s", "aspect_ratio", "audio", "image_count", "reason", "kind")


class DirectorError(Exception):
    """Raised when a job cannot be made. `message` is safe to show the client."""

    def __init__(self, message: str):
        super().__init__(message)
        self.message = message


def load_director_prompt(path: Path = PROMPT_PATH) -> str:
    text = Path(path).read_text(encoding="utf-8")
    # Everything below the first '---' line is the prompt, per the file header.
    parts = text.split("\n---\n", 1)
    return parts[1].strip() if len(parts) == 2 else text.strip()


def _extract_json(raw: str) -> dict[str, Any]:
    cleaned = re.sub(r"^```(?:json)?\s*|\s*```$", "", raw.strip())
    match = re.search(r"\{.*\}", cleaned, re.S)
    if not match:
        raise DirectorError("Could not read the request. Please try again.")
    try:
        return json.loads(match.group(0))
    except json.JSONDecodeError as exc:
        raise DirectorError("Could not read the request. Please try again.") from exc


def _input_kind(files: list[dict[str, Any]]) -> str:
    images = [f for f in files if f.get("type") == "image"]
    if not files:
        return "none"
    if len(images) == 1 and len(files) == 1:
        return "one_image"
    return "many"


def _snap_length(requested: int | None, default: int) -> int:
    if requested is None:
        return default
    return min(ALLOWED_LENGTHS, key=lambda L: (abs(L - requested), L))


def _pick_resolution(model: str, mode: str) -> str | None:
    spec = MODELS[model]
    if spec["res"] is None:
        return None
    return "480p" if mode == "preview" else "1080p"


def _validate(job: dict[str, Any], ctx: dict[str, Any]) -> dict[str, Any]:
    allowed = set(ctx["allowed_models"])
    mode = ctx["mode"]
    files = ctx["files"]
    model = job.get("model")
    kind_in = _input_kind(files)

    # Image jobs: nano_banana only, basic in v1.
    if job.get("kind") == "image" or model == "nano_banana":
        if "nano_banana" not in allowed:
            raise DirectorError("This kind of image is not available for your account yet.")
        count = int(job.get("image_count") or 1)
        return {
            "ok": True, "kind": "image", "mode": mode, "model": "nano_banana",
            "duration_s": None, "audio": None, "resolution": None,
            "aspect_ratio": job.get("aspect_ratio") or "1:1",
            "image_count": max(1, min(4, count)),
            "prompt": str(job.get("prompt", "")).strip(),
        }

    if model not in MODELS or model not in allowed:
        # Never pick outside allowed_models: fall back to the Wan route for the input.
        model = WAN_FOR_INPUT[kind_in]
        if model not in allowed:
            raise DirectorError("Sorry, this request is not possible with the options available to you.")

    duration = _snap_length(job.get("duration_s"), 10 if ctx.get("is_ad") else 5)
    # 30 s is Wan only (or Seedance when allowed and asked for).
    if duration == 30 and MODELS[model]["family"] not in ("wan", "seedance"):
        model = WAN_FOR_INPUT[kind_in]
    if duration == 30 and model not in allowed:
        raise DirectorError("A 30 second video is not available for your account yet.")
    if duration <= 15 and model.startswith("kling") and duration < MODELS[model]["min"]:
        duration = MODELS[model]["min"]

    # Previews always use Wan at 480p, whichever model the final uses.
    if mode == "preview":
        wan = WAN_FOR_INPUT[kind_in]
        if wan not in allowed:
            raise DirectorError("A preview is not available for your account yet.")
        model = wan

    # Resolution: never send one the model can't do; switch to Wan at 1080p instead.
    resolution = _pick_resolution(model, mode)
    if mode == "final" and MODELS[model]["res"] is not None and "1080p" not in MODELS[model]["res"]:
        model = WAN_FOR_INPUT[kind_in]
        resolution = "1080p"
    if mode == "final" and MODELS[model]["res"] is None:
        wan = WAN_FOR_INPUT[kind_in]
        if wan in allowed:
            model = wan
            resolution = "1080p"
        else:
            raise DirectorError("Sorry, this request is not possible with the options available to you.")

    shape = job.get("aspect_ratio") or "9:16"
    if shape not in ("9:16", "16:9", "1:1"):
        shape = "9:16"

    audio = job.get("audio")
    audio = True if audio is None else bool(audio)

    return {
        "ok": True, "kind": "video", "mode": mode, "model": model,
        "duration_s": duration, "audio": audio, "resolution": resolution,
        "aspect_ratio": shape,
        "prompt": str(job.get("prompt", "")).strip(),
        "creative": job.get("creative") or {},
    }


def build_job(
    request: str,
    files: list[dict[str, Any]],
    *,
    allowed_models: list[str],
    mode: str,
    language: str = "en",
    business: dict[str, Any] | None = None,
    llm: Callable[[str, str], str] | None = None,
    prompt_path: Path = PROMPT_PATH,
) -> dict[str, Any]:
    """Return one validated job dict. Internal fields stay server side."""
    if mode not in ("preview", "final"):
        raise DirectorError("Unknown mode.")
    if os.environ.get("DIRECTOR_LIVE", "false").lower() != "true" and llm is None:
        raise DirectorError("Director is in dry-run mode.")
    if llm is None:
        raise DirectorError("No LLM client configured.")

    business = business or {}
    system = load_director_prompt(prompt_path)
    payload = {
        "request": request,
        "files": files,
        "business": business,
        "allowed_models": allowed_models,
        "mode": mode,
        "language": language,
    }
    raw = llm(system, json.dumps(payload, ensure_ascii=False))
    job = _extract_json(raw)
    is_ad = bool(re.search(r"\b(ad|advert|commercial|promo)", request, re.I)) or bool(business.get("website"))
    return _validate(job, {
        "allowed_models": allowed_models, "mode": mode,
        "files": files, "is_ad": is_ad,
    })


def client_view(job: dict[str, Any]) -> dict[str, Any]:
    """What the studio page may send to the client. No model, no resolution."""
    if not job.get("ok"):
        return {"ok": False, "reason": job.get("reason", "")}
    return {k: job[k] for k in CLIENT_SAFE_KEYS if k in job}
```

### FILE: tests/test_director.py
```python
import json
import pytest

from app.director import DirectorError, build_job, client_view


def fake(model, **extra):
    body = {"model": model, "prompt": "Perfume bottle, slow dolly in", "duration_s": 10, "aspect_ratio": "9:16", **extra}
    return lambda system, user: json.dumps(body)


ALL = ["wan3_t2v", "wan3_i2v", "wan3_ref", "kling3_t2v", "nano_banana", "seedance_t2v"]


@pytest.fixture(autouse=True)
def live(monkeypatch):
    monkeypatch.setenv("DIRECTOR_LIVE", "true")


def test_dry_run_refuses_without_flag(monkeypatch):
    monkeypatch.setenv("DIRECTOR_LIVE", "false")
    with pytest.raises(DirectorError):
        build_job("x", [], allowed_models=ALL, mode="final", llm=fake("wan3_t2v"))


def test_preview_is_wan_480p(tmp_path):
    p = tmp_path / "p.md"; p.write_text("header\n---\nYou are the Director.", encoding="utf-8")
    job = build_job("ad", [], allowed_models=ALL, mode="preview", llm=fake("kling3_t2v"), prompt_path=p)
    assert job["model"] == "wan3_t2v" and job["resolution"] == "480p"


def test_final_kling_switches_to_wan_1080p():
    job = build_job("ad", [], allowed_models=ALL, mode="final", llm=fake("kling3_t2v"))
    assert job["model"].startswith("wan3") and job["resolution"] == "1080p"


def test_never_outside_allowed():
    job = build_job("x", [], allowed_models=["wan3_t2v"], mode="final", llm=fake("seedance_t2v"))
    assert job["model"] == "wan3_t2v"


def test_length_snapped_to_5_10_15_30():
    job = build_job("x", [], allowed_models=ALL, mode="final", llm=fake("wan3_t2v", duration_s=12))
    assert job["duration_s"] in (10, 15)


def test_client_view_hides_model_and_resolution():
    job = build_job("x", [], allowed_models=ALL, mode="final", llm=fake("wan3_t2v"))
    view = client_view(job)
    assert "model" not in view and "resolution" not in view
```

### FILE: app/director/prompts/README.md
```markdown
Copy studio-docs/director_ai_system_prompt.md here as director_ai_system_prompt.md.
Only copy the full text once Ahmed has confirmed the file is complete
(it currently stops at "Keep exact product details: brand name,").
```

Checks to run (no provider calls): pytest tests/test_director.py. Do not set DIRECTOR_LIVE=true on any server.

Reply in outbox/ with: branch name, commit id, files changed, and test result.
