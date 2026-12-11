---
name: blender-colab
description: Render Blender (.blend) projects or Python bpy scene scripts remotely on Google Colab's GPU (Cycles OptiX/CUDA), synced via Google Drive. Clean portable preset for both local and cloud conversations. Use whenever the user asks to render a Blender scene on Google Colab, offload 3D rendering to Colab, or download finished Colab renders.
---

# Blender GPU Cloud Rendering on Google Colab (Preset)

Use this workflow whenever the user asks to render a `.blend` file—or generate and render a 3D Blender scene—on Google Colab's GPU. Works in both **local** and **cloud** conversations with zero hardcoded credentials or personal IDs.

## Setup & Discovery (First Run)

1. **Locate the Colab Notebook:**
   - If the user has not uploaded `Blender_GPU_Renderer.ipynb` to Google Colab yet, upload `notebook/Blender_GPU_Renderer.ipynb` from this repository to [colab.research.google.com](https://colab.research.google.com) and set **Runtime → Change runtime type → T4 GPU** (or L4/A100).
   - If the user already uploaded it, discover it in Google Drive by name (`gdrive readonly search --name-exact "Blender_GPU_Renderer.ipynb" --json`) or ask the user for their notebook link.
2. **Locate Google Drive Folders (Dynamic Discovery):**
   - Check `gdrive readonly search --name-exact "BlenderRender" --json`.
   - If it does not exist yet, create `BlenderRender` and its `projects` subfolder (`gdrive mutate mkdir`), or let Cell 1 in Colab create `MyDrive/BlenderRender/{projects,renders,cache}` automatically.

## End-to-End Render Workflow

### 1. Prepare the `.blend` File
- **If Blender is installed locally:**
  Pack all external textures/HDRIs into a self-contained `.blend` copy before uploading:
  ```bash
  blender -b "<input.blend>" --python-expr "import bpy; bpy.ops.file.pack_all(); bpy.ops.wm.save_as_mainfile(filepath='<temp_dir>/<project_name>.blend')"
  ```
  Match `BLENDER_VERSION` in Cell 2 of the Colab notebook to the user's Blender version if needed.
- **If running in a Cloud Conversation (no local Blender):**
  - If a `.blend` file is already in the workspace or Google Drive, upload it to `MyDrive/BlenderRender/projects/`.
  - If building a scene procedurally via Python (`bpy`), write `build_scene.py` (plus any textures), upload to `MyDrive/BlenderRender/projects/`, and execute `/content/blender/blender -b --python /content/drive/MyDrive/BlenderRender/projects/build_scene.py` inside Colab after Cell 2 installs Blender—then render the output `.blend` in Cell 4.

### 2. Upload `.blend` to Google Drive
- **Preferred (`gdrive` plugin CLI):** Check `list_plugin_accounts`, locate the `projects` folder ID inside `BlenderRender`, and upload:
  ```bash
  gdrive mutate upload <path/to/project.blend> --parent <PROJECTS_FOLDER_ID>
  ```
- **Fallback (if `gdrive` is not connected):** Upload via the `browser` subagent to `MyDrive/BlenderRender/projects/` in Google Drive.

### 3. Run the Render on Google Colab GPU (via `browser` subagent)
Delegate to the `browser` subagent (`Model: "flash"`):
1. Open the user's `Blender_GPU_Renderer.ipynb` in Google Colab.
2. If Google sign-in is required, pause and ask the user to sign in.
3. Confirm the runtime is set to **T4 GPU** (or better) under **Runtime → Change runtime type**.
4. Run **Cell 1 (`1. Check GPU & Mount Google Drive`)**. If Colab shows a *"Connect to Google Drive"* OAuth popup, pause and ask the user to approve it in the browser pane, then resume.
5. Run **Cell 2 (`2. Download & Install Blender`)** (caches the Linux tarball on Drive for fast future cold starts; skip if the runtime is already warm).
6. Update **Cell 3 (`3. Project & Render Settings`)** form fields and run it:
   - `BLEND_FILE`: `<project_name>.blend`
   - `RENDER_MODE`: `"single_frame"` or `"animation"`
   - `SINGLE_FRAME` or `FRAME_START` / `FRAME_END` / `USE_FILE_FRAME_RANGE`
   - `DEVICE_TYPE`: `"OPTIX"` (auto-falls back to `"CUDA"`)
   - `SAMPLES`, `RESOLUTION_PERCENT`, `USE_DENOISING`, `OUTPUT_FORMAT` (`0` / `KEEP_FILE_SETTING` preserves the `.blend` file's own settings)
   - `SKIP_EXISTING_FRAMES`: `True` (allows safe resume after disconnects)
   Verify `Exists? : True`.
7. Run **Cell 4 (`4. Start GPU Render`)** and wait for `Render complete!`.
8. *(Optional)* Run **Cell 5** to preview the latest frame inline, and **Cell 6** to stitch PNG frames into `<project_name>.mp4` via `ffmpeg`.

### 4. Download & Verify Rendered Output
- Locate and download the finished PNG/MP4 from `MyDrive/BlenderRender/renders/<project_name>/`:
  ```bash
  gdrive readonly search --name-exact "<project_name>" --json
  gdrive readonly ls <RENDER_FOLDER_ID> --json
  gdrive readonly download <FILE_ID> --out <destination_path>
  ```
- Inspect the downloaded render with `read_file` to verify lighting, framing, and textures before presenting it to the user.

## Safety & Troubleshooting
- **Privacy:** Never commit personal Colab URLs, Drive folder IDs, emails, API keys, or OAuth tokens into shared skills or repositories.
- **Disconnects Mid-Animation:** Reconnect the Colab runtime and re-run Cells 1 → 4; `SKIP_EXISTING_FRAMES = True` automatically resumes from the last unfinished frame.
- **Auth / CAPTCHA:** Never attempt to bypass Google login, Drive OAuth consent, or anti-bot prompts—always pause and let the user complete them in the browser pane.
