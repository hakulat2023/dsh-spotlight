# Changelog

## 1.1.0 — 2026-12-21

- Support DeepSeek Harness `0.3.0-rc.4` and declare `engines.dsh`
  (`^0.3.0-rc.4`).
- Move the palette stylesheet from a module-evaluation DOM side effect to the
  Client module `meta().stylesheets` contract, so DSH owns the `<style>` element
  and removes it on disable or HMR teardown.
- Declare the built-in client providers in `dsh.client.inject` for the current
  client prefetch graph.
- Mark the palette overlay as a window-drag exclusion so macOS Desktop does not
  treat pointer input over the palette as a title-bar drag.
- Update the requirements, install pins, architecture notes, and verification
  suite for the current DSH client module model.

## 1.0.3 — 2026-11-05

- Add settings deep links: every entry in the shell's `settings.section` slot
  becomes a `Settings → Section` palette command that opens the panel directly
  on that tab through the settings store's `openSection(id)` action, falling
  back to open-then-click when the store handle is unreachable.
- Third-party sections (for example `plugin-config-*`) are picked up
  automatically; the catalog refreshes with slot declarations and locale
  changes.

## 1.0.2 — 2026-11-05

- Sharpen the plugin description across `package.json`, both READMEs, and the
  locale dictionaries: lead with the one-shortcut pitch (`Cmd/Ctrl+Shift+P` or
  `/`) instead of a plain feature list.
- Bump pinned install commands to `#v1.0.2`.

## 1.0.1 — 2026-11-03

- Match the palette panel to the DSH input surface with
  `--dsw-specific-input-major`, so dark mode is no longer washed out.
- Use `--dsw-alias-interactive-bg-hover` for the selected row; the old layer
  token matched the new dark panel background.
- Widen the panel from `560px` to `min(720px, 92vw)`.
- Refresh the light and dark README screenshots and add a dark-theme preview.

## 1.0.0 — 2026-11-03

Initial public release.

- Spotlight-style command palette in `shell.overlay`, opened by
  `Cmd/Ctrl+Shift+P` or `/`.
- Built-in commands for settings, plugins, session search, workspace creation,
  keyboard shortcuts, new session, archive, compact, left/right columns,
  workspace files, theme, and language.
- Shortcut mirror that exposes the shell's configurable shortcut catalog with
  keycaps and runs entries through the shell registry.
- Extensible `spotlight` command service with localized title/group/keyword
  search and focus/scroll management.
- Owned stylesheet, locale dictionary, commands, shortcuts, and slot entry, all
  released through Cordis effects.
- VM-based verification suite and GitHub Actions workflow.
