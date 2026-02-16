# UX improvement suggestions

Suggestions to reduce clutter, improve click psychology, and make the app feel more intentional—without changing functionality. Use as a backlog; implement in any order.

---

## 1. Settings tab — reduce clutter

**Current:** One long scroll with PREFERENCES, LEGAL, ABOUT, many rows, all-caps labels.

**Suggestions:**

- **Group into cards**  
  Wrap each section in a light card (same surface style as wristband preview card): one card for “Preferences” (Subscription, Personalization, Appearance, Privacy, Account), one for “Account & data” (Account row + Delete), one for “Legal & support” (Privacy Policy, Terms, Contact Support). Cards add breathing room and make sections scannable.

- **Soften section labels**  
  Use sentence case and slightly smaller/lighter type (e.g. “Preferences” instead of “PREFERENCES”) so labels don’t compete with row text. Optionally use a small icon or a short divider instead of a bold all-caps block.

- **More spacing between sections**  
  Increase `marginTop` on the second and third section labels (or on each card) so Legal and About don’t feel glued to Preferences.

- **Tuck Legal & support**  
  If you want fewer top-level items: keep one row “Legal & support” that navigates to a sub-screen listing Privacy Policy, Terms, Contact Support. Settings feels shorter; legal stays one tap away.

- **About & version**  
  Keep “About Me” and version at the bottom but give them a bit more margin from the last row so the footer feels intentional rather than cramped.

---

## 2. Order a wristband screen (implemented)

- **Clear hierarchy:** “Pick a mantra” as primary heading, short hint “Tap one to select, then order below.”
- **Selected state:** Selected row has a subtle border and stronger background so the choice feels committed; unselected options use `inkLight` so they’re readable but clearly not selected.
- **Refresh action:** “New mantras” label under the refresh icon so the action is explicit.
- **Flow:** Slightly reduced gap between mantra section and preview card so the screen reads as one task (pick → order).

---

## 3. App-wide patterns

- **One primary CTA per screen**  
  Where possible, a single clear action (e.g. “Order wristband”) with secondary actions (e.g. “New mantras”) smaller or labeled. Reduces decision load.

- **Consistent row tap targets**  
  Settings, more menu, and list rows: aim for at least 44pt height and consistent padding so taps feel reliable.

- **Feedback on tap**  
  Use a brief press state (e.g. opacity or background change) on all tappable rows and buttons so every tap feels acknowledged.

- **Empty states**  
  When a list or section is empty, one line of copy + one action (e.g. “Write 3 entries to unlock mantras” + “Browse the shop”) is enough. Avoid long paragraphs.

---

## 4. Optional future tweaks

- **Settings: “Danger” grouping**  
  Put Delete account/data in its own card at the bottom with a muted red or warning style so it’s findable but not prominent.

- **Subscription row in Settings**  
  Optional: show “Premium” or “Free” (or plan name) as the row value so status is visible without opening Subscription.

- **More menu**  
  Already improved (alignment, spacing, icon column). Optional: add a very short subtitle under the title (e.g. “Settings” → “Account & preferences”) for first-time clarity; only if you add more items later.

---

## Implementation priority

1. **High impact, low effort:** Softer section labels and more spacing in Settings.  
2. **High impact, medium effort:** Group Settings into 2–3 cards (Preferences, Account & data, Legal & support).  
3. **Optional:** Legal sub-screen or “Danger” card for Delete.

No functionality changes required for any of these; they’re layout, hierarchy, and copy only.
