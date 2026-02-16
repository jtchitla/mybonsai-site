# AI + Journal Memory System — Current State & Proposed Design

**Document purpose:** End-to-end explanation of how journaling + AI works today, and a clear plan for adding "conversation + journal memory" safely. **No code changes or refactors** — documentation and mapping only.

---

## 1) Plain-English Overview (for a non-technical founder)

### What happens when a user writes a journal entry

1. The user types (and optionally attaches photos) on the **New Entry** or **Entry Detail** screen.
2. On **Send**, the entry is saved **locally** (device storage) and **to the cloud** (Supabase table `journal_entries`) so it syncs across devices.
3. If the user taps **"Water this thought"** (or sends a first message), the app asks the **AI** for a reflection. The app builds a long text "prompt" that includes:
   - How we should talk to this person (calibration),
   - What we "know" about them (user model, memories, recent entries — see below),
   - **Optional:** a "Memory Context" block (past journal snippets + a short summary from a separate memory system, if deployed and working),
   - The current entry (title + text, and images if any).
4. That prompt is sent to our **Supabase Edge Function** (`openai-proxy`), which forwards it to **OpenAI** (e.g. GPT-4o-mini). The API returns a reflection (and follow-up questions), which we store **inside the same journal entry** (reflection + later conversation thread) and save again to local + cloud.

### What is sent to the LLM API

- **System message:** Short instructions (e.g. "adapt to what THEY need", "return only valid JSON").
- **User message (single):** One large block of text that includes:
  - Calibration (tone, directness, structure, faith),
  - "Everything you know about them": personalization, user summary, values, tensions, commitments, themes, **memories** (extracted facts/patterns), **recent entries** (up to 7, title + first 200 chars each), relationship depth,
  - **Optional:** "Memory Context" (summary + up to 5 relevant past snippets, if memory system is used),
  - The current entry (title + full text),
  - Crisis guidance if we detect risk language,
  - Media guidance if photos/videos are attached.
- For **continue conversation:** same shape, plus "Original entry" and "Conversation so far" (reflection + thread messages).
- **No separate "developer" message** in the array; instructions are folded into system + user content.

### What is NOT sent

- Raw journal content of **other users** (we only send data for the current user; Supabase RLS and JWT scope by user).
- Stored conversation strings are only for **this entry’s** thread; we send that entry’s thread, not other entries’ threads, in the prompt.

### Whether any conversation strings are stored, where, and for how long

- **Yes.** For each entry, we store:
  - **Reflection:** AI’s first response (whatYoureReallySaying, questions, etc.).
  - **Thread:** Each follow-up user message and AI reply (role + content + createdAt).
- **Where:** Inside the **journal entry** object as `entry.reflection` and `entry.thread`. That full entry (including reflection + thread) is stored in:
  - **Local:** AsyncStorage key `living_journal_entries` (array of entries).
  - **Remote:** Supabase table `journal_entries`, column `data` (JSONB holding the full entry).
- **How long:** Indefinitely, until the user deletes the entry or the account. There is no automatic expiry for conversation history.

### Whether we summarize anything today

- **Client-side (in-app):**
  - **User model** (summary, values, tensions, commitments, drivers): Stored in AsyncStorage (`living_journal_user_model`). Built by `updateUserModelFromMemories()` from **memories** (extracted facts). After each successful reflection save, `afterReflectionSaved(entry)` is called fire-and-forget; it runs `updateMemoriesFromEntry` (extract memories from the entry → add to AsyncStorage → refresh user model), so the in-app summary and memories are updated as users journal. **Memory extraction is a second background LLM call** (`extractMemoriesFromEntry` calls the LLM); it is throttled to at most once per 12 hours.
- **Server-side (memory reinvestment):**
  - If the **memory** edge function and migrations are deployed: we optionally store **embeddings** and a **user_memory_summary** (≤1200 chars). Summary is updated every N entries or when older than 7 days. That summary **is** sent into the prompt as part of "Memory Context" when calling the LLM (see `lib/memory/retrieval.ts` + `promptBuilder.ts`).

---

## 2) Current Data Flow (exactly as implemented)

### Client screens / components involved

| Screen/Component | Role |
|------------------|------|
| `app/journal/new.tsx` | New entry: save via `addEntry()`; first reflection via `generateReflection()`; follow-ups via `continueConversation()`; save reflection/thread via `updateEntry()`. |
| `app/journal/[id].tsx` | Existing entry: load via `getEntryById()`; reflection/thread via `generateReflection()` / `continueConversation()`; save via `updateEntry()`. |
| `services/bonsaiStorage.ts` | All journal CRUD: `getEntries()`, `addEntry()`, `updateEntry()`, `getEntryById()`, `upsertRemoteEntry()`, `deleteRemoteEntry()`, sync. Also AsyncStorage for memories, user model, calibration, personalization. |
| `services/bonsaiAI.ts` | Builds context (`buildUserContext()`), builds prompts, calls `callLLM()` / `callLLMWithVision()` for: `generateReflection()`, `continueConversation()`, `extractMemoriesFromEntry()`, `updateUserModelFromMemories()`, `generateInsightsOverview()`, title generation (via llmClient). Optionally injects Memory Context (dynamic import of `lib/memory/retrieval` + `promptBuilder`). |
| `services/llmClient.ts` | Single point for LLM: `callLLM()`, `callLLMWithVision()`, `generateTitle()`. Calls Supabase Edge Function `openai-proxy` with auth (session JWT or anon key). |
| `lib/memory/retrieval.ts` | Optional: `retrieveMemoryContext(query)` → POST to `memory` edge function, returns `{ snippets, summary }`. |
| `lib/memory/promptBuilder.ts` | Optional: `buildMemoryContextSection(memory)` → formatted "Memory Context" block (capped ~2500 chars). |
| `lib/memory/embed.ts` | Optional: fire-and-forget POST to `memory` with `action: 'embed'` after save (dynamic import from bonsaiStorage). |
| `lib/memory/summary.ts` | Optional: `maybeUpdateMemorySummary(entryCount)` (dynamic import from bonsaiStorage) for periodic summary refresh. |

### APIs / edge functions involved

| API / Function | Role |
|----------------|------|
| **Supabase `openai-proxy`** | Receives `mode`, `messages`, `model`, `temperature`, `max_tokens`. Verifies JWT (optional). Forwards to OpenAI Chat Completions (or Vision). Returns `{ text }` or error. **Does not log message content**; logs requestId, pathname, project, key fingerprint, user tag (first 8 chars of user id or "anon"), model, message count, duration, response char length. |
| **Supabase `memory`** (optional) | Actions: `embed` (store entry text + optional AI response, generate embedding, upsert `memory_entries`), `retrieve` (embed query, similarity search, return snippets + `user_memory_summary`), `summary-update` (read last 5 from `journal_entries`, call LLM, upsert `user_memory_summary`). All scoped by JWT `user_id`. |

### Database tables / collections involved

| Table / Store | Where | Purpose |
|---------------|-------|---------|
| **journal_entries** (Supabase) | Remote DB | One row per entry: `id`, `user_id`, `created_at`, `updated_at`, `data` (full JournalEntry JSON: title, text, media, reflection, thread, etc.). **Schema/RLS:** Defined in migration `20260210000000_journal_entries_rls.sql` (RLS enabled, policies for SELECT/INSERT/UPDATE/DELETE where `user_id = auth.uid()`, index on `(user_id, updated_at desc)`). |
| **memory_entries** (Supabase) | Remote DB | Optional. Columns: `id`, `user_id`, `journal_entry_id`, `created_at`, `entry_text`, `ai_response_text`, `embedding` (vector 1536), `tags`. RLS: user can only access own rows. Migration: `supabase/migrations/20260209000000_memory_reinvestment.sql`. |
| **user_memory_summary** (Supabase) | Remote DB | Optional. Columns: `user_id`, `updated_at`, `summary_text` (≤1200 chars). RLS: user can only access own row. Same migration. |
| **AsyncStorage** (client) | Device | Keys: `living_journal_entries`, `living_journal_user_model`, `living_journal_memories`, `living_journal_calibration`, `living_journal_personalization`, titles, deleted entries, etc. Entries are source of truth locally; sync to/from `journal_entries`. |

### Step-by-step (main flow)

| Step | Input | Output | Stored / cached | Logs |
|------|--------|--------|------------------|------|
| 1. User sends first message (new entry) | Title, text, media, date | — | Local: `living_journal_entries` updated. Remote: `journal_entries` upserted (`id`, `user_id`, `created_at`, `updated_at`, `data`). | __DEV__: `[save] upsert → ... \| user=... \| entry=...` |
| 2. Optional: memory embed | After save: entry id, text, optional reflection text | — | Fire-and-forget POST to `memory` (embed). If success: `memory_entries` row. | Edge: `[memory] embed error` on failure. |
| 3. Optional: memory summary trigger | Entry count | — | `maybeUpdateMemorySummary(entryCount)` may POST `memory` (summary-update). `user_memory_summary` updated. AsyncStorage `memory_summary_last_updated`. | — |
| 4. Build context for reflection | — | `userContext` string | Not stored; built from AsyncStorage (user model, memories, entries, calibration, personalization) in `buildUserContext()`. | On error: `buildUserContext: getUserModel failed` etc. |
| 5. Optional: memory retrieve | Query = title + text (slice 2000) | `{ snippets, summary }` | Not stored; used only in prompt. | `[memory] retrieve non-OK` or `retrieve failed` on failure. |
| 6. Build prompt | userContext, memoryContext, calibration, entry, crisis/media guidance | Single user message string | Not stored. | — |
| 7. Call LLM | messages (system + user), config | `{ content, success, ... }` | Response parsed and stored in entry as `reflection`; entry saved again (local + remote). | Client: `[AI] Calling Edge Function...`, `[AI] Success, content length: X`. Edge: requestId, user tag, model, msgs count, duration, chars (no body). |
| 8. Follow-up message | Entry + new user message | AI reply string | Thread updated in entry; `updateEntry()` → local + remote. | Same as above. |

### Mermaid — current flow (simplified)

```mermaid
flowchart TB
  subgraph Client
    A[User writes entry / message]
    B[addEntry / updateEntry]
    C[bonsaiStorage: local + upsertRemoteEntry]
    D[Optional: embedEntryAfterSave]
    E[Optional: maybeUpdateMemorySummary]
    F[generateReflection / continueConversation]
    G[buildUserContext]
    H[Optional: retrieveMemoryContext + buildMemoryContextSection]
    I[Build prompt: calibration + userContext + memoryContext + entry + thread]
    J[callLLM → openai-proxy]
    K[Parse response → reflection / thread]
    L[updateEntry → local + remote]
  end

  subgraph Supabase
    M[(journal_entries)]
    N[memory edge: embed / retrieve / summary-update]
    O[(memory_entries)]
    P[(user_memory_summary)]
    Q[openai-proxy]
    R[OpenAI API]
  end

  A --> B
  B --> C
  C --> M
  C --> D
  D --> N
  N --> O
  B --> E
  E --> N
  N --> P
  A --> F
  F --> G
  G --> H
  H --> N
  G --> I
  H --> I
  I --> J
  J --> Q
  Q --> R
  R --> Q
  Q --> J
  J --> K
  K --> L
  L --> C
```

---

## 3) Prompt Construction (current)

### Exact shape of the messages array sent to the LLM

- **Array length:** 2 (system, user) for reflection and for continue-conversation. No prior multi-turn history is sent; the "conversation so far" is in the **content** of the single user message.
- **System message:** Single string, e.g.  
  `"You deeply understand people and adapt to what THEY need. Some want analytical depth, others want creative inspiration, others want practical advice. Read their preferences and BE what they need. Return only valid JSON."`  
  (or with vision: "Analyze images closely... Return only valid JSON.")
- **User message:** Single string (or, for vision, one text part plus image parts). Content is the concatenation of:
  - Calibration instructions (tone, directness, structure, faith),
  - CREATIVE_INSTRUCTIONS (static block),
  - "EVERYTHING YOU KNOW ABOUT THEM:" + userContext + optional memoryContext,
  - "THEIR ENTRY TODAY:" (or "ORIGINAL ENTRY" + "CONVERSATION SO FAR" + "THEY JUST SAID" for continue),
  - Crisis/media guidance if applicable,
  - Task and JSON format.

### What we currently include

| Item | Included? | Where it comes from |
|------|-----------|----------------------|
| Past journals (raw) | Yes, but only as **recent entries** | `buildUserContext()`: last 7 entries from `getEntries()`, each truncated to 200 chars (title + snippet). From AsyncStorage + sync from `journal_entries`. |
| Conversation history | Yes | For continue-conversation: reflection + full thread for **that entry** are embedded in the user message as "CONVERSATION SO FAR" and "THEY JUST SAID". Stored in `entry.reflection` and `entry.thread` (local + `journal_entries.data`). |
| Summaries | Partially | **User model summary** (AsyncStorage): included in userContext if present; updated when `afterReflectionSaved(entry)` runs (see below). **user_memory_summary** (Supabase): included in Memory Context when memory system is used and retrieval returns it. |
| User profile | Yes | Personalization (customInstructions, aboutYou), calibration (responseMode, directness, depth, faith), user model (summaryText, values, frictions, commitments, drivers), memories (type + text, up to 25). All from AsyncStorage. |

**processEntry memory path:** After each successful reflection save, `afterReflectionSaved(entry)` is called fire-and-forget from the journal flow (`app/journal/new.tsx` and `app/journal/[id].tsx`). It runs `updateMemoriesFromEntry(entry.text, entry.title, entry.id)` — i.e. `extractMemoriesFromEntry` (a **second background LLM call**) → redact PII → `addMemories` → `updateUserModelFromMemories` — so in-app memories and user model stay updated. Extraction is throttled to at most once per 12 hours. Failures do not affect journaling.

---

## 4) Logging + Privacy Today

### Where LLM requests/responses are logged

- **Edge (openai-proxy):** Logs to Supabase Edge runtime (e.g. dashboard Logs): requestId, pathname, project, key fingerprint, user tag (first 8 chars of user id or "anon"), model, message count, duration, response character length. **Message content (journal text, prompts, responses) is NOT logged** in the edge function.
- **Client (llmClient):** In __DEV__, `logger.log` prints redacted URL, "Calling Edge Function...", "Success, content length: X". On error, logs status, error message, error code. **Full prompts and responses are not logged** to a remote service; they exist only in memory and in the stored entry.

### Whether journal content is stored in logs

- **No.** The edge function does not log request body or response body. Client does not send logs containing journal text to a server (logger is console in dev, analytics error category in prod; see `utils/logger.ts`).

### Redaction

- **Client:** Production errors go through `productionError()` which sends only a short category (e.g. first 100 chars of first arg) and optional code to analytics; no PII or journal content.  
- **Edge:** No redaction layer; we avoid logging sensitive content by not logging message bodies.

### RLS and cross-user risk

- **journal_entries:** RLS is defined in migration `20260210000000_journal_entries_rls.sql` (policies for SELECT/INSERT/UPDATE/DELETE where `user_id = auth.uid()`). Run `scripts/verify-rls.ts` with two user JWTs to verify cross-user isolation.
- **memory_entries / user_memory_summary:** RLS is defined in `20260209000000_memory_reinvestment.sql`: policies restrict SELECT/INSERT/UPDATE/DELETE to `auth.uid() = user_id`. Memory edge function uses the user’s JWT, so Supabase enforces isolation.
- **openai-proxy:** Does not read or write DB; it only proxies to OpenAI. Identity is passed as header; no user data mixing in the function itself.

---

## 5) Proposed "Memory" System (recommended design)

### A) Journals memory reinvestment (already partially implemented)

- **Store:** On each save, optionally call `memory` with `action: 'embed'` (entry id, entry text, optional AI response); store in `memory_entries` with embedding (e.g. text-embedding-3-small). **Already present:** `lib/memory/embed.ts`, fire-and-forget from bonsaiStorage.
- **Retrieve:** Before each LLM call, optionally call `memory` with `action: 'retrieve'` and query = current entry (or message); get top K snippets (e.g. 5) + `user_memory_summary`. **Already present:** `lib/memory/retrieval.ts`, used in bonsaiAI with dynamic import.
- **Summary:** Periodically (every N entries or when summary older than 7 days) call `memory` with `action: 'summary-update'`; edge function reads last 5 entries from `journal_entries`, calls LLM, writes ≤1200 chars to `user_memory_summary`. **Already present:** `lib/memory/summary.ts`, `maybeUpdateMemorySummary(entryCount)`.

### B) Conversation memory (chat strings) — recommended approach

- **Option 1 — Do not store full transcripts in a separate store:** Keep conversation only inside each entry’s `thread` (current behavior). For "memory" we use only journal text (and optional reflection) for embeddings/snippets; we do **not** add a separate table of chat messages. **Pro:** Simple, no new tables, privacy-preserving. **Con:** Long threads are only in the current entry’s prompt, not in a global "conversation memory."
- **Option 2 — Store raw messages for a limited window:** Add a `conversation_messages` table (user_id, entry_id, role, content, created_at) and retain only last 30 days. **Pro:** Can retrieve "recent conversation" for context. **Con:** More storage, more latency, need RLS and retention policy.
- **Recommended (minimal):** **Do not** add a separate conversation store. Use only **journal + optional reflection** for embeddings and summary. For continue-conversation, the **current entry’s** thread is already in the prompt. If desired, add a **derived "meaning" extract** per entry after a conversation (e.g. one short "what we learned" line) and store that in `memory_entries` or in the user model, instead of storing full chat.

### C) What gets injected into prompts

- **Max token budget for memory:** Cap total "Memory Context" at ~2500 tokens (e.g. ~10k chars). **Already enforced:** `lib/memory/promptBuilder.ts` uses `MEMORY_CONTEXT_MAX_CHARS = 2500`, snippet cap 500 chars, up to 5 snippets.
- **Structure of Memory Context block:**  
  `---\nMEMORY CONTEXT (use only if relevant; do not mention you used memory; do not quote prior journals verbatim):\n[Memory Summary (stable patterns):]\n...\n[Relevant past journal snippets (use only if truly relevant; do not quote verbatim):]\n[1] ...\n...\n---\n`
- **Strict instruction:** Already in the block: do not quote prior journals verbatim; do not mention memory use.

### D) Update cadence

- **Summary:** Refresh when (a) every N journals (e.g. 5), or (b) last summary older than 7 days. **Already implemented:** `lib/memory/summary.ts` (SUMMARY_UPDATE_INTERVAL_ENTRIES = 5, SUMMARY_UPDATE_MAX_AGE_DAYS = 7), keyed by AsyncStorage `memory_summary_last_updated`.
- **How to avoid slowing generation:** Summary update is triggered from client after save but runs in the **memory** edge function; it does not block the main LLM call. Run it fire-and-forget (already so) or move to a scheduled job that calls the same edge function with auth.

---

## 6) Performance + Cost Notes

### Where latency comes from today

- **Client → openai-proxy → OpenAI:** Dominant cost (model inference, network).
- **buildUserContext():** Reads AsyncStorage (getEntries, getMemories, getUserModel, calibration, personalization); typically fast.
- **Optional memory retrieve:** One POST to `memory` (embed query + similarity search + fetch summary). Timeout 8s in `lib/memory/retrieval.ts`; on failure we proceed without memory.

### How retrieval and embeddings add latency

- **Per generation:** One extra HTTP call (retrieve) + embedding of query on server. Target: keep under ~300 ms on warm path (indexed vector search, small K).
- **Per save:** Optional embed call is fire-and-forget; does not block the user.

### Capping latency and cost

- **K limit:** Top 5 snippets (already in code).
- **Truncation:** Snippets 400–500 chars, summary ≤1200 chars (already in code and migration).
- **Caching:** Optional in-memory cache keyed by (user_id, day) for summary + recent snippet ids to avoid repeated retrieve when generating multiple times in a short window. **Not implemented** in repo.
- **Fallback:** On retrieve timeout or error, return empty memory; generation continues. **Implemented** in `lib/memory/retrieval.ts`.

### Simple latency budget (target)

| Step | Target (ms) | Notes |
|------|-------------|--------|
| buildUserContext | &lt; 50 | Local reads |
| Memory retrieve (optional) | &lt; 300 | Embed + vector search + summary fetch |
| openai-proxy + OpenAI | 2,000–15,000 | Depends on model and length |
| **Total (with memory)** | **&lt; 16,000** | Keep retrieve under 300 so total stays within ~25s client timeout |

---

## 7) Concrete Next Steps (actionable checklist)

If you decide to add or harden memory and conversation handling:

### Infrastructure & data

- [x] **RLS on `journal_entries`** (must-have, S): Enforced by migration `20260210000000_journal_entries_rls.sql`. Run `scripts/verify-rls.ts` to validate.
- [ ] **Ensure memory migration applied** (must-have, S): Run `20260209000000_memory_reinvestment.sql` if not already (pgvector, memory_entries, user_memory_summary, match_memory_entries, RLS).
- [ ] **Deploy `memory` edge function** (must-have, S): `npx supabase functions deploy memory --no-verify-jwt`, set OPENAI_API_KEY.

### Safety

- [ ] **RLS verification for memory tables** (must-have, S): Test that a user cannot read another user’s memory_entries or user_memory_summary (e.g. with two test accounts and direct Supabase client).
- [ ] **Redaction rules** (must-have, S): Document that edge logs must never log message body or journal content; add a one-line check in openai-proxy that no sensitive keys are logged. Optionally add a small redaction helper for any future logs that might touch content.
- [ ] **Cross-user isolation tests** (must-have, M): Add tests (or manual QA) that: (1) User A cannot retrieve User B’s snippets/summary via memory API. (2) User A cannot read User B’s journal_entries.

### Behavior & product

- [x] **processEntry memory path** (done): `afterReflectionSaved(entry)` is called fire-and-forget after each successful reflection save; it runs `updateMemoriesFromEntry` (extract → addMemories → updateUserModelFromMemories). Server-side memory (embeddings + user_memory_summary) remains additive.
- [ ] **Optional: in-memory cache for memory** (nice-to-have, M): Cache (user_id, day) → { summary, snippet_ids } with TTL to reduce retrieve calls and latency.
- [ ] **Optional: conversation meaning extract** (nice-to-have, L): If you want "conversation memory" without storing full chat, add a post-conversation step that calls LLM to produce 1–2 sentence "what we learned" and store that in memory_entries or user model.

### Documentation & ops

- [ ] **Document where conversation is stored** (must-have, S): In product/legal docs, state that conversation is stored in the journal entry (local + cloud) and retained until entry or account deletion.
- [ ] **Document memory retention** (must-have, S): How long embeddings and summary are kept; whether they are deleted on account delete (e.g. cascade from auth.users).

---

**End of document.** All references are to the repo as scanned; any missing piece is explicitly marked as unknown or not implemented.
