# 💿 DiscMatch – Record Store Crate Matcher

**DiscMatch** is a lightweight, single-page web application designed for CD collectors, self-hosted music server enthusiasts (Navidrome, Jellyfin, Plex, Emby), and second-hand crate diggers.

Paste any tracklist (`Artist - Title`) and query the **MusicBrainz database** to discover which **CD compilations and studio albums** contain the highest number of your desired tracks at once—complete with a hit-to-filler ratio and an interactive **Greedy Set Cover** workflow.

---

## ✨ Features

* **Greedy Set Cover Ranking:** Automatically ranks all matching CDs and compilations by the highest number of hits from your wishlist (breaking ties in favor of discs with fewer filler tracks).
* **Tactile Record-Store Experience:** Click any CD jewel case on the right to cross off all matching tracks on your paper wishlist on the left with an animated red felt-tip marker stroke. Remaining CDs recalculate instantly in memory.
* **Hit vs. Filler Ratio:** Every release displays its exact hit count, total disc track count (`Total: X tracks`), and a visual progress bar showing how much of the CD is actual hits vs. filler.
* **3-Stage MusicBrainz Lookup:**
  1. Exact Lucene phrase query (`recording` + `artist`)
  2. Fault-tolerant ASCII/token fallback (handles special characters, apostrophes like *If I Ain't Got You*, and `feat.` credits)
  3. Deep lookup via Recording MBID if search results truncate embedded releases
  * *Includes a strict rate-limit guard (`1 req/s`), HTTP 503/429 exponential backoff, and local `localStorage` caching.*
* **One-Click Store Links & Pickup List Export:** Includes direct search links to **Discogs** and **medimops** per release, plus an exportable `.txt` pickup list containing your selected CDs and any remaining open tracks.
* **Bilingual (EN / DE) & Mobile-First:** Switchable via a brass toggle switch in the header, featuring a mobile bottom navigation bar and a desktop split-pane layout.
* **Zero-Backend / Single-File:** Runs entirely in the browser from a single `index.html` file—no build step, Node.js, or API keys required.

---

## 🚀 Quick Start & Hosting

Since **DiscMatch** runs 100% client-side in your browser, you can either run it locally or host it statically:

1. **Run Locally:** Download `discmatch.html` (or `index.html`) and open it directly in any modern web browser.
2. **Host on GitHub Pages or Your Own Server:**
   * Rename `discmatch.html` to `index.html`.
   * Push the file to your GitHub repository.
   * Enable **Settings → Pages** on the `main` branch—done.

---

## 📋 Input Format

Enter your wishlist one track per line using the `Artist - Title` format (or import a `.txt` / `.csv` file):

```text
Alicia Keys - No One
Mario - Let Me Love You
Mariah Carey - We Belong Together
Usher - Yeah! (feat. Lil Jon & Ludacris)
Ne-Yo - So Sick
```

Parenthetical noise such as `(feat. ...)`, `(Official Video)`, and leading track numbers are automatically stripped before querying.

---

## 🛠️ Tech Stack

* **Frontend:** Vanilla HTML5, CSS3 (Custom Properties, Grid/Flexbox) & ES2022 JavaScript
* **Icons & Typography:** Google Material Symbols Rounded, Fraunces, Inter & JetBrains Mono
* **Data Source:** [MusicBrainz Web Service API v2](https://musicbrainz.org/doc/MusicBrainz_API) (CORS-enabled, no API key needed)

---

## 📄 License

Distributed under the **MIT License**. Feel free to use, modify, and share.
