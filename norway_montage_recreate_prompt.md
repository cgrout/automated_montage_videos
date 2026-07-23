# Prompt — recreate the "Norway 2026" beat montage → CapCut draft

Paste everything below the line into a Cowork session (Claude desktop app, with the
`2026 Norway working` folder connected on the same PC). It reproduces the montage
end-to-end and outputs an installable CapCut draft.

---

You are building a music-synced photo/video montage from my Norway trip and
exporting it as a **native CapCut draft**. Work in the cloud container for
processing; reach my files through the device bridge (`device_bash`,
`device_stage_files`, `device_commit_files`). Use the **beat-montage-resolve**
skill's engine (`scripts/montage.py`) for prep/render, but drive it with a custom
planner and a custom CapCut exporter as described. Confirm each numbered phase
before moving on, and show me the frame contact-sheet before you export.

## Inputs (all on my PC, device "pc")
- Working folder: `C:\2026 Norway working` (flat — photos, videos, and the song all sit in the root).
- Photos: `*.jpg *.JPG *.jpeg *.JPEG *.png *.PNG` in the root. These are already curated and post-processed — **do NOT dedupe or drop any**; treat my set as final.
- Videos: `*.mov *.MOV *.mp4 *.MP4` in the root (iPhone + DJI).
- Song: `01 - Drama King.mp3` in the root (~190.93 s).

## Output spec
- 1920×1080, 30 fps.
- Title card first: dark near-black background (#06080C), "NORWAY" in large white DejaVu-Bold, a blue (#4682B4) accent bar, "2026" below in muted blue-grey. 2.0 s, fade-in from black. Save as `_montage/_titlecard.png`.
- **~235 photos**, evenly sampled across the trip's timespan, each held ~0.35 s.
- **All videos**, each shown for **1.25 s** (38 frames) — a *random* section of the source clip.
- **Chronological order by true capture time** (see Phase 3), photos and videos interleaved.
- Everything tiles exactly to the song length; audio is the full song with a fade-out.

## Phase 1 — Video proxies (random 1.25 s sections, Resolve/CapCut-safe)
For every source video, on the PC via `device_bash` (ffmpeg is present), extract a
random ~1.5 s window (1.5 s gives headroom over the 1.25 s shown so a clip never
runs short) into `_montage/vidclips/<base>__<EXT>.mp4`:

```
start = random in [0, dur-1.5]   # seed per-index for reproducibility
ffmpeg -y -ss $start -i "$f" -t 1.5 \
  -vf "scale=1920:1080:force_original_aspect_ratio=decrease,pad=1920:1080:(ow-iw)/2:(oh-ih)/2:black,tpad=stop_mode=clone:stop_duration=1.5,fps=30,setsar=1" \
  -map 0:v:0 -map 0:a? -c:v libx264 -crf 20 -pix_fmt yuv420p \
  -dn -map_metadata -1 -map_chapters -1 -write_tmcd 0 -movflags +faststart \
  "<out>"
```

**CRITICAL — the whole reason earlier attempts failed:** camera/drone clips carry an
extra **data / timecode (tmcd) stream** (DJI telemetry especially). DaVinci Resolve
and CapCut reject such files and report the clip as "file not found in search
directories" even though it exists — and *only* the videos fail, so it looks like a
path bug for hours. The `-dn -map_metadata -1 -map_chapters -1 -write_tmcd 0` flags
strip those streams. After extracting, verify every proxy has **no data stream**:
`ffprobe -v error -show_entries stream=codec_type -of csv=p=0 <file>` must print only
`video` (and maybe `audio`), never `data`.

Batch this: `device_bash` has a 45 s cap per call and background jobs don't survive,
so run a resumable loop (~10 clips/call) until all are done.

## Phase 2 — Stage media to the cloud
Because 4K originals are huge, only the proxies + photos + song go to the cloud.
`tar` the proxies and the photos on the PC (`zip` fails — the mount blocks the
atomic rename zip needs; tar writes sequentially), keep each archive under ~350 MB
(the stage transfer times out above that), `device_stage_files` them, and unpack
into a cloud project dir with `photos/`, `videos/`, `audio/track.mp3`.

## Phase 3 — Capture times (true "when taken", not created/modified)
- **Photos:** EXIF `DateTimeOriginal` **plus** `OffsetTimeOriginal`, converted to a
  UTC epoch: `utc = timegm(local_naive) - offset_seconds`. My photos are mixed
  +02:00 (Norway) and −07:00 (home), so the per-photo offset is essential — a naive
  sort misplaces the home-timezone shots.
- **Videos:** the proxies are re-encoded and lost their metadata, so read
  `format_tags=creation_time` (UTC) from the **original** files on the PC; fall back
  to a 14-digit timestamp in the filename (DJI), then file mtime as last resort.
  Write a `proxyname|utc_epoch|source` sidecar and stage it.

## Phase 4 — Plan the timeline (custom planner)
Do NOT use the skill's `plan` — it gives every slot the same beat-derived length and
puts videos at the end. Instead build `timeline.json` directly:
- `song_end_f = round(190.93 * 30) = 5728`. Title = 60 f. Each video = 38 f (1.25 s).
- Photos budget = `5728 - 60 - (nvideos * 38)`, split as evenly as possible across the
  selected photos (≈10–11 f each ≈ 0.35 s).
- Select ~235 photos by even sampling across the UTC-sorted photo list (whole-trip coverage).
- Combine selected photos + all videos, **sort by UTC capture time**, prepend the title.
- Emit events with cumulative `start_f`/`end_f`/`dur`, `typ` in {`FF`,`video`}, and the
  filename. Absorb any rounding into the last event so total == `song_end_f`.

## Phase 5 — Render a proof + verify
Run the skill's `timelines` then `proof` (1080p) to get a baked `proof.mp4`. Sample
~9 frames across it into a contact sheet and show me; confirm chronological flow,
correct pillarboxing, and no black/broken frames before exporting. (The proof is the
watchable master; deliver a 2-pass 720p ≤30 MB copy to chat too.)

## Phase 6 — Export the CapCut draft (the deliverable)
Use **pycapcut** (`pip install pycapcut`). CapCut has NO interchange import (no
FCPXML/XML/EDL — ignore blogs claiming "XML support"); the only route is its native
`draft_content.json`.

```
import pycapcut as cc
SEC = cc.SEC                      # 1_000_000 µs/s
us = lambda f: round(f*SEC/30)    # ABSOLUTE frame -> µs
df = cc.DraftFolder("<out>")
script = df.create_draft("Norway 2026", 1920, 1080, 30, allow_replace=True)
script.add_track(cc.TrackType.video); script.add_track(cc.TrackType.audio)
for e in events:                  # title + photos + videos, in timeline order
    a, b = us(e["start_f"]), us(e["end_f"]); dur = b - a   # snap to frame boundaries!
    mat = cc.VideoMaterial(<cloud path to photo/proxy/titlecard>)
    if e["typ"] == "video":
        seg = cc.VideoSegment(mat, cc.Timerange(a, dur), source_timerange=cc.Timerange(0, dur))
    else:
        seg = cc.VideoSegment(mat, cc.Timerange(a, dur))
    script.add_segment(seg)
script.add_segment(cc.AudioSegment(cc.AudioMaterial(<cloud song>),
                   cc.Timerange(0, min(us(5728), int(song_dur*SEC)-1000))))
script.save()
```

**Two gotchas:**
1. **Frame-boundary snapping.** Compute each segment as `[us(start_f), us(end_f)]` and
   `dur = us(end_f)-us(start_f)`. Using `us(dur)` directly causes ±1 µs drift and
   pycapcut throws `SegmentOverlap`.
2. **Rewrite media paths for my PC.** pycapcut probes cloud files, so build against
   cloud paths, then string-replace them in `draft_content.json` (the only place paths
   live) to my Windows locations, using **forward slashes** (CapCut on Windows accepts
   them and it avoids JSON backslash-escaping):
   - `.../photos/_titlecard.png` → `C:/2026 Norway working/_montage/_titlecard.png`
   - `.../photos/`               → `C:/2026 Norway working/`
   - `.../videos/`               → `C:/2026 Norway working/_montage/vidclips/`
   - `.../audio/track.mp3`       → `C:/2026 Norway working/01 - Drama King.mp3`

Validate: `draft_content.json` parses, canvas 1920×1080@30, video track segments tile
with **0 overlaps** ending at 190.9 s, one audio segment. Then zip the `Norway 2026`
draft folder and send it to me.

## Install instructions to give me
Unzip → drop the `Norway 2026` folder into
`%LOCALAPPDATA%\CapCut\User Data\Projects\com.lveditor.draft\` → fully restart CapCut →
open the "Norway 2026" project. It references my media in place, so leave those files
put. Cuts-only; I add transitions in CapCut. (Windows CapCut Desktop; Mac/mobile differ.)

## Notes / pitfalls that cost time before — don't repeat them
- Only the videos ever break in Resolve/CapCut → it's the data stream, not the path. Strip it first.
- `device_bash` background/nohup jobs die when the call returns; run resumable batches.
- The mounted folder can't delete or overwrite via zip's rename; use `tar`, and `mv` (not `rm`) — move junk to a `_to_delete/` folder.
- `SendUserFile` caps at 30 MB and `device_commit_files` at 20 MB/file, so a full-res render can't be handed back directly — deliver a compressed proof and/or write outputs on my PC.
- Keep proxies ≥ the shown clip length (extract 1.5 s, show 1.25 s) so no clip runs short.
