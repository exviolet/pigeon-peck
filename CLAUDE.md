# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project state

This is a spec-only project: the game described in `pigeon.md` ("Pigeon Peck") has not been implemented yet. There is no build system, no tests, and no git repository.

## The deliverable

A single self-contained HTML file (HTML + CSS + JavaScript in one file) implementing an HTML5 Canvas game. Full requirements are in `pigeon.md`. Hard constraints from the spec:

- **One file, no external libraries.** Do not split into separate JS/CSS files or add dependencies.
- All graphics are drawn directly on Canvas in a simple flat vector style — no image assets.
- Must work on both desktop (Space/click) and mobile (tap), and be responsive.
- Best score persists via `localStorage`.

## Running

Open the HTML file in a browser — no build step. To serve for mobile testing: `python -m http.server`.
