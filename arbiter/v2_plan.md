# Demo video v2: plan and voiceover script (for Will's approval)

**As built, Dec 18 2026.** The render is done:
- `arbiter/demo_v2.mp4` (1920×1080, 30 fps, **2:57.0**, 3.0 s under the 3:00 limit);
- `arbiter/demo_v2_720p.mp4`, a phone copy (19.4 MB);
- `arbiter/demo.mp4` (v1) is unchanged.

**Changed Dec 19 2026, at Will's request (1:04 to 1:28):** the glass ball no longer rides up tree 1.
- Its pieces stream into the trunk and the glass melts away, so only a light is left inside the tree.
- The light climbs the field's real path branch by branch, with the camera following it.
- It ends inside the leaf, which glows from within, then stays purple.
- At 1:24 it leaves the leaf and turns back into the ball for the three-balls shot.

The length, line times and every other shot are the same. The old frames are kept in
`data/interim/arbiter_video_v2/film/world_old_ball/`, and the old video as `arbiter/demo_v2_old_ball.mp4`.

The voice isn't recorded yet, so the order changed: the film was rendered first, at a slower pace than the script
needs, and gets tightened to Will's takes afterwards. The Blender part runs 70 s (the 60 s world film plus the 10 s
county shot, not 60.5 s in all as in section 2), so from "How it's built" on, everything is 9.5 s later than in
section 3. The captions show each line at these times (the window is how long its caption stays up):

| Line | Starts | Window | Line | Starts | Window | Line | Starts | Window |
|---|---|---|---|---|---|---|---|---|
| A1 | 0:00.0 | 8.3 s | B3 | 0:57.6 | 9.0 s | D4 | 2:10.0 | 4.5 s |
| A2 | 0:08.3 | 8.9 s | B4 | 1:06.6 | 18.0 s | D5 | 2:14.5 | 5.5 s |
| A3 | 0:17.2 | 6.2 s | B5 | 1:24.6 | 12.0 s | D6 | 2:20.0 | 5.1 s |
| A4 | 0:23.4 | 6.7 s | B6 | 1:36.9 | 9.7 s | E | 2:25.0 | 9.8 s |
| A5 | 0:30.1 | 6.4 s | C | 1:46.6 | 8.9 s | F | 2:34.9 | 6.0 s |
| B1 | 0:36.9 | 7.7 s | D1 | 1:55.8 | 5.6 s | G | 2:40.9 | 10.4 s |
| B2 | 0:44.6 | 13.0 s | D2 | 2:01.4 | 3.8 s | H | 2:51.3 | 5.7 s |
| | | | D3 | 2:05.2 | 4.8 s | end | 2:57.0 | |

At the spoken times in section 3, the B lines leave about 12 s of spare time in the film. That spare time is what gets cut once
the takes are in, and it is also the room for slower reads elsewhere, since the total must stay under 3:00.

The rest of this file is the plan as approved.

## Read this first
- **Runtime:** about **2:47.5**, which leaves 12.5 s under the 3:00 limit for slower reads.
- **What stays:**
  - the opening (0:00–0:36.6);
  - everything from "How it's built" to the end card.
- **What's new:** a 60-second Blender film of the model, where the sim and county clips used to be.
- **Voice first, render second:** Will records the voiceover before anything is rendered. Each Blender shot is then
  cut to the length of his read, so the film fits his pace and not the other way round.
- **How the script works:**
  - **SHOW** is what's on screen.
  - The quoted line is what Will says.
  - "say:" gives the way to read a name or number.
  - Times assume about 150 words a minute.
- **Numbers:** every number in the script and on screen is already on the live site. Nothing new is claimed.

---

## 1. The current video (v1), section by section

Times are from `markers.json`, written by the screen recorder, and were checked against stills taken from demo.mp4.

| # | v1 time | What's on screen | v2 |
|---|---|---|---|
| 1 | 0:00.0–0:08.3 | Splash: the icons turn into U-N-S-O-W-N, then the title "Seeing the fields that never got planted." | **Keep** |
| 2 | 0:08.3–0:36.6 | 3D flight over real NISAR radar. Dickey County colours from 0:17.2, fields rise from 0:23.4, "12.8% vs Model 8.4%" from 0:30.1. The flight stops at 0:35.3 and holds. | **Keep** |
| 3 | 0:36.6–0:42.5 | Scrolls back to the top and clicks "Try the live demo" | **Cut** (the button leads to the sim, which is being replaced) |
| 4 | 0:42.5–1:11.6 | Live demo (simulate page): threshold to 5 dB, then 2 dB; "A flood year" and "Dickey County" presets; sweep chart | **Replace** with Blender |
| 5 | 1:11.6–1:28.4 | Every county page: Sargent County map (the next page loads at 1:28.4) | **Replace** with Blender |
| 6 | 1:28.4–1:37.4 | "How it's built" title, then scroll to the data-source cards (on screen from about 1:32) | **Keep** |
| 7 | 1:37.4–2:06.9 | Pipeline layer stack on one 10 km square in Sargent County. Cards: Download 1:38.5, Fields 1:43.5, Neighbors 1:47, Examples 1:52, Model 1:56.5, County 2:02 | **Keep** |
| 8 | 2:06.9–2:16.7 | "Checked on counties it never saw": hide-a-county map, 0.90, 0.77, 0.86 | **Keep** |
| 9 | 2:16.7–2:22.7 | "Built with" | **Keep** |
| 10 | 2:22.7–2:31.1 | "What's next": the road of days | **Keep** (plus a 2 s hold on the last frame for the voice) |
| 11 | 2:31.1–2:36.8 | End card (0.7 s fade, 5 s card) | **Keep** |

---

## 2. The new Blender segment (v2 0:36.6–1:37.1, 60.5 s, 1,815 frames at 30 fps)

**Idea:** follow one real field, "Likely never planted" (68 acres, Dickey County), from radar to county number. The
model is shown as an exaggerated 3D machine. The data comes from the files behind the site's "Inside the model" page:
- `assets/model.js`: three real example fields, each with:
  - its 18 passes compared with its neighbors;
  - its real path through tree 1 (five questions, thresholds, values, answers);
  - its chance after every tree.

  The same file has the input shares (70% from neighbor comparisons).
- `assets/model3d.js`: all 6,988 Dickey fields with their chance and acres. Their acre-weighted average is 8.41%,
  which matches the site's 8.4%.

**Look:**
- **Stage:** a black void with a faint reflective floor.
- **Colours:** Apple colours only, never red.
  - Blue `#2997ff`: soil echo.
  - Green `#30d158`: leaf echo.
  - Cyan `#64d2ff`: neighbors.
  - Purple `#bf5af2`: unplanted.
  - White `#f5f5f7`: light, text.
- **Lighting and lens:** glowing lines, glass-like trees, shallow depth of field, motion blur, soft bloom.
- **Labels:** set in SF like the rest of the video and added after rendering, from anchor points Blender exports per
  frame (the same method as the site's layer stack). They stay sharp and can be fixed without re-rendering.

**Unique-visuals rule:** all geometry is new. The film does not reuse:
- the NISAR satellite model from the opening;
- the fields-rise extrusions;
- the site's layer stack;
- the road;
- the model page's 3D view;
- the "Why radar" scene.

Where a layout is an illustration rather than a map (the neighbor tiles, the county mosaic), a small corner tag says
"Real values, illustrated layout".

| Shot | v2 time | Length (frames) | What it shows | Camera | Labels (added after) |
|---|---|---|---|---|---|
| **B1** One field, 18 passes | 0:36.6–0:43.6 | 7.0 s (210) | The field as a dark soil slab with faint drill rows, floating in the dark. 18 thin rings of blue light drop from above, one per real pass date, speeding up. Each leaves a green bead (leaf echo) and a blue bead (soil echo), which slide back into two rows of 18 behind the field. | 35 mm, f/2.8. Starts at grazing height on the slab edge, dollies back and cranes up 25° with a 12° orbit. | Mar 12 … Oct 14; "leaf echo", "soil echo" |
| **B2** Against its neighbors | 0:43.6–0:55.1 | 11.5 s (345) | The camera pulls back. The field sits among about 400 neighbor tiles, whose rows blend into one cyan line: the typical field nearby (0 dB). The field's 36 beads slide to their real offsets from it, each tied to the line by a bar. May 23 (+6.1 dB) and Jul 22 (−4.1 dB) flare brightest. Then 107 input tokens form, sized by what the model learned from each; the cyan "vs neighbors" ones make up 70% of the total. | 28 mm. Cranes to a 55° look-down with a 20° orbit; rack focus from the field to the bars. | "the typical field nearby", "May 23 +6.1 dB", "Jul 22 −4.1 dB", "70% of what the model learned" |
| **B3** One photo teaches it | 0:55.1–1:02.1 | 7.0 s (210) | A bright scan line sweeps the tiles: the Jun 30 camera photo. About 1 tile in 17 turns purple, the examples (3,092 of 53,335). Thin threads rise from the tiles and braid into trunks, and a forest grows out of the ground. | 24 mm, low. Dollies forward as the forest rises; ends looking up at tree 1. | "Jun 30 photo", "3,092 examples of 53,335 fields", "the photo only teaches; the model sees only radar" |
| **B4** Tree 1 asks five questions | 1:02.1–1:18.1 | 16.0 s (480) | Tree 1 as a large glass-and-light structure, five levels deep (32 leaves). The field arrives as a glowing orb, its 107 numbers orbiting as chips. At each of five gates the real question appears, a yes or no lights, and the orb drops down the taken branch (no, yes, no, yes, yes). Untaken branches dim. At the leaf, a nudge pulse brightens the orb. | 50 mm, f/2.0. Follows the orb down in a slow banking curve and racks focus to each gate; ends wide on the lit path. | The five real questions, e.g. "Leaf echo vs neighbors, Jul 22: below −1.09 dB? −4.08 → yes" |
| **B5** 400 trees, three fields | 1:18.1–1:28.1 | 10.0 s (300) | Rising out of tree 1 reveals all 400 trees in a 20 × 20 grid fading into fog. Three orbs (the three real example fields) streak through row by row. A ring around each fills along its real chance curve: 98%, 0% and 50% by tree 400. | 35 mm. Cranes up to a high wide view, then tracks alongside the orbs with motion blur. | Tree counter 1 → 400; "Likely never planted 98%", "Planted on time 0%", "A hard one 50%" |
| **B6** Every field adds up | 1:28.1–1:37.1 | 9.0 s (270) | The orbs drop to their tiles. The camera pulls back to all 6,988 Dickey fields as a mosaic sized by acres, each glowing purple by its real chance. Light particles rise from each tile in proportion to chance × acres and assemble into a 3D "8.4%". Fades to black in the last 0.5 s. | 35 mm. Pulls back and tilts up after the particles; holds on the number. | "6,988 fields in Dickey County"; "8.4% estimated, farmers reported 12.8%" |

**Render settings:**
- Blender 5.2.2 headless, Cycles on the Mac's GPU (Metal), 1920×1080, 30 fps.
- 64 samples plus the denoiser; 128 for B4's glass.
- Motion blur, camera depth of field, "Standard" colour (as the site's renders), bloom in the compositor.
- Frames go to `data/interim/arbiter_video_v2/film/<shot>/`. Scripts go in `scripts/film_scene/` (one file per shot).

**Render time on this Mac (estimate):** about **4 hours** for the full segment, likely between 3 and 5. Measured
earlier on this Mac:
- the site's layer stack: about 3 s a frame at 1080×1000;
- the photoreal "Why radar" scene: 10–15 s a frame at 1280×720, and about 30 s at 1600×900.

These shots are stylised like the stack, but have twice the pixels plus depth of field and motion blur.

| Shot | Frames | Est. s / frame | Est. time |
|---|---|---|---|
| B1 | 210 | 5 | 18 min |
| B2 | 345 | 6 | 35 min |
| B3 | 210 | 7 | 25 min |
| B4 | 480 | 11 | 88 min |
| B5 | 300 | 8 | 40 min |
| B6 | 270 | 8 | 36 min |
| **Total** | **1,815** | | **≈ 4 h** |

**Before the full render:**
1. 10 test frames per shot at half size (about 15 minutes in all).
2. A Gemini look at the stills, with each claim checked against the pixels.
3. A contact sheet for Will.
4. The full render runs overnight.

**Fallback if time gets short:** Blender's faster EEVEE engine. It isn't measured on this project yet; roughly 1 s a
frame, so about 30 minutes, with softer depth of field and glass.

---

## 3. Timeline and voiceover script (v2)

About 376 spoken words over 2:47.5. Each line's spoken time at 150 words a minute is in brackets.

### A. Opening (kept; v1 0:00.0–0:36.6)

**A1 · 0:00.0–0:08.3**
SHOW: splash icons turn into U-N-S-O-W-N; the title "Seeing the fields that never got planted."
> "I'm Will, and this is Unsown. It estimates how much farmland was too wet to plant, using radar from space." *(8.0 s)*

**A2 · 0:08.3–0:17.2**
SHOW: the 3D flight starts over the 12 counties.
> "This is real radar from NISAR, NASA and ISRO's new satellite, over twelve counties in North and South Dakota." *(7.6 s; say: NISAR "NYE-sar", ISRO "IZ-roh")*

**A3 · 0:17.2–0:23.4**
SHOW: Dickey County: green fields, deep blue patches.
> "Dickey County: green is crops in July, deep blue is ground still soaked in May." *(6.0 s)*

**A4 · 0:23.4–0:30.1**
SHOW: fields rise into columns.
> "Fields rise by their chance of never being planted; the model never saw this county's answers." *(6.4 s)*

**A5 · 0:30.1–0:36.6**
SHOW: the two blocks, FSA 12.8% and Model 8.4%.
> "Farmers reported 12.8 percent unplanted. The model estimated 8.4." *(5.2 s; say: "twelve point eight", "eight point four")*

### B. Blender film (new; 0:36.6–1:37.1)

**B1 · 0:36.6–0:43.6**
SHOW: one field, 18 rings of radar, beads forming two rows.
> "So how does it work? Take one field. NISAR passed over it eighteen times, March to October." *(6.8 s)*

**B2 · 0:43.6–0:55.1**
SHOW: the neighbors, the cyan line, the bars, the 107 tokens with 70% in cyan.
> "Each pass gives a leaf echo and a soil echo, compared with the fields around it. Seventy percent of what the model learned comes from those comparisons." *(10.8 s)*

**B3 · 0:55.1–1:02.1**
SHOW: the white scan, purple examples, the forest growing.
> "A clear photo from June 30 taught it, with 3,092 examples of unplanted fields." *(6.8 s; say: "three thousand ninety-two")*

**B4 · 1:02.1–1:18.1**
SHOW: tree 1, the orb, five questions, the lit path.
> "The model is 400 small decision trees, each asking up to five yes-or-no questions. In tree one, this field's July leaf echo is four decibels below its neighbors', and its answers nudge its chance up." *(15.2 s)*

**B5 · 1:18.1–1:28.1**
SHOW: the forest of 400; three orbs racing; chance rings.
> "After all 400 trees, its chance is 98 percent. A field planted on time ends near zero; a hard one, near half." *(9.6 s)*

**B6 · 1:28.1–1:37.1**
SHOW: 6,988 field tiles; particles build "8.4%".
> "Adding up every field's chance, acre by acre, gives one share for the county: 8.4 percent for Dickey." *(8.0 s)*

### C. Data sources (kept; v1 1:28.4–1:37.4)

**C · 1:37.1–1:46.0**
SHOW: "How it's built" title, then the data-source cards.
> "Here's how it's built. NISAR makes the estimate; a camera satellite and field maps teach it; farmers' reports check it." *(8.0 s)*

### D. Pipeline on one real square (kept; v1 1:37.4–2:06.9)
The lines are timed to the six cards. Card times are read from stills to about ±0.5 s; the exact frames get set from
the footage during assembly.

**D1 · 1:46.3, Download card**
> "This is the real pipeline on one 10 kilometer square: eighteen radar passes from NASA," *(5.6 s)*

**D2 · 1:52.0, Fields card**
> "averaged over each field's outline," *(2.0 s)*

**D3 · 1:55.7, Neighbors card**
> "then compared with the typical field around it." *(3.2 s)*

**D4 · 2:00.5, Examples card**
> "Purple fields are the photo examples which teach it." *(3.6 s)*

**D5 · 2:05.0, Model card**
> "Then the trees give every field a chance; brighter blue is likelier." *(4.8 s)*

**D6 · 2:10.5, County card**
> "And the chances add up to one share per county." *(4.0 s)*

### E. Checked on counties it never saw (kept; v1 2:06.9–2:16.7)

**E · 2:15.5–2:25.4**
SHOW: the hide-a-county map, 0.90 / 0.77 / 0.86.
> "Every score is on counties it never saw: 0.90 correlation on the first twelve, 0.77 across 97." *(9.2 s; say: "point nine oh", "point seven seven")*

### F. Built with (kept; v1 2:16.7–2:22.7)

**F · 2:25.4–2:31.4**
SHOW: the "Built with" chips.
> "Built with Python, XGBoost, Blender and Three.js, on Cloudflare." *(5.2 s; say: "X G boost", "three J S")*

### G. What's next (kept; v1 2:22.7–2:31.1, plus a 2 s hold)

**G · 2:31.4–2:41.8**
SHOW: the road of days; the "Check against the final count" and "Run it during the season" cards.
> "It still counts too few acres. Next, I'll check it against FSA's final numbers in January, and run it during the season." *(9.6 s; say: "F S A")*

### H. End card (kept)

**H · 2:41.8–2:47.5**
SHOW: Unsown, the site address, "Built for Arbiter Hacks V1".
> "Try the live demo at the link on screen. Thanks for watching." *(4.8 s)*

**Every claim, checked against the site's data:**
- 18 passes, Mar 12 to Oct 14, leaf (HV) and soil (HH) echo.
- 70% of what it learned is from neighbor comparisons (0.7014).
- 3,092 of 53,335 examples.
- 400 trees, up to five questions each.
- Tree 1 path: Jul 22 leaf echo −4.08 dB vs neighbors, leaf nudge +0.44.
- Chances 0.9829 / 0.0004 / 0.4983.
- Dickey 8.4% estimated vs 12.8% reported. The acre-weighted average of all 6,988 fields is 0.0841.
- 0.90 and 0.77.
- 185k vs 255k acres ("counts too few acres").
- FSA final numbers January 2027.

**Note:** the Sargent County card in section D also says 8.4% (against 11.8% reported). Dickey and Sargent really do
both come out at 8.4%. The script doesn't say the Sargent number aloud, so the two don't sound like a mistake.

---

## 4. Recording and syncing the voice

**Record (about 30 minutes):**
- **Phone:** iPhone Voice Memos. In Settings › Apps › Voice Memos, set Audio Quality to **Lossless** and leave
  "Enhance Recording" off. Any external mic Will has is better still.
- **Room:** small and soft, like a closet of clothes or a bedroom with curtains, with fans and AC off.
- **Phone position:** on a stack of books at mouth height, 15–20 cm away, speaking just past it rather than into it.
- **Takes:** one recording per line ID (A1 … H, 19 files), each named by its ID. Say the line 2–3 times in each file
  with a 2-second pause between takes, then keep 10 seconds of room silence in one extra file.
- **Pace:** natural speaking speed. If a line in a kept section runs more than half a second over its window, re-read
  it a little faster rather than slowing the video.
- **Transfer:** AirDrop everything to `~/SI/arbiter/voice/`.

**Process (ffmpeg, nothing to install):**
- Pick the best take of each line by speech length and level.
- Clean it up: remove low rumble (80 Hz high-pass), apply light noise reduction from the room-silence file and gentle
  compression.
- Set loudness to −16 LUFS, peaks at −1.5 dB.
- Output 48 kHz AAC at 192 kbps.

**Sync:**
- **Placement:** each line starts 0.3 s after its cue time above; the D lines land on their cards.
- **Blender shots** are cut to Will's actual takes before rendering (take length + 0.6 s), inside the 3:00 budget.
- **Kept footage** is fixed. If a take runs a little long, that section's last frame is held (up to 1.5 s). Beyond
  that, the line gets re-read.
- **Captions:** the caption band now shows Will's own words. Each line is split into short phrases, timed from the
  take, and never overlapping (v1 had a 0.6 s overlap at each caption change).
- **No music** by default.
- **Checks:**
  - total under 3:00;
  - measured loudness;
  - captions match the audio;
  - the voice spot-checked against the picture at every cut;
  - stills reviewed;
  - a 720p phone copy made.

---

## 5. Build order after approval

1. Will records the voice (about 30 min). Optional: a silent "record-along" video with each line and a countdown,
   for practice.
2. Process the voice, measure every take, and fix the Blender shot lengths.
3. Build the Blender scenes, run test frames, have Gemini review them, and send Will a contact sheet. Then the
   overnight render (about 4 h).
4. Assemble v2 with a new step script. Save it as `~/SI/arbiter/demo_v2.mp4`; v1 stays as it is.
5. Run the checks above, then make a 720p copy for the phone.

## Decisions for Will
1. **Cut point:** the opening ends at 0:36.6 on the "12.8% vs 8.4%" view. The scroll-back and "Try the live demo"
   click (0:36.6–0:42.5) is dropped, since its sim is gone.
2. **County explorer:** the Sargent County clip (1:11.6–1:28.4) goes with the sim. Putting it back adds 16.8 s and
   takes the video past 3:00, so something else would have to go.
3. **Live demo:** v2 no longer shows anyone using the live demo; the end-card line points to it. Option: a 4-second
   clip of the threshold slider before the end card (total about 2:51.5).
4. **Captions:** keep a caption band showing Will's words (recommended: judges often start videos muted), or none.
5. **Script:** read it aloud once, and change any line that doesn't sound like you.
