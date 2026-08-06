# Changelog

All notable changes to **Decidedly** are recorded here. The tool is a single
file (`board.html`); each version is a self-contained release of that file.

## v1.4.1 — 2026-08-06

### Added
- **Reorder the steps in a sequence diagram.** ▲ ▼ next to the **×** on each
  step, and the picture redraws as they move. This finishes what v1.4 started:
  columns, sections and rows all learned to reorder there, and sequence steps
  were the one ordered list left out — getting a step into the right place
  meant retyping every row below it.

### Fixed
- **Long messages are no longer cut off in the diagram.** The picture was
  sized purely from how many actors it had, so a message longer than the space
  that happened to be left was simply chopped — a note pointing back at its own
  actor lost everything but its first word, and a right-to-left message lost
  the words it started with. The diagram is now sized from the text in it.
  Short labels look exactly as they did.
- **Long actor names stay inside their box.** The name boxes were a fixed
  width, so a longer name spilled out of its own box and into its neighbour's.
- **A wide diagram no longer shrinks into illegibility.** It scales down only
  as far as the text stays readable, then scrolls sideways instead.
- **A wide diagram is no longer cut off in the PDF.** Export cropped it at the
  page edge, losing the right-hand actors, with nothing on screen to say so. It
  now scales to fit the page.

## v1.4 — 2026-08-06

### Added
- **Pick-list columns of your own.** Edit mode gains **+ pick col** alongside
  **+ text col** and **+ date col**. The new column comes with its own list of
  values, editable in the same edit-bar editor the decision list uses, labelled
  with your column's header. Deleting the last column that uses a list removes
  the list with it. Colour still belongs to the decision list: the tones are
  keyed by value and shared, so a value called "Keep" in one list would
  otherwise recolour rows in another.
- **Reorder sections.** ▲ / ▼ in each section heading in Edit mode. Open detail
  drawers, ticked exit criteria and parked follow-ups move with the section
  rather than staying behind on the position it left.
- **Reorder rows.** ▲ / ▼ in the row tools, next to **× row**. Row order is
  export order, so this reaches Excel and PDF. Under a filter the arrows move a
  row past the rows you can actually see, not past hidden ones, and **#**
  renumbers so it still reads top to bottom.

### Fixed
- **Moving a row into a section you built by hand no longer discards the
  values.** The board claimed the destination "has no column for" headers that
  were plainly visible in it, and declining that warning dropped the data.
  Columns you add get an internal key that renaming the header never changes,
  and only the keys were being compared. Headers are now matched too, as long
  as the column is the same kind, so text can't land in a date picker.
- **A decision value with no colour no longer renders as "＋ set".** The
  placeholder for an empty cell was reused for "no colour assigned" — the same
  thing only while every value in use had one. Delete a colour from a value and
  its cells read as unset while plainly showing the value.
- **Renaming or deleting a decision value now reaches every decision column in
  a section, not just the first.** A second one kept the old value.
- **Screen readers now read a chip by its own column.** Every chip announced
  itself as "Decision", whichever column it was in.
- **Deleting a section no longer opens a drawer on the wrong row.** Open
  drawers and ticked exit criteria below the deleted section shifted onto the
  wrong section and came back that way from a saved board.
- **A section can no longer collide with the parking lot.** A section whose id
  was `parked` shared one fold state with the parking-lot panel: collapsing
  either collapsed both, and it saved that way. Only reachable by importing a
  board authored outside the tool. *Upgrading: the parking lot opens expanded
  once, because its fold state is stored under a new key. Sections are
  unaffected.*
- **The board now uses the width of your screen.** The page was capped at
  1160px while the grid wanted more, so the table scrolled sideways and the row
  tools — including **move to…** — sat off the right edge, while the topic
  column was squeezed. Fixed at 1440px and above; narrower screens scroll as
  before.

## v1.3.1 — 2026-08-03

### Fixed
- **Typing `</script>` into a cell no longer truncates the HTML snapshot.** Every
  row after it used to vanish from the exported file, and the board only failed
  to open once the recipient tried — the export itself said "✓ Saved".
- **Typing `<!--<script>` into a cell no longer produces a blank snapshot.** The
  exported file swallowed the rest of itself, so it opened dead: no board, no
  rows, nothing to recover. Any text you type now survives the round-trip
  exactly as you typed it.

## v1.3 — 2026-08-03

### Added
- **Add your own columns.** In Edit mode, every grid section gains **+ text col**
  and **+ date col**. Name the header in place, reorder columns with ‹ ›, remove
  one with ×. New columns flow into Excel, Save HTML, JSON and the leak check
  automatically — they were never special-cased.
- **Dates on decisions.** A date column is a native picker, so a whole room
  types one format instead of "next Tue" / "12/9" / "Sept". The board and the
  PDF show it in the reader's locale; Excel keeps ISO so the column sorts; the
  Copy summary matches what the room saw on screen.
- **Move a row to another section.** A "move to…" picker in the row tools
  relocates a row between grid sections. If the destination has no column for
  something the row is carrying, it says exactly what will be dropped before it
  does it — nothing is kept invisibly, because an invisible value would trip the
  leak check pointing at a cell you can't see, and would ride into a client
  snapshot.

### Fixed
- **Renaming a column header or a section tag no longer SHOUTS.** Both render
  inside uppercase styling, and the editor was saving the *rendered* text, so
  "By when" was stored — and exported to Excel — as "BY WHEN".
- **Renaming something and immediately clicking a button no longer loses the
  rename.** Buttons don't take focus on mousedown in Safari or Firefox, so the
  edit was never committed before the board redrew.
- **Adding a row after deleting one no longer repeats a number.** New rows now
  take the next free number rather than the row count. Existing numbers are
  never rewritten, so a note that says "see row 3" stays true.
- **Deleting a row no longer opens an unrelated row's detail drawer.**
- Load-bearing columns (the decision column, `#`, Topic, Notes) now refuse to be
  deleted and say why, instead of quietly breaking the parking lot, the progress
  meter or the copy summary.
- The Excel export keyed its narrow first-column width to whatever sat in
  position 0; it now follows the `#` column itself, so reordering can't squash
  the wrong column.
- Reset's confirmation now admits it also returns the columns to the template's.

### Note
A v1.3 board opened in an older `board.html` keeps all its values, but custom
columns lose their *type* — a date column renders as a plain text cell.

## v1.2.2 — 2026-07-19

### Added
- **A first-run welcome bar.** The board opens full of the OmniCart sample, and
  "Reset board" hides in the ⋯ overflow menu — so a first-time opener had no
  obvious way to clear it and start their own session. On the very first open, a
  slim, dismissible bar now names the sample content and offers a one-click
  **Start a blank board**. It retires for good once dismissed, on your first
  edit, or when you enter Edit mode, and never appears on an exported snapshot a
  client opens.

## v1.2.1 — 2026-07-18

### Changed
- **The header shows one brand at a time.** Decidedly by default; the moment you
  add a company logo it steps aside and your logo(s) take the identity slot, so
  the tool's mark and a client's mark never sit side by side as if they were
  partners. Decidedly's attribution moves to the footer, which now reads
  **"Made with Decidedly."**

### Fixed
- **Adding a logo no longer breaks the toolbar.** A right-side logo used to float
  into the middle of the header, and any logo could push the overflow (⋯) menu
  onto a second row where its dropdown opened off-screen. The controls now stay
  in one right-aligned cluster and logos live in a dedicated slot.
- **The leak / image-export banner scrolls into view** when a client export is
  blocked, so you can see why it stopped instead of nothing appearing to happen.

## v1.2 — 2026-07-18

### Added
- **A proper identity.** A "Decidedly" logo — a folded write-up sheet with a
  decision check, on an amber tile, paired with a serif wordmark. It appears as
  the favicon (inlined, no network call), in the header, and in the footer.

### Changed
- **Brand colour is now amber** (`#a15d0e`) instead of the old green, matching
  the logo. AA contrast verified for every accent pairing.
- **Clearer status colours.** With amber as the brand, the palette now reads as
  three distinct signals: amber = agreed / confirmed, **blue** = needs
  definition, **red** = destructive actions and the leak stop-signal. (Blue and
  red both used to be amber.)

### Fixed
- The decision-tone editor no longer mislabels its options with a fixed colour
  name ("green ✓") — the labels now describe the treatment, so they stay honest
  when you change the brand colour.

## v1.1 — 2026-07-18

### Added
- **Download a sequence diagram as PNG** — a ⬇ PNG button under each live
  diagram rasterises it at 2× in the current theme. It's client-facing, so it
  runs the same leak check as the other exports before saving.

## v1.0 — 2026-07-18

First public release. A single, self-contained HTML file for running a
discovery session and walking out with the decisions captured — no install, no
server, no dependencies, and no network calls.

### Added
- **Decision chips + custom pick-list** — cycle each row through your own
  vocabulary, with distinct states (e.g. *Agreed* outlined vs *Confirmed*
  filled ✓); the colour drives the row accent and the progress meter.
- **Session-complete state** — when every row is resolved, the meter reads
  "✓ All N resolved" and a calm banner invites you to Export or Copy summary.
- **Spotlight card** — the one decision a session hangs on, framed as options
  with what each *buys* and *costs*.
- **Live sequence diagrams**, **screenshot galleries** (add or paste), **detail
  rows**, **exit criteria**, and a **parking lot** for follow-ups.
- **Edit mode** — rewrite every title, header, option, and step in the browser;
  add or remove rows and sections. No JSON required.
- **Brand colour + logos** for co-branded, client-ready deliverables.
- **Leak check** — keep internal notes off the client screen; the client-facing
  exports run it automatically and block before anything slips out.
- **Exports** — JSON (round-trips back in), Excel (a real `.xlsx`, one sheet per
  section, no library), Save HTML (a frozen shareable snapshot), and Print / PDF.
- **Light / dark** theme (seeds from the OS, remembers your pick), full
  `localStorage` persistence, and a leave-the-page guard.
- **Blank Reset** — clear all text back to placeholders while keeping the
  template scaffold, behind a confirmation.
- **Streamlined toolbar** — exports collapse into an **Export** menu, with
  Import/Reset in an overflow menu (keyboard- and outside-click-dismissable).
- **Neutral, brand-aware header** — the header stays neutral in both themes; your
  picked brand colour drives the accents (meter, chips, tags, wordmark) instead
  of flooding the bar.
- **Accessible & semantic** — `<!doctype html>` + `lang`, real `<h1>`/`<h2>`
  headings, ARIA labels on editable cells, and AA-contrast text throughout.
- **Resilient save** — edits survive even if `localStorage` is full (kept in
  memory, with a badge warning) instead of throwing.
- Permanent **Decidedly** wordmark and author/MIT-license credit in the footer.

MIT-licensed. Created by Ramprasad Bommaganty · https://keepingupwiththecloud.com
