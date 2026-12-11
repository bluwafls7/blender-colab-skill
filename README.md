# Blender Colab GPU Render Skill

An [Antigravity](https://antigravity.google) agent skill + reusable Google Colab notebook preset for offloading **Blender Cycles GPU rendering** (OptiX / CUDA) to a Google Colab T4/L4/A100 GPU, synced through Google Drive.

Works in both **local** and **cloud** agent conversations—and contains **zero hardcoded credentials, tokens, emails, or personal Drive/Colab IDs**.

## What It Does

- **Cloud GPU Offloading:** Runs headless Blender on Google Colab's NVIDIA GPU (Cycles OptiX with automatic CUDA fallback).
- **Google Drive Sync:** Reads `.blend` files from `MyDrive/BlenderRender/projects/` and writes rendered frames/videos straight to `MyDrive/BlenderRender/renders/<project_name>/`.
- **Fast Cold Starts:** Optionally caches the Blender Linux archive in `MyDrive/BlenderRender/cache/` so future Colab sessions skip re-downloading from `blender.org`.
- **Disconnect-Safe Animations:** `SKIP_EXISTING_FRAMES = True` lets long animations resume cleanly from the last unfinished frame if Colab disconnects.
- **Built-in Preview & MP4 Stitching:** Preview the latest frame inline in Colab and stitch PNG sequences into an H.264 `.mp4` via `ffmpeg`.

## Repository Structure

```text
blender-colab-skill/
├── notebook/
│   └── Blender_GPU_Renderer.ipynb   # Reusable Google Colab GPU renderer preset
├── skills/
│   └── blender-colab/
│       └── SKILL.md                 # Antigravity agent skill (local & cloud portable)
├── .gitignore
├── LICENSE
└── README.md
```

## Quick Setup (2 Minutes)

1. **Upload the Notebook to Google Colab:**
   - Open [colab.research.google.com](https://colab.research.google.com) → **File → Upload notebook** → select `notebook/Blender_GPU_Renderer.ipynb`.
   - Go to **Runtime → Change runtime type** → select **T4 GPU** (or L4/A100 on Colab Pro) → **Save**.
2. **Connect Google Drive (optional but recommended):**
   - Enable the **Google Drive** plugin in Antigravity so your agent can upload `.blend` files and download finished renders automatically.
3. **Install the Skill:**
   - **Workspace / Cloud conversations:** Copy `skills/blender-colab/SKILL.md` into `.agents/skills/blender-colab/SKILL.md` in your project repository.
   - **Global local setup:** Clone/copy this repo and register its `skills/` directory in your Antigravity `skills.json`.
   - *(Optional)* Set your uploaded Colab notebook URL in your local copy of `SKILL.md` or paste it when prompting your agent.

## Example Prompts

- *"Render `scene.blend` on Google Colab (frame 1, 128 samples, 1080p PNG)."*
- *"Render frames 1–120 of `intro.blend` on Colab using Cycles OptiX, stitch to 24fps MP4, and download the video."*
- *"Generate a Blender Python scene script, run it on Colab's Blender 5.2, and render a preview frame."*

## Privacy & Security

- This repository is a **clean preset template** with **no API keys, OAuth tokens, personal URLs, Drive IDs, or local file paths**.
- Authentication is handled interactively through your own Google Colab and Google Drive accounts—never store credentials or tokens inside this repository.

## License

MIT — see [LICENSE](./LICENSE).
