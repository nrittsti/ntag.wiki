## Toolbar

![](images/ntag_toolbar.png)

**Open Directory**

Switch current working directory and load an new file list.

**Adjust Artwork**

Adjust some properties of the embedded artwork media.

**Number Track**

Persist the current sorting order to the *track* tag. 

You can also randomly shuffle your file list.

**Rename**

File Renaming with custom pattern, based on the meta data and tags.

**Settings**

Open the user settings dialog.

## File list

![](images/ntag_filelist.png)

The file list is highly configurable:

- You can sort the file list by left clicking on any column header.
- You can add and remove columns by right clicking on the table header.
- You can play an audio file with a double click.
- You can change the column order with Drag’n’Drop 
- You can resize any columns

The letters in the *status* column have the following meaning:

- **A** - missing artwork
- **C** - file has unsaved changes
- **L** - missing lyrics
- **M** - missing common tags
- **R** - missing rating
- **RO** - file is readonly

## Sidepanel

![](images/ntag_sidepanel.png)



**Editor Panel**

High level tag editing for one or more selected files. Only common tags are supported here.

**Lyrics Panel**

Edit the lyrics tag. Exactly one file must be selected.

Offers a minimalistic search function. You can add custom search provider URLs in the settings dialog.

**Tags Panel**

Low level editing of ID3-Tags. 

Exactly one file must be selected.

Right click to open the context menu.

You can create, delete and modify any ID3-Tag.

**Header**

Displays some technical stuff about your files. 

Exactly one file must be selected.

You can see information about the audio encoding.

You can see the old ID3 Version 1 tags, if they are present.

And you can see which ID3 Version 2 is used, 2.2, 2.3  or 2.4.

```
MP3AudioHeader
-----------------------------------

Encoding      mp3
Samplerate    44100 Hz
Bitrate       ~191 kbps (VBR)
Channels      Joint Stereo
Lengths       234 seconds
Encoder       LAME3.92 
MPEG Version  MPEG-1 Layer 3

ID3v11Tag
-----------------------------------

Title     The Struggle Within
Interpret Metallica
Album     Metallica
Genre     Metal
Year      1991
Comment   3
Track     12

ID3v3Tag
-----------------------------------
provided
```

**Logging**

Displays some useful logging information from internal audio file processing.

## Statusbar

![](images/ntag_statusbar.png)

1. Click to refresh the filelist view
2. Click to change the Quick Filter:
   - **All** (show all files)
   - **Missing Artwork** (show only files without artwork)
   - **Missing Metadata** (show only files without basic metadata)
   - **Missing Rating** (show only files without rating)
   - **Changed Files** (show only files with unsaved changes)
   - **Missing Lyrics** (show only files without lyrics)
3. Total number of files
4. Total playtime
5. Total file size. You can switch the unit between decimal and binary in the settings dialog.
6. Number of selected files
7. Playtime of selected files
8. Size of selected files. 
9. Directory path. Click to open that directory in your default file manager.

## Keyboard shortcuts

| Shortcut | Action |
| -------- | ------ |
| `CTRL + O` | Open directory |
| `CTRL + S` | Save files |
| `CTRL + A` | Adjust artwork |
| `CTRL + R` | Rename files |
| `CTRL + N` | Number tracks |
| `CTRL + I` | Open settings |
| `CTRL + E` | Hide / show editor |
| `CTRL + Q` | Quit |
| `F5` | Refresh the file list (re-apply current filter) |

## Settings

The settings dialog (`CTRL + I`) groups options by tab:

**General** — theme (light/dark, requires restart), language (requires restart),
binary vs. decimal file size units, default rename pattern, strip unsafe file
name characters, genre favorites, date format.

**Scanner** — whether to scan subfolders, show directory scan errors, and which
missing-tag warnings to display.

**MP3** — write ID3v1.1, write ID3v2.3 vs. ID3v2.4, POPM rating frame options,
frame blacklist, release date mapping.

**MP4 / OGG / FLAC / WMA** — per-format rating conversion tables.

**Artwork** — default image format (JPG/PNG), quality, max size, max resolution
and whether to enforce a single artwork per file. These values also apply when
loading/pasting new artwork in the editor.

**Lyrics** — search provider URLs. One URL per line; `input` is replaced by
`title artist` when you click a provider link in the lyrics panel.
