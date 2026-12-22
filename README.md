# CommitBeats

**Your code has a soundtrack.**

Type a GitHub username and CommitBeats turns their recent commit history into a playable song, with a GitHub-style contribution heatmap and a piano roll that stay in sync with the music.

[Live demo](https://YOUR-APP.vercel.app) · ![screenshot](./screenshot.png)

## Features

- **Commit to music engine**: commits are mapped onto a pentatonic scale, so the result always sounds good.
- **Contribution heatmap**: a 53-week GitHub-style grid with five intensity levels, hover tooltips, a trail that fills in as the song plays, and click-to-seek. Hovering a day plays its note.
- **Piano roll and commit log**: bars light up as each commit plays, with a moving playhead. Click any bar or log line to jump there.
- **Player dock**: play/pause, restart, scrub bar, tempo and volume, plus Lo-fi, Chiptune and Cinematic presets.
- **Generated titles and stats**: total commits, top language, most active hour, song length and a "vibe" (night owl, weekend warrior and so on).
- **Export and share**: download the song as a MIDI file or copy a shareable link.
- **Keyboard shortcuts**: `Space` to play or pause, `←` `→` to step through commits.
- **Demo mode**: a randomly generated demo song, no username needed.

## How commits become notes

| Commit data | Musical result |
| --- | --- |
| Lines added | Pitch (higher for bigger commits) |
| Message length | Note duration (short, medium or long) |
| Time of day | Major scale by day, minor scale at night, plus the overall tempo |
| Repo language | Instrument voice (sine, triangle, square, sawtooth or fat sine) |
| Genre preset | Filter, reverb, envelope and tempo feel |

## Tech stack

- Vanilla JavaScript, HTML5 Canvas, CSS (no build step)
- [Tone.js](https://tonejs.github.io/) for synthesis and scheduling
- GitHub REST API (public data, no login)
- A hand-written MIDI file encoder
- Deployed on Vercel

## Run locally

No install needed, but GitHub requests need a real origin, so serve the folder instead of opening the file directly:

```bash
npx serve .
# or
python3 -m http.server 8000
```

Then open the printed address and enter a GitHub username.

## Deploy

1. Push this folder to a GitHub repository.
2. Import the repository on [Vercel](https://vercel.com). No build settings are needed.
3. `vercel.json` rewrites `/u/:username` to the app, so links like `your-app.vercel.app/u/torvalds` work.

## Known limitations

- Without a token, GitHub allows 60 API requests per hour. Real lines added and deleted are fetched for the 30 most recent commits only; older commits use a SHA-based stand-in for pitch.
- Only public repositories are read, and only the five most recently pushed non-fork repos.
- Browsers need one click or tap before audio can start.

## Roadmap

- [ ] Serverless proxy with GitHub GraphQL for a full-year heatmap and no rate limits
- [ ] Shareable image card with Open Graph preview
- [ ] Commit-type awareness (`fix:`, `feat:`, merges) in the music
- [ ] Chords, bass and drum layers
- [ ] Audio and video export
- [ ] Compare / duet mode for two users
- [ ] React + Vite + Tailwind port

## License

MIT
