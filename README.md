# Website Image Optimizer

**Live app:** https://backheart.github.io/convert_to_Webp/

I was working on a client's project for Ndagire Mariam Media (NMM): https://ndagiremariammedia.com, when a thought hit me: soon, this page would be opening as a real website on the internet, not just on the computer it was built on. Then I thought about it opening on someone's phone. Most of my files were large JPG photos.

Then I thought about converting every single file to WebP and reconnecting each one in its place. *Click each photo,* I thought to myself, so many of them. So much work.

*Can't there be a shorter way to convert files without moving or touching anything in VS Code? Think, think, Suuna...*

I remembered that there was a tool like that, though I forgot its name, and it could only convert a single photo at a time. I didn't want to redo all my HTML.

I thought about the easiest way to handle this: AI.
But then I thought about uploading files, private client work. And what if I don't have internet?
What if there was a tool that could do the work for you, where everything stays on your computer, and you don't even have to download the tool? It just runs in your browser.

I wasn't sure if a serious program could be built with HTML, CSS, and very little JavaScript.
I'm a learner, so with the help of AI, we built this tool. I fixed things here and there, then asked AI how to solve the tricky JavaScript parts. No worries, I'm learning code little by little. Right now I'm focused on cloud systems and Python, though I'll soon embark on JavaScript because I love flashy designs (for now, I do them in Figma). Anyway, let's get back to the point.

I've tested **Website Image Optimizer** on the website I was building (https://ndagiremariammedia.com). It's stable and gets the job done, and I keep adding or removing features to make it better.

## How It Works

1. Open **Website Image Optimizer** in **Chrome or Edge** on a computer (no install, no sign-in). Processing happens locally in the browser; when offline, Google Fonts simply fall back to system fonts.
2. **Choose site folder** (or drag and drop a folder) to scan JPG/PNG files and see which HTML/CSS files reference them, or **Choose images** / drop loose files for a **Download** workflow.
3. Adjust **Max width** (`1920`, `1200`, `800`, or `Keep dimensions`) and **Quality** (`50`–`95`), and click any image name to compare Original vs. WebP with pan/zoom and live quality testing.
4. Click **Optimize**. For a site folder, the app writes a backup folder (`_originals_<timestamp>` with `undo-log.json`), saves the smaller `.webp` files, updates HTML/CSS references (`src`, `href`, `poster`, `data-src`, `srcset`, and `url()`), and removes originals only when no text file still mentions their name.
5. Use **Undo last run** to restore from the latest backup, or **Reset** to clear the UI.

## Notes & Limitations

- Always work on a **copy/backup** of your site before optimizing.
- **Undo behavior:** **Undo last run** is disabled for single/loose image downloads because no folder backup is created in that mode.
- Images not referenced by HTML/CSS, or where WebP isn't smaller, are left as is.
- Folder read/write requires a Chromium browser with File System Access API support (`showDirectoryPicker`).
- React, Vue and similar projects are only partly supported: paths in component files are not updated. 