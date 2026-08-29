# SYNCS Hackathon 2026 — Games Across Time

A collection of browser-based reinterpretations of traditional games from around the
world, plus the exhibit-style website that ties them together.

Everything is static HTML/CSS/JS — no build step.

## The games

| Folder | Game | Origin |
| --- | --- | --- |
| `agalmata/` | Agalmata — Ἀγάλματα (Statues) | Greece |
| `fukuwarai/` | Fukuwarai — 福笑い | Japan |
| `jegichagi/` | Jegichagi — 제기차기 | Korea |
| `rock-toss/` | Jacks / Fivestones — webcam edition | England |
| `games-across-time-draft/` | The exhibit website that hosts them | — |

Several of the games use webcam hand tracking, which needs a **secure context** —
they will not run from `file://`.

## Run it

Serve the repository root over localhost:

```bash
python3 -m http.server 8000
```

Then open the game you want, e.g. `http://localhost:8000/rock-toss/` or
`http://localhost:8000/games-across-time-draft/`.

Each folder has its own README where one exists.
