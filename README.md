# SlideLab Carousel Skill

A lightweight, reusable AI agent skill that turns any idea, article, or notes into clean, on-brand HTML/CSS social media carousels—designed to pair directly with **[SlideLab](https://github.com/brhm-labs/slidelab)**.

Instead of exporting blind, your AI agent writes editable `.html` slides tailored to your brand, opens them in **SlideLab** so you can visually drag, resize, and fine-tune every element like Canva, and exports crisp PNGs only after you approve.

---

## Install with Your AI Agent

Using **Antigravity, Cursor, Claude Code, OpenCode, or Cline**? Paste this prompt into your agent:

```text
Clone https://github.com/brhm-labs/slidelab-carousel-skill into my agent skills folder (or workspace skills directory), read SKILL.md, and confirm you are ready to run the 5-question brand-profile.md onboarding whenever I ask to create a carousel. Also make sure SlideLab (https://github.com/brhm-labs/slidelab) is installed or ready to launch for previewing slides.
```

---

## How the One-Time Onboarding Works

You don't need to edit config files by hand:

1. The first time you ask your agent to make a carousel, it checks for `brand-profile.md`.
2. If none exists, it asks **5 quick questions** (brand/handle, niche & audience, colors & fonts, language & RTL/LTR direction, and tone/visual notes).
3. It saves your answers to `brand-profile.md` (based on [brand-profile.example.md](./brand-profile.example.md)) and reuses that profile automatically for every future carousel.

---

## Workflow at a Glance

1. **Brand Profile** → Reads `brand-profile.md` (or creates it once).
2. **Slide Copy** → Drafts a scroll-stopping hook, one-idea-per-slide body, and clear CTA, then waits for your approval.
3. **Clean HTML Slides** → Generates standalone `.html` slides in `<project>/<carousel-name>/html/` with relative `../assets/` paths and full `LTR`/`RTL` support.
4. **Preview-First in SlideLab** → Launches **SlideLab** (`http://127.0.0.1:5050`) so you can visually tweak layout/text before exporting PNGs to `exports/`.

---

## Files Included

- [`SKILL.md`](./SKILL.md) — Core carousel production instructions for AI agents.
- [`brand-profile.example.md`](./brand-profile.example.md) — Clean starter template for your brand identity.
- [`companion-skills.md`](./companion-skills.md) — Optional copywriting and humanizer companion skills.
- [`LICENSE`](./LICENSE) — MIT License (`2027 brhm-labs`).
