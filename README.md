# agy-modus

**Modus Themes (`Modus Operandi` & `Modus Vivendi`) for Google Antigravity CLI (`agy`)**, aligned with GNU Emacs 31's built-in `modus-themes` (`org-mode` prose palette) — plus zero-overhead terminal 256-color palette overrides for Emacs `ghostel` and Ghostty to replace Glamour v2's hardcoded heading color and gray inline-code background pill.

## Included Themes

- [`themes/modus-operandi.json`](themes/modus-operandi.json) — Light theme (`Modus Operandi`, WCAG AAA contrast on `#ffffff`)
- [`themes/modus-vivendi.json`](themes/modus-vivendi.json) — Dark theme (`Modus Vivendi`, WCAG AAA contrast on `#000000`)

Both files set `"paintScreen": false` so `agy` leaves your terminal's own OSC 10/11 background untouched while still providing explicit `bg`/`fg` bases for internal UI styling.

## Palette Alignment (Emacs Modus `org-mode` → `agy`)

| Element | Modus Semantic Role | `Modus Operandi` (Light) | `Modus Vivendi` (Dark) | Controlled By |
| --- | --- | --- | --- | --- |
| Body / Bold | `fg-main` | `#000000` | `#ffffff` | `colors.fg` |
| Inline code (`` `code` ``) | `org-code` (`fg-prose-code`) | `#005f5f` | `#6ae4b9` | `colors.accent` |
| Links | `org-link` (`fg-link`) | `#3548cf` | `#79a8ff` | `colors.linkFg` |
| User prompt | `fg-alt` / `org-level-3` | `#193668` | `#c6daff` | `colors.userFg` |
| Tool labels | `org-level-4` | `#721045` | `#feacd0` | `colors.toolFg` |
| Task labels | `org-verbatim` (`fg-prose-verbatim`) | `#8f0075` | `#f78fe7` | `colors.taskFg` |
| Agent / Done | `org-done` (`green`) | `#006800` | `#44bc44` | `colors.agentFg` |
| Error / Warning | `org-todo` / `org-checkbox` | `#a60000` / `#884900` | `#ff5f59` / `#fec43f` | `errorFg` / `warningFg` |
| Hover / Search | `bg-hl-line` / `lazy-highlight` / `isearch` | `#dae5ec` / `#a4d5f9` / `#f3d000` | `#2f3849` / `#2266ae` / `#7a6100` | `hoverBg` / `searchBg` / `searchActiveBg` |
| Markdown headings | `org-level-2` (`fg-heading-2`) | `#624416` | `#d2b580` | Terminal ANSI 256 slot `27` (light) / `39` (dark) |
| Inline-code background | `bg-main` (no gray pill) | `#ffffff` | `#000000` | Terminal ANSI 256 slot `254` (light) / `236` (dark) |

## Installation

### 1. Copy themes into Antigravity CLI

```sh
mkdir -p ~/.gemini/antigravity-cli/themes
cp themes/modus-operandi.json themes/modus-vivendi.json ~/.gemini/antigravity-cli/themes/
```

Interactive `agy` sessions watch `~/.gemini/antigravity-cli/themes/` and hot-reload `colors.*` changes automatically (restart `agy` to refresh `code.*` fenced code block highlighting).

### 2. Enable adaptive switching in `~/.gemini/antigravity-cli/settings.json`

```json
{
  "colorScheme": "adaptive",
  "lightColorScheme": "Modus Operandi",
  "darkColorScheme": "Modus Vivendi",
  "seasonalThemesOff": "winter-2026"
}
```

Setting `"seasonalThemesOff"` to the active seasonal theme ID (for example `"winter-2026"`, or toggling **Seasonal Themes** off in `/config`) keeps the prompt divider on the plain Modus border color (`#9f9f9f` / `#646464`) instead of seasonal gradient bars. Note that `seasonalThemesOff` expects a string ID, not a boolean.

## Optional: Fix Glamour v2 Headings & Inline-Code Gray Pills

`agy` CLI's theme JSON exposes 23 `colors` roles and 13 `code` tokens, without dedicated Markdown heading or inline-code background keys. Under the hood, `agy` renders Markdown via `charm.land/glamour/v2` + `lipgloss/v2` + `ultraviolet`, which emits **ANSI 256 indexed color codes** for those two elements:

- **Light mode**: heading = `38;5;27` (default `#005fff`), inline-code background = `48;5;254` (default `#e4e4e4`)
- **Dark mode**: heading = `38;5;39` (default `#00afff`), inline-code background = `48;5;236` (default `#303030`)

Because they are indexed 256-color slots (not truecolor RGB), terminals that support palette overrides can remap them natively with zero redraw hooks.

### Emacs `ghostel` (OSC 4 / OSC 104, auto-synced with Emacs theme)

Add this inside `(use-package ghostel :config ...)` so both light (`modus-operandi`) and dark (`modus-vivendi`) frames stay in sync automatically:

```elisp
(defun +ghostel-apply-markdown-palette-a (term)
  "Override Glamour v2 256-color heading & inline-code-bg slots via OSC 4.
In TERM, remap slots per active scheme (`org-level-2' heading & plain bg):
- Light (`modus-operandi'): 27 -> #624416, 254 -> #ffffff.
- Dark  (`modus-vivendi'):  39 -> #d2b580, 236 -> #000000."
  (when (and (user-ptrp term) (fboundp 'ghostel--write-vt))
    (ghostel--write-vt
     term
     (if (eq (alist-get 'scheme (ghostel-theme-colors)) 'dark)
         "\033]4;39;rgb:d2/b5/80\033\\\033]4;236;rgb:00/00/00\033\\\033]104;27;254\033\\"
       "\033]4;27;rgb:62/44/16\033\\\033]4;254;rgb:ff/ff/ff\033\\\033]104;39;236\033\\"))))

(advice-add 'ghostel--apply-palette :after #'+ghostel-apply-markdown-palette-a)
```

For already-open `ghostel` buffers, run `M-x ghostel-sync-theme` after evaluating. If you prefer a subtle paper tint behind inline code instead of transparent white/black, substitute `rgb:f2/f2/f2` (`bg-dim`) for light slot `254` and `rgb:1e/1e/1e` for dark slot `236`.

### Ghostty (`~/.config/ghostty/config`)

For dark mode (`theme = "Modus Vivendi"`):

```ini
palette = 39=#d2b580
palette = 236=#000000
```

For light mode (`theme = "Modus Operandi"`):

```ini
palette = 27=#624416
palette = 254=#ffffff
```

## Notes & Boundaries

- **Single heading color across H1–H6**: `agy` routes all heading levels through Glamour's single `Heading` slot (`27` / `39`), so all heading levels share the `org-level-2` warm brown rather than six per-level colors.
- **Single inline-code syntax**: Standard Markdown has one backtick syntax (`` `...` ``), whereas Org-mode separates `~code~` (`#005f5f`) and `=verbatim=` (`#8f0075`). All backticks follow `colors.accent`; if you prefer file links to take on the Org verbatim magenta, set `colors.linkFg` to `#8f0075` (light) / `#f78fe7` (dark).
- **256-color slot scope**: Only CLI apps emitting indexed 256-color codes `27`/`254` (light) or `39`/`236` (dark) are affected; 16-color ANSI apps and 24-bit truecolor apps are unaffected.
