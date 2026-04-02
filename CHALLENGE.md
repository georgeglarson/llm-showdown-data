# The Challenge: Build a Link Shortener

A non-trivial but completable full-stack app. Clear success criteria.
Good fit for agentic coding — requires multiple files, a database,
routing, validation, tests, and a frontend.

## Spec

Build a URL shortener service with:

### Backend (Node.js + Express or Hono)
- POST /api/shorten — accepts { url }, returns { short_code, short_url }
- GET /:code — redirects to original URL (301)
- GET /api/stats/:code — returns { url, short_code, created_at, clicks }
- SQLite via better-sqlite3 for storage
- Input validation (reject malformed URLs)
- Rate limiting (simple in-memory, 10 req/min per IP)

### Frontend (single HTML page, no framework)
- Form to paste a URL and get a short link back
- Copy-to-clipboard button on the result
- Minimal, clean CSS (dark theme)
- Shows recent shortened links from localStorage

### Tests
- At least 5 integration tests covering:
  - Shorten a valid URL
  - Reject an invalid URL
  - Redirect works
  - Stats endpoint returns correct click count
  - Rate limiting kicks in

### Completion criteria
The agent signals DONE when:
1. `npm test` passes all tests
2. `npm start` serves the app on port 3000
3. All endpoints work as specified

## Why this challenge
- Multiple files, multiple concerns
- Requires correct wiring between frontend/backend/database
- Tests provide an objective pass/fail signal for the loop
- Small enough to finish in one session
- Big enough to expose real differences between models
