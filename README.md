# URL shortener

A React form and an Express API for creating short links, redirecting visitors and viewing link statistics. The [in-memory store](backend/models/urlModel.js) resets when the server restarts.

## Run locally

Install Node.js and npm. From the repository root, start the API and the React app in separate terminals.

**Terminal 1 · API on port 5000**

```sh
cd backend
npm ci
node server.js
```

**Terminal 2 · React on port 3000**

```sh
cd frontend
npm ci
npm start
```

Open [the app](http://localhost:3000), shorten a URL and follow the generated link. By default a link expires after 30 minutes.

## API

| Method and path | Purpose |
| --- | --- |
| `POST /shorten` | Submit a URL with optional `shortcode` and `validity` in minutes |
| `GET /:code` | Follow a short link |
| `GET /shorturls/:code` | Inspect statistics for one code |
| `GET /allurls` | List stored links |

[Routes](backend/routes/urlRoutes.js) · [Controller](backend/controllers/urlController.js) · [React form](frontend/src/components/URLForm.jsx)
