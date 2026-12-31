# The Pandora Expedition

The Pandora Expedition is a turn-based game on Roblox. You play a prisoner sent to the New World, an undiscovered continent, on an expedition ordered by Queen Pandora. From the outpost of Fort Vigil you go on expeditions with a party, vote on what to do at each event, and fight what you find.

Behind the expedition is a longer story: the Queen has lived these years thousands of times, and this is her last life.

> **Spoilers:** the files in `docs/` give away the whole story.

## Documentation

Each topic has its own file in [`docs/`](docs/).

| Topic | What it covers |
| --- | --- |
| [Gameplay](docs/gameplay.md) | How a run works, the outpost's services, and game terms |
| [Story](docs/story.md) | World history, the four arcs, and the endings |
| [Characters](docs/characters.md) | Who everyone is, what they hide, and how they talk |
| [Events](docs/events.md) | Expedition events, enemies, and what is written so far |
| [VFX](docs/vfx.md) | How we layer and time battle effects, with real settings |
| [VFX breakdowns](docs/vfx-breakdowns.md) | Steve's reference videos, explained one by one |
| [VFX files](docs/vfx-files.md) | What each of Steve's 32 open source effects teaches, and license limits |
| [Open questions](docs/open-questions.md) | Conflicts between drafts and unfinished parts |
| [Decisions](docs/decisions.md) | Key choices and the reasons for them |

These files are a summary. The full dialogue and event text is in the "TPE Story / Dialogue" document, which is not stored here.

## Documentation rules

- Write everything in Markdown. This file is the overview, and details go in `docs/`.
- Keep one topic per file, and add each new file to the table above.
- Keep all documentation under 500 lines in total. To check: `cat README.md docs/*.md | wc -l`
- Update or remove outdated text instead of adding to it. Git keeps the old versions.
