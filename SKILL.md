---
name: slidelab-carousel
description: End-to-end workflow for turning an idea or source material into editable HTML/CSS social media carousel slides, previewing them visually in SlideLab, and exporting clean PNGs after approval.
---

# SlideLab Carousel Production Skill

Turn any topic, notes, or long-form content into a clean, on-brand HTML/CSS carousel—previewed and visually refined in **SlideLab** (`https://github.com/brhm-labs/slidelab`) before exporting final PNGs.

---

## Step 1 — Load Brand Profile (One-Time Setup)

1. Look for `brand-profile.md` in the current project folder (or skill directory).
2. **If `brand-profile.md` exists:** Read it and follow its colors, fonts, dimensions, language, direction (`LTR` / `RTL`), and tone strictly.
3. **If `brand-profile.md` does not exist:** Run a quick **5-question onboarding interview** before writing any slides:
   1. **Brand / Page Name & Handle** (e.g., `@yourhandle`)
   2. **Niche & Target Audience** (who are you talking to, and what do you teach/share?)
   3. **Visual Style — Colors & Fonts** (primary, background, text, accent colors + preferred heading/body fonts, plus slide size—default `1080×1350` or `1080×1440`)
   4. **Language & Text Direction** (English `LTR`, Arabic/Darija/Hebrew `RTL`, or bilingual)
   5. **Tone of Voice & Optional Visuals** (casual, editorial, bold; optional logo, photo style, or mascot notes)
4. Save their answers into `brand-profile.md` (using `brand-profile.example.md` as the template) and confirm before moving to Step 2.

---

## Step 2 — Draft Slide Copy

Draft concise, mobile-readable slide copy matching `brand-profile.md`:

- **Slide 1 (Hook):** One bold promise, tension, or curiosity gap that stops the scroll. Keep it punchy (under ~12 words for the main headline).
- **Body Slides (Slides 2 to N-1):** **One clear idea per slide.** Use short lines, strong contrast, and scannable structure (numbers, short bullets, or comparisons)—never walls of text.
- **Final Slide (CTA):** A clear, natural takeaway + one specific call to action (save, comment, follow, or link in bio).
- **Source Fidelity:** When repurposing an article, transcript, video, or notes, stay faithful to the original facts, numbers, and claims—do not invent statistics or distort the source.
- **Natural Voice:** Avoid generic AI filler, robotic transitions, or repetitive phrasing. *(See `companion-skills.md` for optional copy-polishing skills.)*

Present the slide-by-slide text to the user and **wait for approval** before generating HTML.

---

## Step 3 — Folder Setup & Optional Assets

Create the standard SlideLab carousel folder structure:

```text
<project>/<carousel-name>/
├── html/       # slide-01.html, slide-02.html, ...
├── assets/     # logos, photos, screenshots, or icons
└── exports/    # auto-created when PNGs are exported
```

- If the slides need custom photos, brand logos, or screenshots, tell the user what to drop into `<project>/<carousel-name>/assets/` (or proceed with clean inline SVG/CSS visuals if none are needed).

---

## Step 4 — Generate Editable HTML/CSS Slides

Write each slide as a standalone `.html` file inside `<project>/<carousel-name>/html/` (`slide-01.html`, `slide-02.html`, ...):

- **Exact Canvas Size:** Set explicit `width` and `height` in CSS on `html, body` and `.slide` matching `brand-profile.md` (e.g., `1080px × 1350px` or `1080px × 1440px`) with `overflow: hidden`. SlideLab auto-detects these dimensions.
- **Clean, Visual-Editor-Friendly DOM:** Keep headlines, subcopy, badges, images, and cards as distinct elements so the user can easily click, drag, resize, or edit them in SlideLab.
- **Portable Relative Asset Paths:** Reference images inside `assets/` using relative paths (e.g., `src="../assets/logo.png"`). Never hardcode absolute local paths (`file:///...`).
- **RTL & Bilingual Support:** For Arabic, Darija, Hebrew, or other RTL languages:
  - Set `<html dir="rtl">` and `direction: rtl;` on the slide.
  - Wrap inline English/LTR terms, numbers, or handles in `<span dir="ltr" style="unicode-bidi: isolate; display: inline-block;">...</span>`.
  - Load clean Google Fonts (e.g., `Cairo` or `Tajawal` for Arabic; `Inter` or `Space Grotesk` for Latin).
- **Safe Margins:** Keep key text inside a comfortable margin (~56–64px left/right, ~90px top/bottom) so nothing gets clipped in social feeds.

---

## Step 5 — Preview-First in SlideLab *(Mandatory Rule)*

**Do NOT batch-export final PNGs before the user previews the slides.**

1. Launch **SlideLab** pointing at the new carousel folder:
   ```bash
   python path/to/slidelab/studio.py --folder <project>/<carousel-name>
   ```
2. Give the user the exact local preview URL (default: `http://127.0.0.1:5050`).
3. **Wait for the user** to visually inspect the slides, make any drag/resize/text tweaks, click **Save HTML**, and confirm they are ready.
4. **Export After Approval:** Once approved, the user can click **Export Slide** / **Export All** inside SlideLab (or ask you to trigger export) to write crisp PNGs into `<project>/<carousel-name>/exports/`.
5. **Preserve Manual Edits:** After the user saves edits in SlideLab, treat the `.html` files on disk as the source of truth—never overwrite them with a generator script unless the user explicitly asks to regenerate from scratch.
