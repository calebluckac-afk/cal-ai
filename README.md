# Cal.AI: single-file edition

- `index.html` is the complete app. CSS, JavaScript, Markdown renderer and the logo are all inside it. No other front-end files.
- `chat.js` is the small backend that talks to Gemini. It is separate because the API key must never be inside an HTML file.
- `netlify.toml` tells Netlify where things are.

## Folder layout (create exactly this in GitHub)
```
netlify.toml
public/index.html
netlify/functions/chat.js
```
(`.env.example` is only for running locally; do not upload a real key.)

## Deploy
1. Put the three files above in a GitHub repo.
2. Netlify: Add new site, Import an existing project, pick the repo (no build command).
3. Site configuration, Environment variables: add `GEMINI_API_KEY` = your key from https://aistudio.google.com/api-keys
   (optional `GEMINI_MODEL`, default `gemini-3.8-flash`).
4. Trigger a new deploy.

Opening `index.html` by itself (double-click) shows the full interface, but replies need the backend, so Cal will show a "server function not found" message until it is deployed.
