# AI Updates — Interactive Presentation

A single-page, slide-by-slide version of the ClockworX AI Updates presentation (14 slides). One slide fills the screen at a time, no scrolling required. Built as one static HTML file, no build step required.

## Navigating

- **Arrow keys** — → / ↓ / Space for next, ← / ↑ for previous
- **Home / End** — jump to the first or last slide
- **On-screen arrows** — bottom right of the screen
- **Dots** — down the right edge, click any dot to jump to that slide
- **Swipe** — left / right on touch devices

## What's interactive

- **Agenda (slide 2)** — click any row to jump straight to that section
- **Why this matters (slide 3)** — click a step card to reveal extra detail
- **What's on the go (slide 4)** — filter the full project list by Completed / In Progress / Not Started
- **Inbox monitoring (slide 5)** — click "Why it matters +" to expand
- **Balance Sheet Tracker (slide 6)** — step through the refresh process, or hit auto-play
- **Trello board (slide 7)** — drag cards between Pending, In Progress, Ready for QA, Documentation and Implementation
- **Bank & Credit Card Reconciliation (slide 8)** — goal, build steps, and the planned Cowork automation for unmatched items
- **XBert Dashboard (slide 9)** — click a card to flip it and see why that view matters
- **What's next (slide 10)** — build-progress bars animate in when the slide opens
- **On the radar (slide 11)** — the four not-yet-started projects: Email management, Month-end report, Onboarding, Payroll
- **Impact so far (slide 12)** — stats count up when the slide opens
- **Roadmap (slide 13)** — click a milestone on the timeline for detail
- **Closing (slide 14)** — one-click email to brightideas@clockworx.nz

## Publishing to GitHub Pages

1. Create a new repository on GitHub (or use an existing one).
2. Upload `index.html` to the repository.
3. In the repository, go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Choose the branch (usually `main`) and the `/ (root)` folder, then click **Save**.
6. GitHub will publish the site at `https://<your-username>.github.io/<repository-name>/` within a minute or two.

No server, build tools, or other files are needed, it's a single static page. The favicon is embedded directly in the file, so no extra image upload is required. An internet connection is required when viewing, since it loads the Open Sans font and the Lucide icon set from external sources.

## Editing content

All slide content lives directly in `index.html`:

- Static text sits in the HTML for each `<section class="slide" ...>` block.
- Repeating content (agenda items, project list, roadmap steps, dashboard cards, Trello lanes, radar projects) is generated from small JavaScript arrays near the bottom of the file (`agendaData`, `projData`, `stepData`, `flipData`, `roadmapData`, `kanbanData`, `radarData`) — edit those arrays rather than the markup.
- Colours and fonts are set as CSS variables at the top of the `<style>` block (`--navy`, `--teal`, etc.), matching the ClockworX brand palette.
