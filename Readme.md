# Competitive Programming Stats API

A lightweight Node.js and Express service that retrieves and normalizes competitive-programming profile statistics from LeetCode and CodeChef. It is designed to power coding dashboards and portfolio widgets without requiring each frontend to implement platform-specific scraping or response parsing.

**Live API:** https://cp-stats-api.onrender.com/  
**Health check:** https://cp-stats-api.onrender.com/health  
**Repository:** https://github.com/no-usefun/Coding-Platform-Api

## Features

- LeetCode profile statistics: total solved, difficulty breakdown, submissions, acceptance rate, and ranking.
- Optional LeetCode submission calendar data.
- CodeChef profile statistics: rating, star level, problems solved, and contest count.
- In-memory TTL caching to reduce repeated upstream requests.
- Concurrent-request deduplication for the same cache key.
- API rate limiting: up to 100 requests per minute per client on `/api`.
- JSON responses with a consistent platform / username / data structure.

## Technology stack

Node.js (ES modules), Express 5, Axios, Cheerio, express-rate-limit, Morgan, and Nodemon for development.

## API reference

Base URL: `https://cp-stats-api.onrender.com`

### LeetCode

```http
GET /api/leetcode/:username
```

Optional query parameter: `calendar=true` includes recent submission-calendar entries.

```bash
curl "https://cp-stats-api.onrender.com/api/leetcode/Harsh636_"
curl "https://cp-stats-api.onrender.com/api/leetcode/Harsh636_?calendar=true"
```

Example response shape (values are illustrative):

```json
{
  "platform": "leetcode",
  "username": "sample-user",
  "data": {
    "total": { "solved": 85, "total": 3907 },
    "difficulty": {
      "easy": { "solved": 23, "total": 938 },
      "medium": { "solved": 54, "total": 2045 },
      "hard": { "solved": 8, "total": 924 }
    },
    "stats": {
      "totalSubmissions": 247,
      "acceptedSubmissions": 176,
      "acceptanceRate": "71.26",
      "ranking": 123456
    }
  }
}
```

When `calendar=true`, the response also includes `data.calendar.raw` and `data.calendar.parsed`. Parsed entries contain a date and submission count.

### CodeChef

```http
GET /api/codechef/:username
```

```bash
curl "https://cp-stats-api.onrender.com/api/codechef/sample-user"
```

Example response shape (values are illustrative):

```json
{
  "platform": "codechef",
  "username": "sample-user",
  "data": {
    "rating": 1345,
    "stars": "1★",
    "totalSolved": 152,
    "totalContest": 6
  }
}
```

### Health check

`GET /health` returns `{ "status": "ok" }`.

## Caching and request limits

| Data source | Cache TTL |
| --- | ---: |
| LeetCode | 30 minutes |
| CodeChef | 60 minutes |

Concurrent requests for the same uncached key share one in-flight upstream request. Routes under `/api` are limited to 100 requests per minute per client. The health endpoint is outside this limiter.

## Error behavior

A missing username returns HTTP 400. An upstream fetch failure returns HTTP 500 with a JSON error and the requested username. The rate limiter may return HTTP 429 when the configured limit is exceeded.

## Run locally

Prerequisites: Node.js and npm.

```bash
git clone https://github.com/no-usefun/Coding-Platform-Api.git
cd Coding-Platform-Api
npm install
npm run dev
```

The server listens on port `5000` by default. Set `PORT` to override it. Use `npm start` to run the production entry point.

### Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `PORT` | `5000` | HTTP server port |
| `LEETCODE_API` | `https://alfa-leetcode-api.onrender.com` | Upstream LeetCode profile API |

## Project structure

```text
src/
├── routes/
│   └── stats.js       # LeetCode and CodeChef routes
├── scrapers/
│   ├── leetcode.js    # LeetCode profile and calendar normalization
│   └── codechef.js    # CodeChef profile parsing
├── utils/
│   └── cache.js       # TTL cache and request deduplication
└── server.js          # Express app, middleware and health endpoint
```

## Limitations

- LeetCode data is retrieved through an unofficial upstream API.
- CodeChef profile data is extracted from its public profile page.
- These integrations are not official platform APIs and may break if upstream services change.
- Cached values can be older than the live profile until their TTL expires.
- This service is intended for personal dashboards and portfolio projects, not as a high-availability production data provider.

## Author

**Harsh Agarwal** · [GitHub](https://github.com/no-usefun) · [LinkedIn](https://www.linkedin.com/in/no-usefun/)
