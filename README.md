# NBA All-Star Draft Quiz

A timed trivia game that challenges you to name every NBA All-Star from 2016–2026, organized by the team that drafted them.

**[Play it live](https://papaya-manatee-45e6ea.netlify.app/)**

![Landing page](screenshots/nba-allstar-draft-quiz-landing.png)

## How It Works

- A table displays all NBA All-Stars since 2016, grouped by draft team, with player names hidden
- Type player names into the input field — a fuzzy matcher accepts partial names (≥70% of characters)
- Use **Hint** to reveal a random player's All-Star years as a clue
- You have **8 minutes** on the clock
- Filter by draft team or hide already-found players to focus your search
- At the end, see your score, grade, and the full answer key

## Features

- **86 players** across 30+ draft teams, covering 2016–2026 All-Star selections
- **Configurable draft year range** and option to include/exclude undrafted players
- **Responsive design** — table view on desktop, card view on mobile
- **Sortable columns** by player name, draft team, or draft year
- **Share your score** with a formatted text block and progress bar
- Single-file HTML app with no dependencies — just open `index.html`

## Screenshots

| Desktop | Mobile |
|---------|--------|
| ![Desktop quiz view](screenshots/nba-allstar-draft-quiz.png) | ![Mobile quiz view](screenshots/nba-allstar-draft-quiz-mobile.png) |

## Deployment

Static single-file site — deploy anywhere. Currently hosted on [Netlify](https://papaya-manatee-45e6ea.netlify.app/).
