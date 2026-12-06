# Woh Lamhe Lemo-only render QA · 2026-12-07

## Build identity
- GitHub Actions: https://github.com/gthawani-del/fintra/actions/runs/47703389220
- Source: `lemo-motion-studio/woh-lamhe-pure-lemo/index.html`
- Source branch: `feature/lemo-motion-studio`, no changes to main
- Renderer: official `lemomo-ai/lemo-opuscar` at commit `bebbbe1aa92a3cb4bb6f83500e61b23a17d1aa00`
- Visuals: three previously uploaded original couple photos. No stock photos and **no new AI video generation**.
- Frame generation: deterministic Canvas via Lemo; audio mux: FFmpeg only

## Verified output
- Original song input `Woh lamhe(1).mp3`, 133.272s
- Render: 720 × 1280, 24fps
- Muxed master: 133.240s, H.264 + AAC, 85.1 MiB
- Master SHA256: `9c2a658b2d9ef6144792aaf24686f25f51fed165c8093289f2abf08041c7076c`
- iPhone-friendly variant: 540 × 960, H.264/AAC, 7.4 MiB
- ZIP integrity validated; includes mobile MP4
- Contact sheet sampled at 13 points across full 133s; no missing photographs or blank rendered sections observed

## Creative limitations requiring approval
- The 3 original photographs stay still; motion comes from Lemo camera animation, image composition, waves, type and scene transitions. **No photorealistic human limb motion has been generated.**
- Word/phrase alignment uses existing machine-derived highlights and draft phrase timings; not fully human-verified.
- Only 3 distinct photos, repeated with varied crops and transitions; 133 seconds will still contain limited visual source diversity.
- Full-speed human creative approval pending; passing technical QA does not imply film-level quality approval.

## Delivery
- GitHub Actions stores picture track as artifact `Woh-Lamhe-Pure-Lemo-Visuals`.
- Muxed full MP4 and iPhone ZIP were assembled as conversation artifacts without committing audio or media binaries to the public Git repository.
