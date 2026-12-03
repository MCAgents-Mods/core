---
name: "Forms on Holograms Task Record"
description: "Adding the form panel so every agents menu button can open a hologram instead of a flat screen, turning core's own Settings into one, and releasing 0.12.0."
tags:
  - agents/history
  - area/tasks
---

# Forms on Holograms Task Record

**Status:** done

## The request

On 2026-10-17 the owner asked: "Make every button show as GUI hologram likes chat. use same
theme. Plan then work immediately." The attached picture showed chat's flat Models screen as
the kind of page that should become a hologram. The message is the go-ahead, and the owner had
already asked for every branch to be opened as a pull request and rebase-merged in order.

Core's part: a panel kind that pages with fields can be built from, typing into any box on a
hologram, a callback when a hologram closes, and core's own Settings as a hologram. Chat's
part (its Keys, Models, Persona and Wallets pages and their dialogs) is chat's own task record,
`hologram-pages.md`, released against this release.

## Decisions

- **A new panel kind, `Form`:** a title band, rows top to bottom, and up to 3 buttons along the
  bottom. Rows are `FormText` (a wrapped line in a tone), `FormField` (a one-line box, optionally
  secret, optionally with suggestions), `FormArea` (a multi-line box filling the room left),
  `FormToggle`, `FormStepper` and `FormButtons`. Rows that do not fit are not drawn.
- **The mod holds a field's text.** `value` is read every frame and `onChange` gets every edit;
  core holds only the text while the player types it.
- **Suggestions open as a list** from an arrow at the box's right, over the rows below; a pick
  fills the box through `onPick` (by default `onChange`).
- **One typing screen for every box.** Enter ends a field and sends a prompt; Shift+Enter is a
  new line in an area and a prompt; Tab moves to the form's next field; Escape or a click stops.
- **Two form widths:** normal, 160 pixels like the tall panels, and wide, 240 pixels.
- **`Hologram` gets an `onClose` callback**, run once when the hologram closes for any reason.
  The two-argument constructor and `Hologram.of` stay.
- **SETTINGS opens a Settings form hologram** in the menu's place; `AgentsSettingsScreen` goes.
  Save writes and keeps the hologram open, saying it saved.
- **A minor release, 0.12.0:** new API. It follows 0.11.1, the compile-only release that landed first.

## Tasks

| # | Title | Branch | PR |
|---|---|---|---|
| 1 | Task record | `chore/hologram-forms-plan` | #59 |
| 2 | Form panel | `feat/hologram-form` | #60 |
| 3 | Settings hologram | `refactor/settings-hologram` | #61 |
| 4 | Release 0.12.0 | `release/0.12.0` | #62 |

### Task 1 — chore/hologram-forms-plan

This record, and its row in the memory index.

### Task 2 — feat/hologram-form

`Form` and its rows in `core-api` (`FormRow` is sealed: `FormText`, `FormField`, `FormArea`,
`FormToggle`, `FormStepper`, `FormButtons`; plus `FormButton`, `FormTone`, `FormWidth`), drawn
by `FormPanelView` from the layout in `common`'s `FormLayout`, which `FormLayoutTest` covers.
`TypingScreen` now types into any `TypingTarget`: the prompt, a field or an area each say what
Enter does, and Tab asks the form for its next box. `Hologram` carries `onClose`, which
`HologramClient` runs after disposing the panels, however the hologram closed; its two-argument
constructor and `of` stay. `ColumnPanelView`'s width is no longer fixed, so a wide form draws
its band across its whole width. New text: the two typing lines and ON and OFF. Documented in
`wiki/api/hologram-panels.md` and `wiki/api/hologram.md`. Task 3 builds SETTINGS from it.

### Task 3 — refactor/settings-hologram

SETTINGS on the agents menu opens `SettingsHologram` (id `mcagents_core.settings`) through
`Holograms.replacing`, so it takes the menu's place like chat's pages. It is a normal form:
two steppers with their help lines and a two-line status, DEFAULTS and SAVE along the bottom.
Each opening reads `Agents.settings()` into its own draft; SAVE calls `Agents.update` and puts
*Saving...*, then *Saved.* or the failure, on the hologram, which stays open. The `gui` package
and `AgentsSettingsScreen` are gone. Updated `wiki/api/buttons.md` and `wiki/api/settings.md`.

### Task 4 — release/0.12.0

`project-version` 0.12.0, `wiki/logs/0/12/0/CHANGELOG.md` and its row in the logs index, and
the version wherever the state file, the repository rule, the repository map and the overview
name it. `FormField`'s stars builder is `hidden()`, because a record cannot have a builder named
like its `secret` component. Trying the pages in game added two things: Ctrl+Backspace deletes
back to the start of the line (a field had no quick way to be emptied), and a new hologram turns
aside in 20° steps instead of 40°, because a dialog beside a wide page opened about 100° away,
out of sight. Settings is a wide form, so its stepper labels fit. Built green; the Settings hologram and chat's pages were tried on
Fabric, NeoForge and Forge 26.3. The `PR` column is filled.
