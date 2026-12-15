# Lumen

A small AI search engine. Ask a question and get matching sources from Wikipedia and Hacker News, with a cited AI answer.

**Live site:** https://lumen-search-delta.vercel.app

> The AI answer is currently unavailable on the live site. Search results work.

## How it works

- `public/index.html`: the search page
- `api/search.js`: a Vercel function that searches both sources and asks Vercel AI Gateway (`google/gemini-2.5-flash-lite`) for an answer

No dependencies and no build step. Pushes to `main` deploy to Vercel automatically.

## Deploy

Import the repository into Vercel with the framework preset set to "Other". Inside Vercel the function authenticates to AI Gateway with the project's OIDC token. Elsewhere, set `AI_GATEWAY_API_KEY`.
