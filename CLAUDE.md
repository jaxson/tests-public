# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Published results of informal tool comparisons, not a test suite. Despite the name
there is no test runner, no code, and nothing to build.

The only entry is
`transcription/2026-03-27-cohere-vs-whisper-steve-jobs.md`, a Cohere versus Whisper
transcription comparison.

## Conventions

One markdown file per test, filed under a folder named for the capability being tested,
named `YYYY-MM-DD-<what-was-compared>.md`. Write up the method and the inputs, not just
the verdict, since the point of publishing is that someone else can repeat it.

Transcription runs use mlx-whisper (`mlx-community/whisper-large-v3-turbo`) as the
local default, with vanilla Whisper as the comparison fallback.
