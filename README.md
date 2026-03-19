# PhysicsGraph Live Dashboard

A real-time dashboard for monitoring PhysicsGraph student progress at Alpha High School.

![Dashboard Preview](preview.png)

## Features

- **Live data** from TimeBack API with auto-refresh every 5 minutes
- **Student progress tracking** with XP, completion %, and projected completion dates
- **Activity trends** showing daily XP earned across all students
- **Accuracy metrics** per student
- **Course comparison** across all physics courses (PhysicsGraph, Crush AP, Edmentum, Nice Academy)
- **Dark mode support** - automatically matches your system preference
- **Secure** - API token stored locally in browser, never transmitted except to TimeBack

## Quick Start

### Option 1: GitHub Pages (Recommended)

1. Fork this repository
2. Go to Settings → Pages
3. Set Source to "Deploy from a branch" and select `main` / `root`
4. Your dashboard will be live at `https://YOUR-USERNAME.github.io/physicsgraph-dashboard`

### Option 2: Local

1. Clone this repo
2. Open `index.html` in any browser
3. Enter your TimeBack API token

## Getting Your API Token

1. Log into [TimeBack](https://api.alpha-1edtech.ai)
2. Go to Settings → API Access
3. Generate or copy your personal access token
4. Paste it into the dashboard when prompted

Your token is stored in your browser's localStorage and is only sent to the TimeBack API.

## API Endpoints Used

This dashboard uses the following saved queries in TimeBack:

| Endpoint | Description |
|----------|-------------|
| `ef24dc61-74d2-409e-9c4a-eb4603e35aee` | PhysicsGraph student enrollments |
| `7bc7d4c4-0eb6-4c75-a21e-5ccf09910905` | Daily activity data |
| `f0189fb3-5d32-4ac1-9143-91cd27267dce` | Physics course comparison |
| `e7056fd0-55d9-4744-9e12-271de40a9697` | Student accuracy stats |

## Data Refresh

- Manual refresh: Click the ↻ Refresh button
- Auto-refresh: Every 5 minutes while the page is open

## Customization

To track a different course, you'll need to create new saved queries in TimeBack and update the `ENDPOINTS` object in `index.html`.

## Tech Stack

- Vanilla HTML/CSS/JavaScript (no build step required)
- [Chart.js](https://www.chartjs.org/) for visualizations
- TimeBack Reporting API

## License

Internal use only - Alpha Schools

---

Built for Alpha Schools by the Academics team.
