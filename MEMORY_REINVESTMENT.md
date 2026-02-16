# Memory Reinvestment (RAG for Journal Generation)

Lightweight layer so future journal generations can use the user's past journals and patterns. No UX changes; personalization improves over time.

## Behavior

- **On save:** Entry text (and optional AI response) is embedded and stored in `memory_entries` (fire-and-forget). No extra latency for the user.
- **On generate:** Before calling the LLM, we retrieve a small set of relevant past snippets + user memory summary (max ~2500 tokens). These are added as hidden "Memory Context" in the prompt. If retrieval fails or times out, we continue without memory (graceful fallback).
- **Summary:** Every N entries or when the summary is older than 7 days, we call the edge function to update `user_memory_summary` (goals, stressors, strategies, tone preferences, ≤1200 chars).

## Security (RLS)

- **memory_entries:** RLS policies allow only `SELECT/INSERT/UPDATE/DELETE` where `user_id = auth.uid()`. The edge function uses the user's JWT, so Supabase enforces that only that user's rows are read or written.
- **user_memory_summary:** Same: only the authenticated user's row is accessible.
- **Retrieval:** The app and edge function never send or accept another user's ID; the JWT is the only source of identity. Vector search is scoped by `user_id` in the RPC `match_memory_entries(match_user_id => user.id)`.

## Fallback

- If the memory edge function is not deployed or returns an error, `retrieveMemoryContext()` returns `{ snippets: [], summary: null }` and generation proceeds without memory.
- If embedding or summary-update fails, we log and continue; we never block saving or generation.

## Running the migration

```bash
npx supabase db push
# or apply supabase/migrations/20260209000000_memory_reinvestment.sql in the SQL Editor
```

Then deploy the memory edge function:

```bash
npx supabase functions deploy memory --no-verify-jwt
```

Ensure `OPENAI_API_KEY` is set in Supabase secrets (same as for openai-proxy).
