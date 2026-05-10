# TTRPG Combat Manager

A focused, drag-and-drop initiative tracker and combat manager for tabletop RPGs. Track HP, conditions, attacks, and round counts in one place — works on phone, tablet, and desktop.

**Live demo:** https://_yourusername_.github.io/_repo-name_/

## Features

- Drag-to-reorder initiative on touch and mouse
- Single combatants and grouped mobs (e.g. `4x Goblins`)
- HP, AC, and conditions per combatant
- Round counter with auto-incrementing turn tracking
- Event log of every damage, heal, condition, and round change
- Bottom-sheet quick add for mid-combat additions
- Built-in monster suggestions
- Responsive: phone shell on mobile, two-pane layout on desktop

## Deploying to GitHub Pages

1. Create a new GitHub repo and push these files to the default branch.
2. In the repo: **Settings → Pages → Build and deployment**.
3. Source: **Deploy from a branch**. Branch: `main` (or whatever you pushed to), folder: `/ (root)`.
4. Save. GitHub will publish at `https://<username>.github.io/<repo>/` within a minute or two.

That's it — no build step needed. The app is a single static `index.html` plus one helper `.jsx` file; React, Babel, and Google Fonts load from public CDNs at runtime.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app (entry point GitHub Pages serves) |
| `tweaks-panel.jsx` | Tweaks panel component (loaded via `<script>`) |
| `monsters/manifest.json` | Lists which YAML collection files to load |
| `monsters/*.yaml` | Monster collections — edit, add, or remove freely |

## Monsters

Monsters load at runtime from `/monsters/*.yaml`. Each file is one **collection** (e.g. "SRD 5e Basic", "Cosmic Horrors").

### Adding a new collection

1. Drop a YAML file in `monsters/` following the same shape as `srd-5e-basic.yaml`:
   ```yaml
   name: My Homebrew
   id: my-homebrew
   description: A short blurb.
   monsters:
     - name: "Bone Drake"
       hp: 90
       ac: 16
       cr: "5"
       type: dragon
       attacks:
         - name: "Bite"
           bonus: 7
           damage: "2d10+4 piercing"
   ```
2. Add an entry to `monsters/manifest.json`:
   ```json
   { "id": "my-homebrew", "file": "my-homebrew.yaml", "defaultEnabled": true }
   ```
3. Push and reload. The collection appears in **⚙ Collections** inside the monster picker.

### One-off custom monsters

Click **+ New Monster** in the picker. These save to your browser's `localStorage` only — they don't sync across devices. Use a YAML file if you want them shared/version-controlled.

### Combat state

Active encounters (combatants, HP, round, log) auto-save to `localStorage` so a refresh won't lose your place. The **End Combat** button clears it.

## Notes / future improvements

- **In-browser Babel.** JSX is transpiled at load time. Fine for personal use; for a production deploy precompile with esbuild or Vite to remove the Babel runtime (~3 MB) and the first-paint flash.
- **Local-only state.** Combat state is React state, not persisted. Refresh = lose the encounter. Add `localStorage` persistence if you want resume-after-reload.
- **No backend.** Everything runs in the browser; no API keys, no analytics.

## License

Personal project — use however you like.
