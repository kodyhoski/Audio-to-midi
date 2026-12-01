# Audio → MIDI

Phone web app that turns audio into MIDI files you can drop into GarageBand (or Logic).

- **Melody mode** – one note at a time (vocals, bass, leads, hummed ideas). Pitch tracking (YIN) → notes with velocity.
- **Drums mode** – finds every hit, sorts it into kick / snare / hat (or kick+hat), or puts every hit on a single note. Tap a hit to fix it.
- Tempo detect, quantize (1/4 to 1/32, triplets, strength), preview the MIDI against the original, save as .mid.
- Everything runs on the phone; nothing is uploaded. Works offline after the first visit.

## Put it online with GitHub Pages (no command line)

1. On github.com, click **+** → **New repository**. Name it `audio-to-midi`, set it to **Public**, click **Create repository**.
2. On the new repo page click **uploading an existing file**. Drag in all the files from this folder
   (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `README.md`) and click **Commit changes**.
3. Go to **Settings** → **Pages**. Under *Branch*, pick **main** and **/ (root)**, click **Save**.
4. After a minute or two it's live at `https://kodyhoski.github.io/audio-to-midi/`.
5. Open that link in **Safari** on your iPhone → Share button → **Add to Home Screen**. Open it once while online so it caches for offline use.

**Updating later:** upload the changed files the same way, and change `VERSION` at the top of `sw.js`
(e.g. `audio-to-midi-v2`) so your phone picks up the new version.

## Getting the MIDI into GarageBand (iPhone)

1. In the app, tap **Save to Files / Share** → **Save to Files** (pick a folder).
2. In GarageBand: open your song → **Tracks view** → **Loop Browser** (loop icon) → **Files** →
   **Browse items from the Files app** → pick the .mid file.
3. Set the song section to **Automatic** first, or only the part that fits the current section comes in.
4. Drag it onto a Keyboard or Drums track (or into empty space for a new track).

**Lining it up:** set the app's tempo to your song's tempo. If your audio was bounced from bar 1, leave
"Start MIDI at the first note" off and drop the MIDI at bar 1.

## Tips

- **Melody:** narrow *Lowest/Highest note* to the part's real range; that stops octave jumps. Raise *Sensitivity*
  (towards -70 dB) to catch quiet notes, lower it to ignore room noise and breaths. *Split repeats* controls how
  easily a new attack on the same pitch starts a new note.
- **Drums:** if it misses ghost notes, raise *Sensitivity*; if it doubles up on flams or reverb, raise *Min gap*.
  The classifier is tuned for kick / snare / hat; toms usually come out as kick or snare, so tap to fix them.
  Note names follow Logic/GarageBand (C3 = MIDI 60, kick C1 = 36).
- If *Detect tempo* is half or double (common for DnB/jungle), tap **½** or **×2**.
