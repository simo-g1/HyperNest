# HyperNest Documentation

The root [README](../README.md) is the public project overview. This folder contains the implementation guide and historical notes for contributors.

## Maintained documentation

| Document | Purpose | Read it when |
| --- | --- | --- |
| [Architecture](ARCHITECTURE.md) | Pages, CSS/JS responsibilities, script loading, and system boundaries | Before changing shared code or page structure |
| [Data and Storage](DATA-AND-STORAGE.md) | Product records, browser storage keys, cart limits, orders, and loyalty | Before changing data or persistence |
| [Development](DEVELOPMENT.md) | Local preview, validation, and safe change workflow | When setting up or modifying the project |
| [Tailwind Setup](TAILWIND-SETUP.md) | CLI build, watch command, and stylesheet order | When changing Tailwind classes |
| [Assets](ASSETS.md) | Image, font, icon, and logo asset conventions | When editing or moving assets |
| [Changelog](CHANGELOG.md) | Concise milestones and implementation history | When investigating why a feature exists |

## Historical notes

The [history](history/) directory keeps earlier implementation notes for context. They are not authoritative if they conflict with current code:

- [README-UPDATE.md](history/README-UPDATE.md) — an earlier update package note; some statements were superseded.
- [README-FIXES-2.md](history/README-FIXES-2.md) — checkout, dashboard, recommendations, and image-loading notes from an earlier pass.
- [OPTIMIZATION-NOTES.md](history/OPTIMIZATION-NOTES.md) — first mobile performance pass.

## Documentation conventions

- Current source code is authoritative over historical notes.
- Never describe demo behavior as a production integration.
- Browser storage is local to the current origin; it is not a remote account.
- Update the relevant document when a feature, storage key, build command, or file responsibility changes.
- Keep project-specific notes here. Reusable workflow rules belong in the separate development-workflow repository.
