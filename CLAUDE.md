# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Personal portfolio website for **Gunal Hincal** — AI-focused Business Analyst & Data/AI Specialist. As of this writing the repo contains only source assets (no code yet); the site itself is to be built. When scaffolding, pick the stack and record the decision in the "Stack" section below so later sessions stay consistent.

## Hard requirements (from the project owner)

- **Dark/light mode toggle** — must persist the user's choice (localStorage) and respect `prefers-color-scheme` on first visit.
- **Smooth animations** — scroll-reveal, transitions, and tasteful motion throughout. Honor `prefers-reduced-motion`.
- **Style is the model's call** — no brand colors or layout are mandated. Choose a cohesive design system and apply it consistently.

## Assets

- `assets/gh.JPG` — owner's headshot. The only photo; use for hero/about.
- `assets/Gunal_Hincal_CV.pdf` — **the single source of truth for all written content.** Re-read it (it is the canonical copy) rather than relying on the summary below if there is any doubt. Consider linking it as a downloadable "Download CV" action.

## Content source of truth (summarized from the CV)

Do not invent credentials, employers, dates, or project claims. Everything below comes from the CV; if you need a detail that is not here, read the PDF.

**Identity & contact**
- Gunal Hincal, MSc. — "AI-Focused Business Analyst & Data&AI Specialist | Generative AI | LLM Systems | Strategic Analytics"
- Email hincalgunal@gmail.com · Phone +90 534 378 3847 · WhatsApp +974 70993417
- linkedin.com/in/gunalhincal · github.com/GunalHincal · medium.com/@hincalgunal

**Experience (most recent first)** — Akbank Technology via Etiya (Specialist, Business Analyst – AI & GenAI Products, Dec 2025–Present) · Private AI Instructor (Aug 2025–Present) · Skymod Technology (Enterprise GenAI Solutions Architect, Aug–Dec 2025) · Practicus AI (AI/ML Solutions Architect, Feb 2024–Jan 2025) · Miuul (Teaching Assistant & Bootcamp Mentor, Jan 2023–Nov 2025).

**Selected projects** (some have live links — wire them up as real anchors): Document Intelligence SaaS / GunAI Solutions (document-intelligence-vaqj.onrender.com) · Book-Based RAG Chatbot / Megapik (megapikyenidenchatbot-production.up.railway.app) · Azure OCR API (github.com/GunalHincal/azure-ocr-api) · Speech-to-Text Transcription App · Text-to-Speech Tool · Customer Complaint Automation (Chef Seasons) · Retail Demand Forecasting (Cevher Wheel) · Computer Vision QC Pipeline (Dardanel).

**Skills, education, certifications, languages** — full lists are in the CV (GenAI/LLMs, Python/SQL/FastAPI, ML stack, Power BI, Azure/GCP/Docker, n8n/automation; MSc MIS Sakarya Univ ongoing, BSc Hacettepe; DP-900; TR native / EN professional). Pull exact wording from the PDF when building these sections.

## Conventions

- Bilingual context (TR/EN) matters to the owner's brand; if adding i18n, English is primary.
- Keep contact links functional (`mailto:`, `tel:`, real `https://` hrefs, `target="_blank" rel="noopener"`).
- Treat the CV PDF as authoritative — when content and code disagree, the PDF wins, and flag the discrepancy rather than silently "fixing" the text.

## Stack

**Plain static site — no build step, no dependencies.** Three files at the repo root:

- `index.html` — single-page site. Sections in order: hero, About (`#about`), Key Competencies (`#expertise`), Career Overview timeline (`#experience`), Selected Projects (`#projects`), Technical Skills (`#skills`), Education & Certifications (`#education`), Contact (`#contact`), footer. All copy is CV-sourced.
- `styles.css` — design system via CSS custom properties. Theming is driven by `html[data-theme="dark"|"light"]` tokens; flip the attribute and everything re-themes. Accent gradient = `--accent-1`/`--accent-2`. Reduced-motion handled at the bottom of the file.
- `script.js` — vanilla IIFE: theme toggle (persists to `localStorage`, falls back to `prefers-color-scheme`), mobile nav, scroll-progress bar, IntersectionObserver scroll-reveal (`.reveal` → `.is-visible`), and animated stat counters (`data-count`). An inline bootstrap script in `<head>` sets the theme before first paint to avoid a flash.

**Run / dev:** open `index.html` directly, or serve the folder (`python -m http.server`) and visit it. No lint/test/build tooling.

**Gotchas:**
- `.reveal` elements start at `opacity:0` and are revealed by JS on scroll. A single full-page headless screenshot won't trigger them (no scroll event) and the `min-height:100vh` hero dominates a tall viewport — neither is a real rendering bug.
- Asset filenames are case-sensitive on real hosts: `assets/gh.JPG` (uppercase) and `assets/Gunal_Hincal_CV.pdf`.
