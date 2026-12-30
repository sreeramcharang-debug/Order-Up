# Order Up
A club task manager that runs like a kitchen: tasks are orders, members are chefs.

## Run it
Open `index.html` in a browser. No installs and no backend.

## Features
- To Do, In Progress and Served board (drag on desktop with drop-column highlight, large Back/Next buttons on touch screens with direction arrows that match desktop or stacked mobile layouts)
- Labeled order form with checks for empty fields, past dates and dates more than 2 years away, plus clear error highlighting and focus
- Duplicate order warning: checks unfinished orders (To Do and In Progress) for matching or very similar titles using simple word matching, shows who is already doing it, and lets you choose **Add anyway** or **Cancel** (no browser popup)
- Kitchen summary, case-insensitive per-chef counts and a chef filter
- Overdue highlight and delete
- Saves in localStorage, with safe checks for damaged data and warnings if saving fails

## Problem the API solves
Outdoor work can be ruined by rain. For active outdoor orders, Open-Meteo fetches the 16-day rain forecast for Vellore once and shares it across cards, skipping served and past orders. It includes a loading state, an 8-second timeout and a retry button. The board works without it.

## Screenshots
![Order Up club kitchen board](screenshot.png)
