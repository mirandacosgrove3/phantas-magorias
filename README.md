# PHANTAS MAGORIAS

Minimal video-title player for iPad. Thin white text on black; tap a title to open a floating, movable, resizable player.

- **Load videos:** tap "tap to load videos" (or long-press empty space to add more). Videos stay on the device in Safari's site storage — nothing is uploaded.
- **Window:** drag to move, pinch or drag the corner to resize, tap to pause, × to close.
- **Layout:** untouched windows open at a fixed size in whichever spot overlaps other windows and the title text the least (leaning top-right, avoiding text hardest); opening or closing one never moves the others. Once you move/resize one, new windows go into the emptiest space (also avoiding text).
- **Duplicates:** the same file can't be loaded twice; tapping an already-open title brings its window forward.
- **Sound on iPad:** iOS allows one video with sound at a time — all windows keep playing (no pausing), tap a window to give it the sound.
- **Audio lock:** hold a window still to lock the sound to it (thin glassy pink border). A small sound-wave appears left of its title, matching the title's line colour; tap the wave to unlock.
- **Titles:** the topmost window's title glows pink; when another window takes focus it reverse-types into a short line, and types back out when its window closes.
- **Databases:** the folder icon in the bottom row (while renaming) opens your databases — separate video lists, each with its own titles. With only one, it goes straight to naming a new one; otherwise tap a name to switch (current in pink, with its video count), hold a name to rename it, or + for a new one. A video used in several databases is stored once.
- **Rename:** tap-and-hold a title — it cuts itself away, a pink caret blinks, and a two-ring wheel rises in the bottom-right. Outer ring: letters, three per rounded segment (abc … yz). Inner greyish ring: numbers (123, 456, 789, 0). Spin either ring with one finger or tap a segment; the pink segment's characters show in the centre — tap one to place it. Corner pieces: a thin pull tab (top-left) — pull it up-left (or tap) and a full keyboard unfolds out of the corner and takes over the bottom of the screen (the wheel steps aside): a uniform 10-wide grid running edge to edge: kaomoji strip (touch to stop, drag to scroll, tap to place) with redo and backspace, number row, QWERTY with a teal OK after l, and shift … m, + videos, red cancel. The bottom control row hides while it's out. Its own top-left handle folds it back into the wheel (tap, or push it down-right). Top-right is split: redo (upper half) and backspace (half nearer the hand). Heart = kaomoji set (bottom-left), shift (bottom-right: tap = next letter, double-tap = caps lock). Corner pieces follow the wheel's edge. Along the bottom centre of the screen: cancel (red), + videos, keyboard icon (raises the iPad's own keyboard), OK (turquoise).
- **Collapsed lines:** rainbow, one hue per line, a full spectrum every 12 lines, then it loops.
- **Reset:** two-finger tap on empty space (or spacebar) closes everything and scrolls to top.
- **Fullscreen:** three-finger tap on empty space, or press F.
- **Local mode:** drop `index.html` in a folder with the videos listed in `MANIFEST` and they load automatically.

Edit `index.html` on github.com (press `.` for the editor); Pages redeploys on each commit.

**After editing by hand, change the `BUILD` stamp in index.html** (any new value). The installed iPad app compares it against the live copy on launch and reloads itself when it differs.

## Hold menu (crop / trim / sound)
Hold a playing window: three bubbles pop out around your finger. Drag onto one and let go, or let go in the middle and tap one.
- **top - sound**: locks the audio to that window (pink border). Pick it again to unlock.
- **bottom-left - crop**: full-screen editor. Drag the box or its pink corners; free, 1:1, 4:5, 16:9, 9:16, reset.
- **bottom-right - trim**: full-screen editor. Drag the pink start/end handles, drag the middle to slide the range, tap to scrub.
Crop and trim are saved per database item, so the same video can be cut differently in different databases.
Trim suggestions: the trim editor scans the start and end of the video and marks suggested cuts right on the timeline (red hatching plus a chip): an end card such as Instagram's logo/username outro (found as the last hard change in the final few seconds, so it fits each file), plus black lead-ins and fades to black. Tap a chip to apply it.
Playback modes: pull out the trim (scissors) bubble, then keep going up to the play bubble that sprouts from it (or tap trim once, then tap play). Modes: normal, boomerang, slo-mo boomerang, duo (fast rewind), echo, long exposure, slo-mo, fast, reverse. Boomerang/duo/reverse record one pass of the clip (trim range, a few seconds max) and play it back and forth, so trim first to choose the moment. Saved per database item.
Universal adjustments (Saturn icon in the bottom bar while renaming): per-database settings that layer over every video's own edits: auto-cut end cards / black starts, max length, same crop ratio, corners, same playback mode, filter look + brightness/contrast/saturation/hue, and blend mode. Live preview; cancel reverts.
Focus: holding a video lights it with a prism halo and dims the rest; letting go removes the bubbles but keeps the focus until you tap elsewhere.
Title hold menu (Y shape): up-left Aa = rename (wheel keyboard etc.), up-right planet = universal adjustments, with branches off the planet: camera (video manager) above-right, folder (databases) to the right. Near edges the shape slides inward instead of flipping.
Video manager: every stored video with size, length, resolution, which databases use it, its edits and whether it's open; add/remove from the current list; delete for good (tap twice); per-file save progress while importing; storage used/free and a "keep them" button that asks Safari not to clear the cache.
Universal: "tidy up now" (arrange) lays the open videos out once in rows that fill the screen at each video's own shape (no cropping). Auto-cut scans are saved per video and run in the background for the whole list (and new imports) while a cut toggle is on, so new videos are treated the moment they open.
The rename bar is now just cancel / iPad keyboard / OK; + videos, databases and the planet live in the title hold menu.
Universal also has "open all" (opens every video in the list one after another) and "cut off start / cut off end" (a strict number of seconds shaved off every video).
Memory manager (gauge, branching off the planet below the folder): live fps and stutters, decoding load, estimated video memory; open videos heaviest first with their effects and a close button; playback effects grouped; universal features costed; storage; and tips for what would help most.
Two-finger tap / spacebar now also clears every saved edit in the current list (crops, trims, playback modes, universal settings), with a few seconds to undo. The background end-card scanner waits while 3+ videos are open or playback isn't smooth.
CRT tv (Saturn → look): two sliders, "crt tv" (intensity, 0 = off) and "tube curve" (the fisheye shape: the whole main screen is repainted into one picture and bent once per frame on the GPU, like a TV; touches are mapped back through the curve; panels, menus and focus ease it flat); tube overlay over everything (scanlines, phosphor grille, rounded tube corners, curved edge falloff, glass glint, slow refresh roll, colour fringe on text, a little tube contrast on videos). Optical only, so taps land exactly where they look; eases off while panels and menus are open.
Tube resolution (240 / 360 / 480 / 720 / full, default 480): videos render at that many lines (text always stays sharp) and scales up softly; videos are cut and shrunk to their on-screen size before upload; scanlines match the line count; works flat too (curve 0).
Imperfections slider (Saturn → look, needs crt tv on): whole-screen colour fringing, horizontal smear, bloom, static, line jitter, a rolling tracking band and flicker, all in the same single tube pass; goes quiet under panels.

## Start / lock screen
Visitors with no videos on their iPad see a black screen with one line in the same type as the titles: phrases about uploading a video type in (each newest letter in the next rainbow colour, turning white when the next lands), reverse-type and collapse into a small rainbow line. Tap anywhere to go straight to the iPad picker (Photos, Files incl. AirDropped videos in Downloads, iCloud, camera); dragging a video in from Split View works too. Adding a video unlocks with a rainbow sweep.

Behind the text, the open list's videos drift sideways in four bands, two above and two below, clips piling over one another (10–65% overlap, lanes overlapping too, varying speeds so they pass through each other) with a random blend (screen, lighten, difference or exclusion) where they cross. Owner settings: on/off, drift speed, overlap amount.

Secret way in: three quick taps toward the bottom-right corner. That area never opens the picker, so nothing visible happens. The same triple-tap on the app's empty black space toggles owner mode on an iPad that already has videos. That iPad becomes the owner's: it never shows the lock and gets "owner settings" at the bottom of Saturn.

## Owner settings (published for everyone)
config.json in this repo is read by every visitor's app on load. The owner panel edits it: when the lock shows (until their first video / every visit / never), phrases, text size (% of the title size), pace, rainbow line, a preview (leave it with the triple-tap), and "everyone's app": a starting look copied from the owner's current Saturn settings, which visitors keep until they change it. "Publish to everyone" writes config.json through the GitHub API with a fine-grained token (this repo only, Contents read & write) that's stored only on the owner's iPad. GitHub Pages serves the new file in about a minute.
The title list ends with a pink "complete session" line: it closes every video and returns to the start screen, keeping all settings, edits and stored videos; adding a video unlocks again.

## Upload editor

Every new video opens in a preview before it's added: turn it with "rotate ↻" (quarter turns, lossless: only the display matrix changes), drag the crop box (free / 1:1 / 4:5 / 16:9 / 9:16) and the two handles on the timeline (or slide the pink range) to pick the part to keep. "add" keeps it, "skip" drops it, "full" resets both. With several files there's a counter and "add the rest as is".

The length is cut for real before storing, so storage only holds what you kept: the encoded frames are copied untouched (no re-encode, no quality loss, sound and rotation kept), starting from the keyframe at or before your start; the few frames before your start are hidden with a trim. That's done by `mp4box.min.js` (mp4box.js, bundled), loaded only when a cut runs; .mp4 / .mov only, anything else is kept whole with a trim. The crop is saved as the video's crop.

Saturn → length → "cut on upload" (a slider, off up to 2:00) sets where the length starts in the editor; off = the whole video.

## Bursts (photos → stop motion)

Tapping to add (lock screen, empty list, long-press, the add buttons) opens two gooey bubbles by your finger (the same bubble style as the hold menus): **video** or **burst**. A burst takes up to 15 photos at a time and opens a preview: drag thumbnails to reorder, × to remove, + to add more; the speed slider goes from 25 fps down to 1.5 s a photo; transitions are cut / fade / flash / slide / zoom, plus bounce (plays back and forth); the frame can fit the first photo or be 1:1 / 4:5 / 9:16 / 16:9. Photos open one at a time and are shrunk right away (long side ≤ 2048), so 15 full-size phone photos don't run Safari out of memory. "add" makes it into a real H.264 .mp4 on the iPad (WebCodecs, needs iPadOS 16.4+), at most 1280 px on the long side, repeated to at least ~2 s, and it's stored like any other video (titled "burst · N photos").

## Upload status

A thin line at the top says what's happening with every add: picked → editing → preparing → saving (with a progress line, estimated from how fast the last saves went) → "added ✓" with how much storage is used. When a save fails it says why in red (e.g. storage is full); a different video whose name is already taken gets its own name instead of silently counting as already added, and picking something that's already there says so.

## Size on upload (4K → 1080p)

Saturn → length → "size on upload": full / 1080p (default) / 720p. When you add a video bigger than that (4K from an iPhone), the kept range is re-encoded smaller as H.264 on the iPad, with the sound copied untouched and the rotation kept. It decodes with WebCodecs where the iPad supports the codec; otherwise it plays the clip through once in the background (real time) and records the frames. The status line shows the progress and the size before → after. If it can't, it adds the video full size and says so. "make the videos already here that size" (tap twice to confirm) re-encodes every bigger video already in the list, one at a time in the background, keeping crops, trims and titles.

## Updates never interrupt adding

The app reloads itself when a newer version is published, but never while a picker is open, an editor is up, or videos are saving (coming back from the picker used to trigger the reload and drop the picked video). After an update it says "updated ✓" with the version time.

Tip for long / 4K videos from Photos: in the picker, the options button lets you set Format from Automatic to Current, which skips iPadOS's own compression step (slow, and it can fail silently on long clips).

## Erase everything

Saturn → length → "erase everything" (tap twice, shown in red): reloads, then before anything opens storage deletes every stored video, every list and its edits, and every leftover store; owner mode, token and lock settings stay. The top line then shows the storage used before → after.

## Clean up storage

Saturn → length → "clean up storage" (tap twice). Moves every stored video, exactly as it is now (converted small copies and 4Ks not converted yet), into a brand-new store one at a time, removing each from the old store as soon as it is safely copied (so it needs little free space). If it stops (full storage, closing the app) it says where and why, and tapping again carries on; until it finishes the app reads both stores, so nothing goes missing. At the end it deletes the old store and any leftovers (that is what makes Safari let go of space) and reloads.

Why it was needed: cuts and conversions used to save a video as thousands of small slices of the original file, and Safari could copy the whole original for each slice (a few GB of videos became 100+ GB of website data). Cuts now copy one continuous range, and conversions write plain in-memory buffers.
