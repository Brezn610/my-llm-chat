# AGENTS.md

## Cursor Cloud specific instructions

This is a **Next.js 16** single-app project (森林奇谈机器人 — Forest Tales Chatbot). Not a monorepo.

### Quick reference

| Action | Command |
|--------|---------|
| Install deps | `npm install` |
| Lint | `npm run lint` (ESLint 9) |
| Build | `npm run build` |
| Dev server | `npm run dev` (port 3000) |

### Required environment variables

The app needs three secrets configured in `.env.local` to fully function:

- `AI_GATEWAY_API_KEY` — DeepSeek / AI Gateway API key
- `NEXT_PUBLIC_SUPABASE_URL` — Supabase project URL
- `SUPABASE_SERVICE_ROLE_KEY` — Supabase service-role key (server-side DB writes)

Without these, the dev server still starts and the UI renders, but chat API calls return a 503 "未配置数据库" error. The Supabase schema must be initialized via the SQL in `supabase-schema.sql`.

### Gotchas

- There is no `.env.example` file committed; create `.env.local` manually with the variables above.
- No automated tests exist in the repo; validation is lint + build + manual testing.
- Rate limiting is in-memory (no Redis needed for single-instance dev).
- The weather tool falls back to the free Open-Meteo API if `QWEATHER_API_KEY` is not set.
