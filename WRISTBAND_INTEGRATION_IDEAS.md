# Wristband Section — Integration Ideas for Entrepreneurs & Professionals

Ways to integrate the wristband (AI mantras → physical band) for entrepreneurs, business professionals, and software developers/designers without changing the core product.

---

## 1. **Framing & Copy (No Code)**

Keep the same UI; change how you talk about it so it resonates with builders and operators.

- **Entrepreneur / founder**
  - Title: **"Founder band"** or **"Operating mantra"**
  - Copy: *"Your journal surfaces the line you need to hear when things get noisy. Wear it — ship, lead, repeat."*
  - Info modal: *"One phrase that keeps you aligned when priorities pull in different directions."*

- **Professional / business**
  - Title: **"Performance band"** or **"Daily anchor"**
  - Copy: *"Turn your reflections into a single phrase you can wear. A reminder that survives the inbox."*
  - Info modal: *"AI pulls from what you’ve written to suggest mantras that match how you actually work and think."*

- **Developer / designer**
  - Title: **"Build band"** or **"Focus band"**
  - Copy: *"Your words, one line. For deep work, shipping, and the days when context-switching wins."*
  - Info modal: *"A physical cue to get back to the one thing that matters right now."*

**Implementation:** Add a setting (e.g. Settings → “How do you use Bonsai?”) with options like *Personal growth* | *Founder / entrepreneur* | *Professional / work* | *Creator / designer*, and swap section title + info modal copy per choice. Wristband section reads the choice and shows the right strings.

---

## 2. **Context-Aware Mantra Prompts (Light Backend)**

Keep the same wristband UI; make the **AI prompt** depend on how the user identifies (or on inferred context from entries).

- **Entrepreneur:** Bias mantras toward shipping, uncertainty, delegation, energy, saying no.
- **Professional:** Bias toward boundaries, focus, impact, communication, resilience.
- **Developer/designer:** Bias toward deep work, iteration, craft, rest, scope.

**Implementation:** Reuse the existing “sport” or personalization field (or add “primary role” in Settings). In `mantrasAI.ts`, when building the prompt, add 1–2 lines of role-specific instructions (e.g. “User identifies as founder; favor mantras about shipping, uncertainty, and energy”). Same 3 mantras + custom; only the flavor changes.

---

## 3. **“Mantra of the Week” (No Physical Product)**

Position the wristband block as **“Mantra of the week”** or **“This week’s anchor”** — same AI mantras, no order CTA. Good for users who want the ritual without buying a band.

- Single mantra shown (or rotate among the 3).
- Refresh weekly (or after N new entries).
- Optional: “Save to order a band later” or “Add to band” that pre-fills the shop when they’re ready.

**Implementation:** Toggle in the wristband section (or in Settings): “Show mantra only” vs “Show mantra + order band.” When “mantra only,” hide the Order button and optional wristband preview; keep “Generate new mantras” and custom mantra. Link to shop in a small “Want this on a band?” line.

---

## 4. **Post-Entry Nudge (Flow Integration)**

Don’t rely on users scrolling to the Garden. After they save an entry (and you have 3+ entries), show a one-time or occasional nudge:

- *“Your latest entry sparked a new mantra. Tap to see it.”* → opens Home with Garden tab and scrolls to wristband (or a small “New mantra” modal that shows the 3 options and “See in Garden” / “Order band”).

**Implementation:** In `journal/new.tsx` (or wherever you handle “entry saved”), if `canGenerateMantras()` and user hasn’t dismissed the nudge, set a flag and navigate to `/home?page=garden&scroll=wristband` or show a bottom sheet with one mantra + “See all & order band.”

---

## 5. **Single Compact Row in Garden**

If the full wristband block feels heavy, collapse it to one row in the Garden:

- **Left:** “Mantra” or “This week’s anchor” with the selected (or first) mantra text.
- **Right:** “Change” (cycle) and “Order band” (or “Shop”) as small actions.

Tapping the mantra could expand to the full 3-option + custom + order flow in a sheet or inline.

**Implementation:** New component `WristbandCompactRow`: shows current mantra, “Change” calls `cycleMantras` or opens a modal with the full choices; “Order band” same as current shop flow. Place it between the polaroid grid and the locked-species hint (or below the hint). Keep the full section behind “See more” or in Settings for users who want it.

---

## 6. **Work / Life Modes (Optional)**

Let users have two “modes” (e.g. Work vs Personal) and generate separate mantra sets per mode. Wristband section could show:

- Tabs or toggle: **Work** | **Personal**
- Each mode has its own 3 AI mantras + custom; user picks one per mode. Order flow could support “Work mantra” and “Personal mantra” (e.g. two bands or one band with two sides/lines).

**Implementation:** Extend mantras storage to `{ work: MantraSet, personal: MantraSet }`. Settings: “Primary use: Work / Personal / Both.” If “Both,” show Work | Personal in the wristband section and load/save per mode. Order screen could send both selected mantras (or let user choose which to engrave).

---

## 7. **Integrations (Future)**

Ideas that need more product/backend work:

- **Calendar:** “Reminder: your mantra this week is X” (e.g. add to calendar or send a weekly notification).
- **Slack/Notion:** “Post your mantra to #goals or your Notion page” (OAuth + one-way sync).
- **Apple Watch / widget:** Show current mantra on watch face or home screen so it’s visible without opening the app.

---

## Suggested Order to Implement

1. **Framing & copy (1)** — Fast, no backend; makes the wristband feel built for builders.
2. **Context-aware prompts (2)** — Small change in `mantrasAI.ts`; better fit for entrepreneur/professional/designer.
3. **Post-entry nudge (4)** — Drives discovery of the wristband without changing layout.
4. **Compact row (5)** — Reduces clutter in Garden while keeping full flow available.

If you tell me which of these you want in the app first (e.g. “framing + compact row” or “post-entry nudge”), I can outline exact copy and component changes file-by-file.
