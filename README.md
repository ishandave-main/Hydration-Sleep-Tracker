# MyFitPal – Hydration & Sleep Tracker

## Overview
A lightweight, no-backend module for logging daily water intake and
sleep hours — pure client-side, deployable instantly on GitHub Pages.

## Problem it Solves
Hydration and sleep are the two most-neglected fitness metrics because
most trackers make logging them too heavy. This is a one-tap experience.

## Features
- Tap-to-fill glass UI for water intake (goal: 8 glasses / 2L)
- Daily sleep hours logging
- 7-day rolling sleep average
- Zero backend — uses browser localStorage

## Tech Stack
- HTML, CSS, Vanilla JavaScript

## How to Run
Just open `index.html` in a browser, or deploy free via GitHub Pages:
Settings → Pages → deploy from `main` branch.

## Status
✅ MVP Complete

## Roadmap
- [ ] Move storage from localStorage to a backend so data syncs across devices
- [ ] Add hydration/sleep reminders (link to MyFitPal-RemindersEngine)
- [ ] Feed data into MyFitPal-ProgressDashboard
