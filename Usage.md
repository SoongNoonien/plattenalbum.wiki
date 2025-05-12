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
Clicking on artists or albums takes you to that item in the browser. Songs behave like in the album view.

### Playlist
Click left to play a song immediately. Click middle to remove a song from the playlist. Click right to open a context menu. Drag&Drop to reorder tracks. A middle click on the currently playing song removes all songs but this song.

### Main Album Cover
The main cover acts as an additional window handle.

# Settings

If you want to reset all settings to default run: `gsettings reset-recursively de.wagnermartin.Plattenalbum`

