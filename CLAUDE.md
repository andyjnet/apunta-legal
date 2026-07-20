# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

Legal/policy pages for "Apunta", an unofficial study app for the DGMN (Chile) firearms-registration theory exam. It is a content-only repository — there is no application code, build system, linter, or test suite.

- `index.md` — the app's privacy policy, in Spanish, published as a GitHub Pages site (repo: `andyjnet/apunta-legal`).

## Working here

- All content is written in Spanish; keep new or edited text in Spanish.
- When changing the privacy policy, update the "Última actualización" date at the top of `index.md` to the current date.
- Pages are served directly from the `main` branch via GitHub Pages, so pushing to `main` publishes the change.

## Context about the app (for accurate policy edits)

The Apunta app is offline-first: study progress stays on-device, and the only network feature is an optional answer-evaluation call to the Anthropic API using the user's own API key (stored encrypted on-device). The policy text must stay consistent with these facts — don't add claims about data collection, analytics, or servers that the app doesn't have.
