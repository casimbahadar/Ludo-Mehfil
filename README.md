# Ludo Mehfil

Classic Pakistani-style Ludo for phones. One HTML file, no build step, no
dependencies — every sound is synthesised in code and the board is drawn on
canvas. Play pass-and-play on one device, or open a room and play online with
family anywhere in the world.

---

## Features

**Modes**

| Mode | Pieces each | Feel |
|---|---|---|
| Quick | 1 | A few minutes. One piece, straight home. |
| Blitz | 2 | Short, but you can still afford to lose one. |
| Classic | 4 | The full traditional game. |

**Teams (jori)** — exactly four players. Red + Yellow play against Green + Blue,
sitting diagonally. Partners can't capture each other, and a team wins only once
both partners have every piece home.

**House rules** — toggle any of these before starting:
- Extra roll on a six
- Extra roll on a capture
- Three sixes forfeit the turn
- Must capture once before entering home *(off by default)*

**Languages** — English, اردو, and پنجابی (Shahmukhi), with full right-to-left
layout. Every message, button and rule is translated.

**Online rooms** — a 5-letter join code, up to four players on separate phones,
in-game chat with quick phrases, CPU seats to fill empty spots, and rejoin if
someone drops. Moves replay with full animation on every screen, so remote
players watch the dice tumble and the piece hop rather than seeing it teleport.

**Also** — 2–4 players in any human/CPU mix, safe stars, exact roll to finish,
save and resume a local match, sound toggle, haptics.

---

## Deploy it (GitHub Pages, ~3 minutes, all from a phone)

1. Create a new **public** repo, e.g. `ludo-mehfil`.
2. Upload every file in this folder to the repo root. GitHub's
   *Add file → Upload files* works fine in a phone browser.
3. **Settings → Pages** → Source: *Deploy from a branch* → branch `main`,
   folder `/ (root)` → Save.
4. Wait about a minute. The game is live at
   `https://<your-username>.github.io/ludo-mehfil/`
5. Send that link to anyone. No accounts, no installs, no Claude.

> Online rooms **only work on a hosted copy**. Inside a Claude artifact the
> sandbox blocks calls to outside domains, so room creation fails there with
> "Load failed". Pass-and-play still works anywhere.

## Install it like an app

- **iPhone:** open the link in Safari → Share → **Add to Home Screen**.
- **Android:** Chrome offers *Install app* automatically.

Either way it launches full-screen with its own icon.

---

## How to play online

1. One person taps **Online**, enters a name, and taps **Create a room**.
2. They read out the 5-letter code.
3. Everyone else enters the code and taps **Join room**.
4. The host can fill empty seats with CPU, then taps **Start Game**.
5. Tap the dice on your turn; tap a glowing piece to move it. The 💬 button
   opens table talk.

The host's mode and house rules apply to everyone in the room.

---

## Files

```
index.html              the entire game
manifest.webmanifest    makes it installable
icon-192.png            app icons
icon-512.png
icon-512-maskable.png
apple-touch-icon.png
README.md               this file
```

---

## Backend

Online rooms talk directly to a Supabase project (`casim-games`,
region `ca-central-1`, free tier).

| Object | Purpose |
|---|---|
| `ludo_rooms` | one row per room — roster, rules, game state, move sequence |
| `ludo_messages` | chat |
| `ludo_join(code, id, name)` | atomic seat claim; returns seat 0–3, or −1 room missing / −2 already started / −3 full |

Moves are polled about every 1.4 seconds, which is imperceptible for a dice
game and avoids depending on an external websocket library.

**About the key in `index.html`:** it is the publishable **anon** key and is
meant to be public. Row-level security limits it to reading, creating and
updating rooms and posting chat. DELETE and TRUNCATE are revoked, so nobody
holding it can wipe the tables. Knowing a room's 5-letter code is what grants
access to that room — fine for family games; if you ever want private rooms,
the upgrade is Supabase anonymous auth with per-seat policies.

---

## Notes

- **No service worker, on purpose.** Caching is how players get stranded on an
  old version, and online rooms need the network anyway. Everyone always loads
  the current build.
- **Urdu and Punjabi are AI drafts.** They read reasonably, but have a native
  speaker check them before the game goes to family.
- **Old rooms accumulate.** A scheduled job deleting rooms untouched for 24
  hours keeps the free tier tidy — not set up yet.
- **Updating the game:** replace `index.html` and push. Players get the new
  version on their next load.
