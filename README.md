# mpv-scripts

Two Lua scripts for [mpv](https://mpv.io):

- **library**: shows your movie and series folders as a grid of thumbnails, with resume, search and a file browser.
- **subsync**: shows the subtitle lines and the speech waveform on a timeline, so you can drag the subtitles into sync.

![Library: the Movies tab](screenshots/movies.png)

## Requirements

- mpv. The scripts were tested on mpv 0.42.
- `ffmpeg` and `ffprobe` in your `PATH`. The library uses them for thumbnails and file details. Subsync uses them to read the subtitle lines and the audio.
- Optional: [uosc](https://github.com/tomasklaen/uosc). Both scripts hide parts of uosc while they are open, and subsync keeps the space above the uosc timeline. Both scripts also work without uosc.
- Optional: `wl-copy`. The library uses it to copy text when mpv cannot set the clipboard itself.

## Installation

1. Copy the two folders in `scripts/` to `~/.config/mpv/scripts/`.
2. Copy the files in `script-opts/` to `~/.config/mpv/script-opts/`.
3. In `script-opts/library.conf`, set `dirs` to your library folders.

```sh
git clone https://github.com/Rishabh672003/mpv-scripts
cp -r mpv-scripts/scripts/library mpv-scripts/scripts/subsync ~/.config/mpv/scripts/
cp mpv-scripts/script-opts/*.conf ~/.config/mpv/script-opts/
```

## library

Press `Alt+l` to open or close the library. Press `Ctrl+o` to open it on the Files tab. The library also opens when mpv starts with nothing to play, for example `mpv --idle --force-window`.

### Tabs

- **Continue**: the titles that you played last, newest first. Each title resumes at the file that you played last.
- **One tab for each library folder**, for example Movies and Series. Each file or folder in a library folder is one title. A folder with many files, for example a series with seasons, is one title.
- **Files**: a file browser. Press `v` in a folder to show that folder as a temporary library tab. Press `Esc` to go back to the Files tab.

![Library: the Continue tab](screenshots/continue.png)

![Library: the Files tab](screenshots/files.png)

### Titles

Press `Enter` on a title to open it. A title with one file starts to play. A title with many files opens a list of its files. The library marks the file that you played last.

![Library: a series](screenshots/detail.png)

Press `i` to open the info panel. The panel shows the file, its size and length, the video format, and the audio and subtitle tracks. In the panel, `a` and `s` select the audio and subtitle track to play.

![Library: the info panel](screenshots/info.png)

### Thumbnails

The library makes each thumbnail one time and keeps it in `~/.cache/mpv/library/`. It uses the first source that it finds:

1. An image in the title's folder: `poster.jpg`, `folder.jpg` or `cover.jpg` (or `.png`).
2. The cover image in the video file, if the file has one.
3. A frame 5 minutes into the video. Shorter videos use a frame at 30 seconds, or the first frame.

To make all thumbnails again, delete the files in `~/.cache/mpv/library/`.

### Unfinished downloads

The library shows files that end in `.!qB`, `.part` or `.crdownload`. The caption of their title is "downloading". For qBittorrent, turn on "Append .!qB extension to incomplete files" in Options → Downloads.

### Keys

| Key | Action |
| --- | --- |
| Arrows, `h` `j` `k` `l`, mouse wheel | Move |
| `Enter`, left click | Open or play |
| `r` | Resume the title |
| `p` | Play all files of the title or folder |
| `Shift+Enter` | Add to the playlist (Files tab) |
| `i` | Info panel |
| `c` | Copy the title's name, length and size (movies), or the path |
| `s` | Change the sort order: A–Z, recently added, recently played |
| `/` | Search |
| `Tab`, `Shift+Tab` | Next tab, previous tab |
| `v` | Show the folder as a library tab (Files tab) |
| `~` | Go to the home folder (Files tab) |
| `Backspace` | Go back |
| `Ctrl+r`, `F5` | Read the library folders again |
| `Esc` | Close |

The bottom of the screen always shows the keys for the current view.

### Settings

`script-opts/library.conf`:

| Setting | Default | Description |
| --- | --- | --- |
| `dirs` | `~/Videos` | The library folders, separated by commas |
| `exts` | `mkv,mp4,avi,...` | The file extensions to show |
| `accent` | `f2b134` | The highlight color, as RRGGBB |
| `posters` | `yes` | Make thumbnails |
| `open_on_idle` | `yes` | Open when mpv starts with nothing to play |

## subsync

Press `Alt+s` while a video plays. A bar opens above the seekbar. The bar shows each subtitle line as a block on a timeline, and the speech waveform under the blocks. Drag the blocks onto the speech to change the subtitle delay.

![Subsync](screenshots/subsync.png)

| Key | Action |
| --- | --- |
| Drag the timeline | Change the delay |
| Mouse wheel on the bar | Zoom the timeline |
| `Enter` | Start the current line now |
| `z`, `x` (mpv default keys), `−` `+` buttons | Change the delay by 0.1 seconds |
| `Ctrl+Backspace` | Set the delay to 0 |
| `Ctrl+s` | Save the subtitles with the new delay, as `<video>.<language>.synced.srt` |
| `Esc` | Close the bar |

Subsync can show image subtitles (PGS, VobSub) on the timeline, but it can save only text subtitles.

### Settings

`script-opts/subsync.conf`:

| Setting | Default | Description |
| --- | --- | --- |
| `accent` | `f2b134` | The highlight color, as RRGGBB |
| `span` | `24` | The seconds that the timeline shows when it opens |
| `bottom` | `48` | The pixels kept free under the bar for the uosc timeline |
| `waveform` | `yes` | Show the speech waveform |

## Screenshots

The screenshots show a demo library of generated videos.
