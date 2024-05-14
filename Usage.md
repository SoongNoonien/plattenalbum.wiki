# Setup MPD

To use Plattenalbum you need to set up an instance of the [Music Player Daemon](musicpd.org). First you need to install MPD on your system. For example you can install the respective package provided by your distribution. Now you need to configure MPD. Here is an example config which should be sufficient in most cases:

```
db_file			"~/.mpd/database"
state_file		"~/.mpd/state"

audio_output {
	type		"pulse"
	name		"Music"
}
```

To run MPD save this file under `~/.mpd/mpd.conf` and execute `systemctl --user enable --now mpd.socket`. Plattenalbum should now be able to connect to MPD without any additional configuration.

# Main Window

The main part of Plattenalbum is the browser where you can browse your music hierarchically by artists and albums.

### Album View
Click on an album in the browser to open the album view. To play or append the whole album use the buttons at the top. Click left on a song to play it immediately. Click middle on a song to append it to the playlist. Click right on a song to open a context menu. Drag a song to the playlist to enqueue it at an arbitrary location.

### Search
Simply type to search for artists and songs. Clicking on results takes you to that item in the browser.

### Playlist
Click left to play a song immediately. Click middle to remove a song from the playlist. Click right to open a context menu. Drag&Drop to reorder tracks.

### Progress Bar
Click on the time indicators next to the progress bar to add loop marks.

### Main Album Cover
The main cover acts as an additional window handle.

# Settings
### Profiles
The 'music lib' is only used to load covers. Covers have to be in the same sub directory of the corresponding track. Covers that match this regex `^\.?(album|cover|folder|front).*\.(gif|jpeg|jpg|png)$` get recognized per default.

### Reset
If you want to reset the settings to default run: `gsettings reset-recursively de.wagnermartin.Plattenalbum`

