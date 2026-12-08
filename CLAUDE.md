# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Landing page for **cofounder.run** — the AI-native operating system for building and running a company. The public headline is “Build your AI-native company.” AI-native describes the company itself: people and AI work together from day one. Company scope includes research, product, growth, customers, and daily operations; software development is one workflow. Static site hosted on GitHub Pages with custom domain (`CNAME` → `cofounder.run`).

## Architecture

The homepage, Workspace, and Manifest are static HTML pages that share `site.css`. The homepage has a small inline script for the waitlist. GitHub Pages publishes the site on push to `main`.

The waitlist form in `index.html` posts to a Google Apps Script web app endpoint. The backend code lives in `apps-script/Code.gs` (deployed separately via Google Apps Script, not via GitHub Pages). It saves emails to a Google Sheet and sends Telegram notifications.

## Development

Run `python3 -m http.server 8000` from the landing repository to preview the pages and their root-relative links and styles.

## Design Conventions

Follow the [landing style and voice in AGENTS.md](AGENTS.md#landing-style-and-voice).
