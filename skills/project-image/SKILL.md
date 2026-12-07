---
name: project-image
description: Generate and revise raster images for the current project using its art direction or the style specified in the request. Use for game art, icons, sprites, backgrounds, and reference-based image edits.
---

# Project Image

Use the current request as the source of art direction. An explicit style change in the latest request takes precedence over previous images and project defaults. When no style is provided, use the project's art guide or the current project's references if available. If several conflicting directions remain and the choice would materially affect the asset, ask one focused question. Keep references and art decisions scoped to the current project.

1. Translate the brief into a generation prompt that specifies the subject, purpose, framing, target size or aspect ratio, and background when relevant. Carry through the requested style and reference constraints. For edits, specify what to change and which visual traits to preserve.
2. Use **OpenAI ImageGen through the signed-in Codex CLI** as the default image provider, including when this skill runs in Antigravity. Use the installed Agent Sprite Forge `generate2dmedia/scripts/route_media.py` with the explicit `codex-cli` route. Look for `generate2dmedia` in the workspace skills or in the user's Codex and Antigravity skill directories. Run `codex login status` and `python "<route_media.py>" resolve --kind image --route codex-cli` to diagnose availability. Write the generation brief to a prompt file, then run:

       python "<route_media.py>" image --prompt-file "<brief.txt>" --out-dir "<draft-folder>" --route codex-cli

   Pass each supplied reference as `--reference "<image>"` when relevant. Use a fresh draft folder. If the route is unavailable, state which prerequisite is missing and provide the ready-to-use prompt. Use Antigravity's built-in image model only if the user asks for it. This workflow does not require ComfyUI.
3. Inspect the actual image against the brief. Check readability at the intended display size and verify dimensions and alpha when those are deliverable requirements. If exact sprite dimensions or transparency need post-processing, keep the generated source and verify the derived output. For pixel assets, inspect edges at native size and use nearest-neighbor scaling for previews.
4. Save to the requested location or the project's established asset directory. Use a new filename for drafts and revisions. Show the result, link the saved file, and state any requirement that could not be verified.
