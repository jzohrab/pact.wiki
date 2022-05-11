# Starting

Start it from the command line:

In top-level dir, after installing all dependencies:

```
python3 -m venv .venv
source .venv/bin/activate

python main.py

deactivate
```

or (tested on Mac):

```
./pact.sh
```

# Using

Open an mp3 file and a .txt translation file, and start making bookmarks.

TODO: create a YouTube video or similar to demonstrate usage.

## Transcriptions

pact does a first-pass transcription of clips using
[Vosk](https://github.com/alphacep/vosk-api/tree/master/python).  It's
surprisingly good!  Well, sometimes it's hilariously bad, but hey,
that's software.

If a transcription file has been set with `Menu > File > Open
transcription`, pact tries to find the best match for the first pass.
If it does, it updates the transcription to include any sentence
beginnings and endings.

For example, if the first pass returned "tengo un perro y un gato",
and the transcription file contained "Un hombre me dijo, 'Tengo un
perro, y un gato,' pero no entiendo porque me lo dijo.", the
transcription would be:

```
[Un hombre me dijo,] 'Tengo un perro, y un gato,' [pero no entiendo porque me lo dijo.]
```

If pact couldn't find a good match, the transcription is left as-is,
and the text box turns yellow.  You might want to try to find your
sentence in the transcription manually.

## Saving

`Menu > File > Save session` saves the currently loaded files (mp3 and
transcription) and any defined bookmarks to disk.  Then later, you can
reload that session with `Menu > File > Open session` and continue.

This is useful when you're working with longer podcasts etc.

The session file (`.pact`) is just json, so if needed you can open the
file in an editor and update it, e.g. if the mp3 or transcription
files have moved or been renamed.

## GUI Hotkeys

### Main window

* `<Command-p>`: Play/pause

* `<Right>`: Advance slider 100 ms
* `<Left>`: Move slider back 100 ms
* `<Command-Right>`: Advance slider 1000 ms
* `<Command-Left>`: Move slider back 1000 ms

* `<m>`: Add bookmark
* `<u>`: Update selected bookmark to slider position
* `<d>`: Delete selected bookmark
* `<Up>`: Select previous bookmark
* `<Down>`: Select next bookmark

* `<Return>`: Popup clip window for selected bookmark

### Clip editor popup

* `<Command-p>`: Play/pause full clip
* `<Command-r>`: Reset the slider to 0

* `<Right>`: Advance slider 100 ms
* `<Left>`: Move slider back 100 ms
* `<Command-Right>`: Advance slider 1000 ms
* `<Command-Left>`: Move slider back 1000 ms

* `<Command-s>`: Set the clip start
* `<Command-e>`: Set the clip end
* `<Command-Shift-s>`: Move slider to clip start
* `<Command-Shift-e>`: Move slider to clip end

* `<Command-l>`: Play clip between start and end
* `<Command-t>`: Transcribe clip

* `<Command-u>`: Lookup selected word using lookup plugin
* `<Command-x>`: Export clip and transcription to Anki
* `<Command-k>`: OK.  Close (and save) clip

