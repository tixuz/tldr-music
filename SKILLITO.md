# skillito

**skillito** /skɪˈliːtoʊ/ *n.* — an agent skill that consists of exactly one
`SKILL.md`. No `references/` folder, no `scripts/`, no scaffolding. One file the
agent swallows whole. From *skill* + *-ito*, the Spanish diminutive — small,
self-contained, and filling, like a burrito.

Coined on the tl;dr music pipeline (June 2026), where the agent's skill library
splits naturally into two kinds:

- **skillito** — one `SKILL.md`. The whole contract fits in a single read:
  when to trigger, what to do, what good looks like. Examples from our pipeline:
  `humanize` (strip AI tells from copy), `hero-v-from-h` (below).
- **skill-combo** — a `SKILL.md` plus `references/`, templates, or scripts it
  orchestrates. Needed when the contract carries big lookup tables or render
  specs that shouldn't burn context on every load.

## Why the distinction matters

Agents load skills progressively: the description first, the body on demand,
reference files only when needed. A skillito is the cheapest unit of durable
craft — one file, one read, zero indirection. The practical rule we use:

> Start every new skill as a skillito. Promote it to a combo only when a table
> or template outgrows the page. If you do something more than twice, write the
> skillito the same day.

Most of what an agent needs to be permanently good at your workflow fits in
skillitos. The discipline of one file also keeps the writing honest: a skill
that can't explain itself in a single md usually isn't understood yet by its
author either.

## A real skillito: `hero-v-from-h`

Below is an unedited working skillito from our video pipeline — it teaches the
agent how to derive a vertical (9:16) video from a horizontal (16:9) one,
choosing between a static face-aware crop and a sliding "double boomerang" pan
by looking at the frame first. It references local scripts and memory links
(`[[...]]`) from our private repo; they're shown as-is because that's what a
skillito looks like in the wild, not as a runnable kit.

---

```markdown
---
name: hero-v-from-h
description: Derive a vertical (9:16) hero/backdrop from a horizontal (16:9) -h clip — two methods picked by what's IN the frame. Centered single subject → static face-aware crop. Multiple people spread across the wide frame → DOUBLE BOOMERANG panning crop (window pans L→R→L while footage plays forward→reversed) so everyone stays on screen and it loops seamlessly. Trigger phrases — "make -v from the -h", "vertical from horizontal hero", "derive hero-v", "the -h has several people, make a vertical", "pan vertical from wide clip".
---

# hero-v-from-h

Turn an `-h` (16:9) hero into a `-v` (9:16, default 1080×1920) for the full-bleed
lyric video. **Look at the clip first**, then pick the method by what's in frame.

## Decision rule (look, then choose)

Grab a couple of frames (`ffmpeg -ss <t> -i clip -frames:v 1 /tmp/f.png`) and read them.

| What you see | Method | Script |
|---|---|---|
| **ONE subject, roughly centered**, whose face fits a 9:16 column | static **face-aware crop** | `bin/_make_v_from_h.py` |
| **MULTIPLE people / subjects spread across the width** (a static crop would slice someone off) | **double boomerang pan** | `bin/pan_v_from_h.py` |

When unsure, prefer the pan — it never slices anyone; the only cost is motion.

## A. Centered subject → static face-aware crop

    python3 bin/_make_v_from_h.py <hero-h.mp4> <hero-v.mp4> [--center] [--cx <px>]

- Detects the largest frontal face + eyes, centers the 9:16 column on it, and
  **refuses (exit 3)** if the face would be sliced — a face-cutting crop is worse
  than none. On refusal, either supply a real portrait hero OR fall back to the pan.
- `--center` / `--cx <px>` override the column position for subjects turned away from
  camera (no usable face). See [[feedback_hero_prep_rules]].
- Output keeps the subject full and still; loop length unchanged. Feed to
  `loop-hero-to-song.sh` as normal (it boomerangs + loops to song length).

## B. Multi-person wide → double boomerang pan

    python3 bin/pan_v_from_h.py <hero-h.mp4> <hero-v.mp4> [--ease smooth|linear] [--w 1080 --h 1920]

The **double boomerang** (see [[feedback_panning_v_from_wide_h]]) — two ping-pongs
locked together so a D-second source becomes a seamless **2·D**-second -v:

1. **Window position** boomerangs: a 9:16 crop window pans **L → R**, then **R → L**.
2. **Footage time** boomerangs: the clip plays **forward**, then **reversed**.

Forward leg = clip forward + window L→R; return leg = clip reversed + window R→L.
Position AND frames return to the start → no jump, and the slow horizontal Ken-Burns
sweep reveals each person in turn instead of fixing on the middle.

- Output is **silent** (the lyric comp mutes the hero and muxes song audio) and already
  loops cleanly, so pass `--no-boomerang` to `loop-hero-to-song.sh` for this clip.
- `--ease smooth` (default) eases the pan ends (smoothstep); `linear` is a constant
  sweep. Default 1080×1920.

## After either method

Drop the result in the song folder as `hero-v.mp4`, then run the -v branch of
[[full-bleed-lyric-video]] (`bin/stage-lyric-outro.sh <slug> --orient v`).
```

---

*Part of the [tl;dr music](README.md) project — real engineering lessons
compressed into songs you can dance to. The songs:
https://www.youtube.com/channel/UCqZyhikF9IE9rVGx2jsuVJA*
