# Boundary — Live Cricket Scores

A responsive cricket match-centre website with:

- Live match list, current innings score, overs, wickets and run rate
- Automatic score refresh every 8 seconds while the page is open
- Ball-by-ball commentary feed with boundary and wicket markers
- Batting and bowling scorecards
- Extras, fall of wickets (when supplied by the provider), toss, venue and fixture details
- Responsive desktop and mobile layouts
- A clearly labelled sample match so the site can be previewed without an API token

## 1. Run the demo locally

Requirements: Node.js 18 or newer. No npm packages are required.

```bash
node server.js
```

Or run `npm start`. Open <http://localhost:3000>. Without a token, the website deliberately shows **DEMO DATA**. These are illustrative sample figures, not a live fixture.

## 2. Connect genuine live scores

The project is wired to the Sportmonks Cricket API. Create an account and obtain a Cricket API token from:

<https://www.sportmonks.com/cricket-api/>

Copy `.env.example` to `.env`, then set:

```env
SPORTMONKS_TOKEN=your_real_token_here
PORT=3000
DEMO_MODE=false
```

Restart the server. The header should change from **DEMO DATA** to **LIVE DATA** when the token is accepted and live fixtures are available on your plan.

**Important:** Keep the token in the server-side `.env` file. Do not paste it into `index.html`, commit `.env` to source control, or share it publicly. The `.env` file is intentionally not included in the ZIP.

Coverage varies by subscription. Confirm that your chosen plan includes the competitions you want to show. If there are no active matches in your plan's coverage, the live list can be empty.

## 3. Deploy

Deploy this Node.js project to a host that supports Node.js. Set `SPORTMONKS_TOKEN` as a server environment variable in the host dashboard. Do not use static-only hosting for this build because the server protects the API token and proxies the provider requests.

## Data provider notes

The backend uses the Sportmonks Cricket API v2.0 livescores endpoint with `runs`, `batting`, `bowling`, `lineup`, `balls`, `venue`, `toss` and `teams` includes. When a match is opened, the website requests that fixture's details. Actual fields returned depend on the provider response, match and subscription. Where a provider does not supply a field, the site shows an unavailable state rather than inventing a value.

## 4. Publish on Render (free starter option)

1. Create a GitHub repository and upload the **contents** of this project folder (not the ZIP file itself).
2. In Render, choose **New → Web Service** and connect that GitHub repository.
3. Set **Language** to `Node`, **Build Command** to `npm install`, and **Start Command** to `npm start`.
4. Choose the **Free** instance for a demo, then deploy.
5. Render will provide a public `onrender.com` URL. Open it on your phone.
6. To use real scores, add `SPORTMONKS_TOKEN` under the service's Environment settings. Never put the token in the website files or a public repository.

Free Render services sleep after 15 minutes without traffic and can take about a minute to wake up. This is suitable for a trial, not guaranteed always-on live-score service.
