Mpdevil is created to be easy to use with as little mouse clicks as possible.

# Main Window
### Back Button
Resets the 'Genre', 'Artist' and 'Album' list to show the album of the currently playing title.

### Search
Enter a search request and find matches from any tag in the library. 
Click left on a song to append it after the currently playing song and clear the playlist from all other songs.
Click middle to append the song at the end of the playlist. Click right to show metadata.
Double left click to clear the entire playlist and only play the selected song. The 'Append' button adds all results to the playlist. The 'Play' button clears the playlist and plays the displayed results.
(If 'Play selected albums and titles immediately' is enabled left click will become an alias to double click)

### Genre Filter
Select any other than 'all genres' to show only artists and albums matching the specified genre.

### Artist List
Just start typing to open an interactive search. Artist names that begin with the search string will be selected.

### Album List
Click on an album to reveal more detail in the Album View.

### Album View
This list behaves exactly as a list of results in the search window (mouse clicks, key presses and buttons).

### Playlist
Click left to play a song immediately. Click middle to remove a song from the playlist. Click right to show metadata. Drag&Drop to reorder tracks. If MPD is in single mode mpdevil wont scroll the playlist automatically.

### Progress Bar
Click on the time indicators next to the progress bar to jump backward/forward 10sec. A left click moves the slider closer to the clicked indicator. A right click moves the slider away from the clicked indicator. Click right on any time indicator to add loop marks.

### Mode Switchers
Right click on the single mode button toggles single mode oneshot.

### Main Album Cover
The main cover acts as an additional window handle.

### Lyrics Window
Use ctrl++/ctrl+- or ctrl plus mouse wheel to zoom the text. To restore to default size press ctrl+0. This is inspired by the zoom in Firefox.

# Mini Player
In mini player mode mpdevil will only show basic playback controls and the cover of the current track.

# Settings
### Profiles
The 'music lib' is only used to load covers. Covers have to be in the same sub directory of the corresponding track. Covers that match this regex `^\.?(album|cover|folder|front).*\.(gif|jpeg|jpg|png)$` get recognized per default.

### Reset
If you want to reset mpdevil's settings to default run: `gsettings reset-recursively org.mpdevil.mpdevil`

