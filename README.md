# Little T help desk

An unofficial help site for sellers, shoppers and workers at the Little Treasures Kid's Sale in Louisville. It's built from posts in the sale's Facebook group and from littletsale.com.

- **Demo (GitHub Pages):** https://javidcode.github.io/Little-Treasures-Help-Desk/
- **Claude artifact version:** https://claude.ai/artifact/7JQ2RUj456oXgLMurbnS1R (private until shared)
- **Site source:** `index.html`, a single file. Answer cards are in the `Q` array; the tools use `CUR`, `EV`, `WK`, `LISTS`, `STEPS`, `PR` and `LIM`; the top banner uses `NOW`.
- **Daily update:** the "Little T help desk: daily update" scheduled task in the Claude app reads new group posts each morning, drafts changes in `draft/`, and after you approve, publishes them to the Claude artifact and pushes them here (which updates the GitHub Pages demo).
- **Update log:** `CHANGELOG.md`
- **Backups:** `backups/`
- **Collected posts:** `data/` holds text from a private Facebook group. Keep it out of any public repository (see `.gitignore`).
