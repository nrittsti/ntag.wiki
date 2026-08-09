## What do the status letters mean?

- **A** - missing artwork
- **C** - file has unsaved changes
- **L** - missing lyrics
- **M** - missing common tags
- **R** - missing rating
- **RO** - file is readonly

The warnings (A, L, M, R) can be disabled individually in
`Settings --> Scanner`. Hover a file row to see the exact issues.

## Which tags belong to the common tags?

- Album
- Artist
- Genre
- Title
- Year

The *Editor Panel* supports these plus: album artist, track/disc number and
total, composer, language, date, comment, compilation flag, lyrics, rating and
artwork. All other tags can be edited on the low-level *Tags Panel*.

## Where are my settings stored?

| Platform  | Location                                          |
|-----------|---------------------------------------------------|
| Linux     | `~/.config/ntag/` (or `$XDG_CONFIG_HOME/ntag`)    |
| Windows   | `%APPDATA%\ntag`                                  |
| macOS     | `~/.config/ntag/`                                 |
| Flatpak   | `~/.var/app/com.github.nrittsti.NTag/config/ntag` |

Settings, window geometry, visible columns, artwork profiles and genre favorites
are kept in `ntag.ini` inside that folder. Use `-p/--portable` to store them in
the application folder instead. See [Flatpak](Flatpak) for the sandbox-specific
location.

## How do I play an audio file?

NTag has no built-in player. Double-click a file row to open it in your
system's default application; click the `...` button next to the file name to
reveal the file in your file manager.

## Why is my edited file not saved yet?

Changes are kept in memory until you press **Save** (`CTRL + S`). The status
column marks files with unsaved changes with a **C**. The quick filter
*Changed Files* shows only files with pending changes.

## What is the Frame Blacklist in the MP3 settings?

A comma-separated list of ID3 frame IDs (in upper case) that should be removed
automatically whenever you save a file — useful for getting rid of stale or
proprietary frames. See [Get rid of unwanted tags](Use-Cases#get-rid-of-unwanted-tags).
