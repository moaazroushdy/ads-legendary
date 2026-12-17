---
name: cc0-sfx-frame-exact
description: CC0 sound-effects and music-bed library discipline — per-file licence verification ledger, frame-exact placement by measured peak, loudness/ducking contract. Use for every ad/video sound cue so no unverified audio reaches a commercial supplement film.
---

# CC0 SFX Frame-Exact — صوت CC0 على الفريم بالظبط

Original skill written for Moaaz's ads system (2026-12-17, Adoption phase C).
Attribution of ideas: `soundza/soundkit` (CC0 SFX/music beds landing frame-exact in
code-rendered video) and `howseen-ai/claude-motion-design` / `bestagentkits/motion-video-skill`
(SFX placed by measured peak; measurable audio contract), studied via
`awesome-video-skills-study/promo-avatar.md`. No audio files, code, or text copied;
we build and verify our own library. "CC0" in a repo description is a claim to
verify per file, never a blanket clearance.

## Licence ledger (per file, before first commercial use)
```yaml
file: sfx/pop-01.wav
source: url + author + date downloaded
licence: CC0-1.0 (link to licence deed / source page stating it)
verified_by: name, date
commercial_ok: true/false   # false until verified
used_in: [film ids]
```
- No ledger row = not usable in a paid/commercial film. Unverifiable = treat as
  all-rights-reserved and replace it.
- Keep the licence evidence (screenshot/link) with the library, not in chat history.
- Music beds get the same ledger; "royalty-free" without terms is not a licence.

## Frame-exact placement
1. Work in frames at the film's fps (state it: 24/25/30/60). Every cue in the
   storyboard/shot card names its landing frame (see `shot-cards-library`).
2. Place by **measured peak**, not file start: find the transient peak sample,
   offset so the peak lands on the visual event frame (cut, pop, reveal, CTA).
   Tolerance: peak within ±1 frame of the event; beat splices within ±2ms where
   music is cut on a beat.
3. Trim silence heads, fade tails (5–15ms) to avoid clicks; never time-stretch a
   cue to fit — pick a different cue.
4. Loop-seam check for beds: position + level match at loop point, no audible jump.

## Mix contract (measured on final MP4, not the project)
- Speech first: music bed 4–6 dB under speech while voice is present (ducked),
  SFX peaks below voice intelligibility, hook line clean in first 2s.
- Integrated loudness target stated per platform (presenter delivery ≈ -16 LUFS;
  short-form ads ≈ -14 LUFS), true peak ≤ -1 dBTP, no clipping.
- Muted test still passes (captions carry meaning); sound rewards, never rescues.
- Arabic voice gate unchanged: SFX never mask consonants of product names/numbers.

## Library taxonomy (ours)
`ui-pop · whoosh · paper (collage lane) · impact · riser · sparkle · cash/register ·
notification · ambient-room · bed-calm · bed-energy` — each folder keeps only
ledger-verified files; naming `category-name_vN.wav`, mono/stereo and sample rate
normalised on ingest (48kHz), loudness of each cue measured and logged so mixes
are predictable.

## QC checklist
- [ ] Every cue/bed in the film has a verified ledger row (commercial_ok: true)
- [ ] Peaks land within ±1 frame of visual events; beat splices ±2ms
- [ ] Music 4–6 dB under speech; LUFS/true-peak measured on final MP4
- [ ] No clicks, no loop jumps, no cue masking Arabic product name/numbers
- [ ] Ledger updated with film id after publish

## Verdict template
`Audio: [film] | Cues: [n, all ledger-verified ☐] | Peak alignment: PASS/FAIL | LUFS: [ ] dBTP: [ ] | Verdict: SHIP / FIX [cue]`
