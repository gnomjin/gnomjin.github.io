# Doomsday Command Board — unofficial web build

Fan-made companion board for **Doomsday: Last Survivors**: hero codex, pairings, tactics, war events and calculators in five languages (KO / EN / RU / ZH / JA).

- Live site: https://gnomjin.github.io/doomsday-board/
- Language: the board follows the browser language on first visit (`ko`, `ru`, `zh`, `ja`, otherwise `en`). You can also link directly with `?lang=en`, `?lang=ko`, `?lang=ru`, `?lang=zh` or `?lang=ja`, or use the KO / EN / RU / 中文 / 日本語 buttons in the header.
- Saved data: your owned heroes, checklist ticks, saved squads, calculator inputs and language choice stay in your own browser (`localStorage`). Nothing is sent to any server.

Unofficial board. Not affiliated with IGG. Doomsday: Last Survivors is the property of its respective owner.

## Structure

`index.html` is a single self-contained file (no external scripts, fonts or images). GitHub Pages serves the `main` branch root.
