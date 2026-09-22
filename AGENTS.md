# Repository Guidelines

## Project Structure & Module Organization

This repository is a code-free VS Code color-theme extension. `package.json` is the extension manifest and registers both themes:

- `themes/dark-modern-tokyo-night-color-theme.json` — dark variant based on Dark Modern and Tokyo Night.
- `themes/Tokyo City Lighter White-color-theme.json` — light variant based on Tokyo City Lighter with neutral UI backgrounds.

Keep user-facing setup notes in `README.md` and release changes in `CHANGELOG.md`. `LICENSE` covers this extension; the `TOKYO_*_LICENSE.txt` files preserve upstream notices and must remain when upstream-derived theme data is redistributed. There are no source, test, or generated-asset directories.

## Build, Test, and Development Commands

No dependency installation or build step is required. Validate the strict JSON manifest with:

```sh
node -e 'JSON.parse(require("fs").readFileSync("package.json", "utf8"))'
```

The light theme contains JSON-with-comments, so preview both themes through VS Code rather than parsing every file with `JSON.parse`. Run `Developer: Install Extension from Location...`, select this repository, reload the window, and choose either `Tokyo Night Mac Dark` or `Tokyo Night Mac Light`. Use `git diff --check` before committing to catch whitespace errors.

Releases are automated: pushing a `v*` tag triggers `.github/workflows/release.yml`, which packages the extension with `@vscode/vsce` and attaches the `.vsix` to a GitHub Release. Only GitHub Releases are published; VS Code Marketplace and Open VSX publishing is intentionally not wired up. The step-by-step procedure and troubleshooting notes live in `docs/releasing.md`, and every file's purpose is listed in `docs/project-structure.md`; keep both in sync with what the repository actually contains. Keep the tag, the `version` field, and the matching `CHANGELOG.md` section in sync. `.vscodeignore` controls what enters the VSIX; keep it in sync with files referenced from `README.md`. The `publisher` field must stay a publisher identifier (`CarolWhite`): `@vscode/vsce` rejects the human-friendly name `Carol White`, so keep the display name in `author.name`, `LICENSE`, and the README instead.

## Coding Style & Naming Conventions

Use two-space indentation in `package.json` and four-space indentation in theme files, preserving each file’s existing style. Keep VS Code color keys in their canonical dotted form, such as `editor.selectionBackground`. Use six- or eight-digit hexadecimal colors and retain the surrounding file’s letter casing. Make narrowly scoped changes: UI work belongs under `colors`; syntax changes belong under `tokenColors` or semantic-token settings. Do not reformat entire theme files for a small color edit.

## Testing Guidelines

There is no automated test framework or coverage target. Test both light and dark themes visually. Check the editor, terminal, sidebar selections, tabs, menus, notifications, focus states, and inactive-window states. Confirm that a UI-only change does not alter syntax highlighting or ANSI colors.

## Commit & Pull Request Guidelines

History uses Conventional Commit-style subjects, for example `feat: init git` and `doc: update LICENSE`. Continue with short imperative messages such as `fix: adjust light selection color`. Pull requests should describe the affected theme and color keys, explain the visual intent, list manual checks, and include before/after screenshots for visible changes. Mention upstream-derived changes and preserve license attribution.
