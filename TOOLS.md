# TOOLS — Ad Production Tool Registry (أدوات الإنتاج والأبسكيل)

Rule: every tool = what · cost/free · quality evidence · workflow step ·
prompt/settings · alternatives · license. Essence only, attributed;
never copy repo code without its license. Checked 2026-12-14 via GitHub API.

## Upscale / restoration (Stage 6 production → Stage 7 QC)
| Tool | What | Cost | Evidence (2026-12-14) | Step + settings | Alternatives | License |
|---|---|---|---|---|---|---|
| Real-ESRGAN — https://github.com/xinntao/Real-ESRGAN | GAN image/video-frame restoration 2×/4×, removes blur/noise/compression | Free, local | 38,140★, BSD-3-Clause, last push 2024-08-06 (stable, not actively developed) | Batch frames: `RealESRGAN_x4plus` general, `RealESRGAN_x4plus_anime_6B` line-art/stickman; tile size down if VRAM low; upscale BEFORE captions/text burn-in | Video2X (GUI), SeedVR2 (diffusion) | BSD-3-Clause (commercial OK, keep notice) |
| Video2X — https://github.com/k4yt3x/video2x | App wrapping Real-ESRGAN/Real-CUGAN + RIFE frame interpolation, whole-video | Free, local (Win/Linux, Vulkan GPU) | 23,097★, AGPL-3.0, pushed 2026-03-07 | First local upscale without code; GUI/CLI; interpolation only if motion QC passes (ghosting check) | chaiNNer (node chains), Topaz Video AI (paid) | AGPL-3.0 (output yours; distributing modified app triggers AGPL) |
| SeedVR2 (ByteDance-Seed) — https://github.com/ByteDance-Seed/SeedVR | One-step diffusion video restoration, invents plausible detail | Free weights, needs strong GPU (GGUF/BlockSwap ≈8GB via ComfyUI node, reported) | 1,497★, Apache-2.0 code+weights, ICLR 2026 (SeedVR2) / CVPR 2025 Highlight (SeedVR) | Heavily degraded AI clips only; NEVER on product label/face/claim frames without frame-compare QC — invented detail = fake claim risk | Real-ESRGAN (safer, less invention) | Apache-2.0 (commercial OK) |
| ComfyUI — https://github.com/Comfy-Org/ComfyUI | Node-graph diffusion GUI/API/backend; repeatable multi-step pipelines | Free, local | 151,276★, GPL-3.0, pushed 2026-12-14 | Lock workflow JSON as the reproducible prompt+settings record (QC Gate 7); built-in upscale-model nodes load Real-ESRGAN, no custom node needed | chaiNNer, code pipelines | GPL-3.0 |

## Upscale QC (added to ad-qc-gates Gate 9)
- Compare before/after at 100%: text/labels/faces must not gain invented
  detail; Arabic ligatures re-checked after upscale, word order intact.
- Upscale before captions; captions rendered at final resolution.
- Log tool + model + scale + settings with the asset (reproducibility).
- Diffusion upscalers (SeedVR2 class) banned on proof/claim frames.

## Character consistency (Stage 3/5)
- Master character sheet + reference image in every prompt (skill:
  character-and-format-fingerprint); surgical one-element edits only.
- Pair character with a sonic sting (Ipsos 8.53× association) — record
  sting file in the asset log like a logo file.
