# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A front-end login/registration system with two pages:

- **login.html** — Login page with gradient UI, username/password form, "remember me" checkbox, and async fetch to `POST /api/login`
- **register.html** — Registration page with glassmorphism design, animated background particles, password strength indicator, and async fetch to `POST /api/register`

Both pages have inline CSS and vanilla JavaScript (no frameworks, no build step). They operate as static HTML served by a backend that provides the `/api/login` and `/api/register` endpoints.

## Architecture

- No package.json, no bundler, no build tools — files are served as-is
- Both forms call backend API endpoints via `fetch()` with JSON payloads
- The backend is not included in this repository
- register.html links to login.html (`href="login.html"`) as a post-registration redirect target

## Development

This is a static front-end — no build or test commands are available. To preview:

- Open the HTML files directly in a browser (API calls will fail without a backend)
- Or serve them with any static file server, e.g. `npx serve .`

## Useful Commands

| Purpose | Command |
|---|---|
| Serve locally | `npx serve .` |
| Preview login | Open `login.html` in browser |
| Preview register | Open `register.html` in browser |