# AI use
- Claude (Anthropic) wrote the first version of index.html and README.md.
-  Google Antigravity (using Gemini) tested the app across desktop and mobile, set up Git, and made the six fixes (one commit at a time in plain HTML, CSS and JavaScript), commits, and screenshot:
  1. Highlight drop columns while dragging cards
  2. Merge chef names regardless of capitalization
  3. Add visible form labels, field highlighting, focus, a 2-year max date, and readable error colors
  4. Make mobile move buttons at least 44px tall with Back/Next labels and layout-matching arrows
  5. Fetch the Open-Meteo forecast once with an 8-second timeout and skip served/past orders
  6. Guard localStorage loading against damaged data and warn if saving fails
- What I did myself: ran the prompts in Antigravity (the prompts were suggested by Claude) and reviewed the fixes.
- What I tested and checked myself: the fixes, in my own browser.
