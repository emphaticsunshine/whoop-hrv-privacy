# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This repository hosts a single-page **privacy policy** (`index.html`) for **WHOOP HRV Sync** — a personal-use iOS/macOS application that pulls HRV and recovery metrics from the WHOOP Developer API and writes them to Apple Health (HealthKit). The app is not publicly distributed; it is operated by the developer for personal health tracking.

The `index.html` file is the entire deliverable — it is self-contained with all CSS embedded inline, no build step, no dependencies, and no JavaScript.

## Design System

All styling is defined via CSS custom properties in `:root`:

| Variable | Value | Role |
|---|---|---|
| `--bg` | `#0d0f0e` | Page background |
| `--surface` | `#131715` | Card/contact backgrounds |
| `--border` | `#1e2420` | Borders and dividers |
| `--accent` | `#c8f57a` | Lime-green highlights, links, bullets |
| `--accent-dim` | `#8aab4a` | Section numbers |
| `--text` | `#e8ede9` | Primary text |
| `--text-muted` | `#7a8c7d` | Subdued text |
| `--text-faint` | `#3d4e3f` | Very muted text (footer, separators) |

**Font stack (Google Fonts):**
- `DM Serif Display` — headings (`h1`, `h2`)
- `DM Mono` — metadata, tags, section numbers, contact links, footer
- `DM Sans` — body copy

**Layout:** Max-width `720px`, centered, `80px 32px 120px` padding.

## Page Structure

Sections follow a numbered convention (`00 — Overview`, `01 — Data Collected`, …`07 — Contact`). Each `<section>` uses a `.section-number` div + `h2` + body content. Add new sections by incrementing the number and following the same pattern.

Reusable components in the HTML:
- `.highlight-box` — accent-bordered callout block with `<strong>` for the lead phrase
- `.contact-card` — icon + text card for contact information
- `.tag` — small monospace badge in the header

## Pending Edits

The contact email in section 07 is a placeholder (`your@email.com`) and should be replaced with the developer's actual email address.
