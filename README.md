# LiveChord
**A Max for Live chord sheet display for musicians playing with backing tracks**

I built LiveChord so I could change songs onstage without reaching for a chart or scrolling through a PDF. One device on the Main track in Ableton Live 12 keeps the whole song visible in a floating window.

![LiveChord showing the Weightless chord sheet beside the backing track in Ableton Live Arrangement View](LiveChord-Ableton.png)

*LiveChord in Ableton Live. The floating window shows the song sections, chords, performance notes, tempo and capo position.*

## From backing track to chord sheet

- **One track per song.** Select the backing track and LiveChord opens its prepared chart, even while playback is stopped.
- **One track for the set.** In Automatic mode, name each Arrangement clip after its song. Playing, seeking or looping changes the chart when the playhead enters a different song.
- **Manual selection.** Use Setup to pin a chart to a track when the track name and song title differ.

LiveChord reads track and clip names and the playhead position. The musician supplies the chords in advance. The device works offline and leaves the audio signal untouched.

## Example chart

For a clip named **After the Rain, 96 BPM**, the title matcher ignores the tempo suffix. The chart below shows the sounding key of D and the guitar shapes to play with a capo at the second fret.

![Illustrative LiveChord chart for After the Rain, showing four sections, tempo, capo and performance cues](LiveChord-demo.png)

*Illustrative layout using an original demo progression. This example is separate from the session shown above.*

## How it works

| Component | Role |
| --- | --- |
| Max for Live and Live API | Read the selected track, Arrangement clip boundaries and playback position. |
| JavaScript | Match titles to the local catalog, handle punctuation and tempo suffixes, and apply manual mappings. |
| HTML and CSS in Max’s embedded browser | Scale the whole sheet to the window so the player can see upcoming sections without scrolling. |

I tested the matching and display logic against a 24-song setup. All 97 automated checks passed for build 0.2.25, including simulated Live API events, chart selection, display rendering and packaging. These checks run outside Ableton Live.

This repository documents the project. The device, source code, backing tracks and full chart library remain private.
