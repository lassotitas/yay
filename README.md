# A Birthday Surprise — Interactive Scrapbook Keepsake

A warm, romantic, single-file birthday surprise built with plain HTML, CSS, and vanilla JavaScript. No build step, no frameworks, and no local dependencies.

## What's Inside

1. **Hero** — Ornamental greeting card with **Open Your Surprise**, revealing section progress dots.
2. **Our Firsts** — First Date, First Puja, and First Trip displayed as tilted Polaroids.
3. **Five Moments I Cherish the Most** — 5 keyboard-accessible 3D flip cards (`preserve-3d` & `-webkit-backface-visibility`) with scrollable backs for long stories.
4. **The Song That Reminds Me of You** — Spinning vinyl record with tonearm, play/pause, progress bar, and support for uploaded `.mp3` files (stored in IndexedDB) or Spotify/YouTube links (official IFrame APIs with native fallback). No autoplay.
5. **A Letter From Me** — Sealed envelope with a burgundy wax seal that opens to reveal a lined parchment letter in handwritten script.
6. **Three Wishes for You** — 3 glowing floating lanterns that reveal wishes with a golden sparkle burst.
7. **Finale** — *"Will you marry me?"* with a runaway **No** button (viewport & safe-area aware, avoids **Yes** and **Customize**, cycles *"Nice try"*, *"Wrong button"*, *"Don't break my heart"*) and a **Yes** celebration with confetti and a closing keepsake card.

---

## How to Run Locally

Because YouTube and Spotify embeds often fail when opened directly via `file://`, run a tiny local server from this folder:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000> in your browser.

---

## How to Customize

1. Click the floating **Customize** button in the top-right corner.
2. Edit names, dates, captions, flip-card stories, song details, the letter, wishes, and finale messages across the tabs.
3. Swap photos by uploading from your device (automatically compressed to max **1200px JPEG**) or pasting an image URL.
4. For the song:
   - Upload an **`.mp3`** file (saved in **IndexedDB**, so it won't blow past `localStorage` limits), **or**
   - Paste a standard **Spotify** or **YouTube** link (auto-converted to an embed URL).
5. All text, settings, and compressed photos auto-save in your browser's `localStorage`. If storage runs low, a clear warning banner appears.

### Backup & Reset
- **Export Backup** downloads a JSON file with your text, photos, and (if present) your uploaded MP3.
- **Import Backup** restores a previously exported JSON backup.
- **Reset** returns everything to the default placeholders (with a confirmation prompt).

---

## How to Share Your Surprise

Click **Download Gift File** inside the **Customize** panel.

This creates a standalone single-file HTML (e.g. `birthday-surprise-name.html`) with:
- All your text, compressed photos, and embedded MP3 baked directly into the file.
- Your text safely escaped against XSS / script injection.
- The **Customize** button, drawer, and editor code completely removed.

You can send that single HTML file directly, or host it on GitHub Pages / Netlify so he can open it on any phone or computer with empty browser storage (hosting over HTTPS is recommended if you use a YouTube embed).

> **Privacy tip:** Never commit your personal photos, real letter, or MP3 to a public repository. Keep the repo with placeholders only, and share your personalized gift file privately.

---

## Accessibility & Motion

- Keyboard accessible across progress dots, flip cards (Enter/Space), envelope, lanterns, and Customize drawer (Escape to close).
- Respects `prefers-reduced-motion` by pausing ambient particles, vinyl spin, lantern float, and confetti.
