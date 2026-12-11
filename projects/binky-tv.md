# Binky TV

Status: personal project, unpublished (updated 2026-12-10). Runs on personal hardware. The repository and app are not public; the write-up is on the public blog.
Owner: Arvind Rao, https://arvindrao.github.io/
Blog post: https://tchnq.wordpress.com/2026/12/09/binky-tv-no-choice-tv/ (technology blog, published 2026-12-09)

## Summary

A TV that doesn't let you choose. Binky TV is an Android TV app that plays today's lineup and nothing else: four or five full episodes, alternating cartoon and educational, then "All done for today!" There are no thumbnails, no search and no recommendations.

## Between episodes

- After each episode, a question prompts a short reflection, then a one-line lesson.
- An eye-break screen counts to 20 in a different language each time.

## How it works

1. A Python job on a home PC runs each morning. It picks from a short list of approved shows, keeps episodes of the right length, skips recent plays, and balances picks across shows and content types.
2. An AI agent writes the lesson for each episode.
3. The job posts the lineup for approval. The owner approves it, or swaps, skips or bans an entry.
4. The approved lineup is written to a small JSON file, which the TV app reads.

## Safeguards

- No show appears twice in one day, including after swaps.
- Fallback rules keep a day's lineup from ever being empty.

## Stack

- Lineup job: Python.
- TV app: Kotlin. A full-screen web view around the platform's embedded player, plus the app's own screens.
- Voices: fixed phrases and numbers are pre-recorded and bundled into the app.

## Repository

Not public yet.

## Related

- Owner's index: https://arvindrao.github.io/index.md
- Blog (technology): https://tchnq.wordpress.com/
