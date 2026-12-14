# IP-SAKTI Sahayak — Frontend

The web app for **IP-SAKTI Sahayak**, a multilingual assistant for
intellectual-property and regulatory questions about Ayurvedic products across
India (AYUSH), the US (FDA) and China (NMPA).

Backend: [ip-sakti](https://github.com/karthikeya-kompella/ip-sakti)

---

## Features

- **Landing page** with an animated WebGL shader background
- **Sign up / log in** (JWT stored in the browser)
- **Ask** — question in one jurisdiction, answer with citations and a confidence level
- **Compare** — the same question answered for several jurisdictions side by side
- **Jurisdictions** — the regulators the assistant covers
- **Admin panel** — upload regulation PDFs (with upload progress), list and delete documents
- Protected routes for signed-in users and a separate admin-only route

## Tech Stack

| | |
|---|---|
| Framework | React 18 + Vite |
| Routing | React Router (`/` landing, `/app/*` single-page app) |
| Visuals | Custom WebGL fragment shader |
| API | `fetch` + `XMLHttpRequest` (for upload progress) |
| Hosting | Vercel |

## Pages

| Route | Page |
|---|---|
| `/` | Landing |
| `/app/login`, `/app/register` | Authentication |
| `/app/query` | Ask a question in one jurisdiction |
| `/app/compare` | Compare jurisdictions |
| `/app/jurisdictions` | Supported regulators |
| `/app/admin` | Document management (admin only) |

## Getting Started

```bash
git clone https://github.com/karthikeya-kompella/ip-sakti-frontend.git
cd ip-sakti-frontend
npm install
cp .env.example .env      # set VITE_API_URL and VITE_ADMIN_EMAIL
npm run dev
```

- Landing: http://localhost:5173/
- App: http://localhost:5173/app/

| Variable | Purpose |
|---|---|
| `VITE_API_URL` | Backend URL (default `http://127.0.0.1:8000`) |
| `VITE_ADMIN_EMAIL` | Which account sees the admin panel |

The backend must allow CORS from the frontend's origin.

## Notes

- `VITE_ADMIN_EMAIL` only controls what the UI shows; the **backend** enforces
  admin rights on every admin endpoint.
- In production, `/app/*` needs an SPA fallback to `app/index.html`
  (configured in `vercel.json`).

## Author

**Karthikeya Kompella** — [GitHub](https://github.com/karthikeya-kompella) ·
[LinkedIn](https://www.linkedin.com/in/karthikeyakompella/)
