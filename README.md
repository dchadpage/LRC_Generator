# LRC Generator

A browser-based tool for creating LRC lyric timestamp files by manually syncing lyrics to audio in real time.

## What is an LRC file?

LRC is a plain-text format that pairs song lyrics with timestamps so media players can display synced, scrolling lyrics. Each line looks like:

```
[01:23.45]This is a lyric line
[01:26.10]
```

The empty-timestamped line marks when the previous lyric ends.

## Setup

No installation required. Open `index.html` in any modern browser (Chrome, Firefox, Edge).

## How to Use

### 1. Load your audio

Click **Load Audio** and select an MP3, OGG, WAV, FLAC, or M4A file. The file is loaded locally — nothing is uploaded anywhere.

### 2. Paste your lyrics

Type or paste your lyrics into the text area on the left. Put each lyric line on its own line. Blank lines are ignored.

Click **Load Lyrics →** to generate the stamping interface below.

### 3. Play the song and stamp each line

Use the transport controls to start playback:

| Control | Action |
|---------|--------|
| **Play** | Start playback |
| **Pause** | Pause playback |
| **Stop** | Stop and return to beginning |
| `Space` | Toggle play/pause (when not typing) |

Click the progress bar at the top to seek to any position in the song.

### 4. Stamp lyric lines

As the song plays, **press and hold** the circle button (●) next to a lyric line at the moment that line begins. Release the button when the line ends.

- **Press** → logs `[timestamp]lyric text`
- **Release** → logs `[timestamp]` (marks the end of that line)

The green timestamp shown next to each button indicates the last time it was stamped.

Repeat for every line in the song. You can re-stamp a line as many times as needed — just press it again.

### 5. Export the LRC file

The generated LRC content appears in the right panel as you stamp.

| Button | Action |
|--------|--------|
| **Undo last** | Removes the most recently logged line |
| **Clear** | Clears all logged lines (asks for confirmation) |
| **Copy** | Copies the full LRC text to the clipboard |
| **Download .lrc** | Saves the file, named after your audio file |

## Tips

- **Do a dry run first.** Listen through the song once to get familiar with the timing before stamping.
- **Use Undo** if you mis-stamp a line. Press Undo twice to remove both the lyric stamp and its preceding empty line if needed.
- **Seek to retry a section.** Click anywhere on the progress bar to jump back and re-stamp a part of the song.
- **One button at a time.** Only one lyric button can be held at once. Holding a second button while another is active is ignored.
- **Stamp during the song, not before.** Buttons only log a timestamp if audio is loaded; they do nothing if no file has been selected.
