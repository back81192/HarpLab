# HarpLab

**[Practice online](https://back81192.github.io/HarpLab/)** · [Classic offline v1.0](https://github.com/back81192/HarpLab/releases/download/v1.0/HarpLab_Offline_v1.0.html) · [Releases](https://github.com/back81192/HarpLab/releases) · [简体中文](README.md) · [GPL-2.0-only](LICENSE)

HarpLab is a practice tool for **10-hole Richter-tuned diatonic harmonicas**. Play a reference note, check your pitch against it, and practice with a metronome. Use it online or download a single HTML file with all the audio samples for offline practice.

![HarpLab in English with a tuner, pitch history, interactive note map and metronome](docs/harplab-en.png)

Choose **Style** at the top right to switch between seven finishes. Try Alloy, Glacier, Titanium or Cassette for a hardware feel, or choose Studio, Vintage Blues or Classic. On phones, tap the palette icon at the top. The metronome keeps playing and your browser remembers your choice.

## Try a first exercise

1. [Open HarpLab online](https://back81192.github.io/HarpLab/). No installation is required. To use all seven styles offline, [download the latest ZIP](https://github.com/back81192/HarpLab/archive/refs/heads/main.zip), extract it and open `index.html` in your browser.
2. Select your harp key and position. On a C harp in first position, hold **4 blow** to hear C5. Release it, then play the note on your harp.
3. Select **Enable mic** and allow microphone access. Aim for the center of the meter and check the last seven seconds of pitch history. The tuner highlights every position matching the pitch it hears.
4. Set the metronome to 80 BPM in 4/4. Alternate blowing and drawing on hole 4, one note per beat. For a visual pulse alone, turn the click volume down to 0%.

## Controls

| Feature | How it works |
| --- | --- |
| Note map | Blow notes sit above the numbered holes and draw notes below. The outer rows show bends, overblows (OB) and overdraws (OD). Choose note names, numbered notation or both. |
| Playback | Tap for a short note or hold to sustain. With a note focused, hold Space or Enter. Press Esc to silence reference notes. |
| Keys and positions | Choose from 25 keys and registers and 12 positions. Changing position moves the tonic for numbered notation while preserving each hole’s pitch. |
| Tuner | Reference pitch is A4 = 440 Hz. Set tolerance from ±10 to ±50 cents. Detection pauses during reference playback to reduce feedback. |
| Metronome | Choose 30–220 BPM in 2/4, 3/4, 4/4 or 6/8. Use single beats, duples, triplets or swing. In 6/8 each pulse is an eighth note. |
| Language | Open the globe menu next to **Key & position** to follow the browser language or choose Simplified Chinese or English. On small screens, open **Settings** first. |

Audio is processed locally. HarpLab does not upload microphone audio. Preferences are saved in browser storage when available.

## Microphone access

If your browser restricts microphone access for local files, [open HarpLab online](https://back81192.github.io/HarpLab/) and allow microphone access. To run it locally, run this command from the repository directory and open [HarpLab locally](http://127.0.0.1:8000/).

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Reference notes and the metronome work without a microphone. For best tuning results, play one note at a time and use headphones if the microphone picks up the click.

## Source and license

[The single-page source](index.html) contains the HTML, CSS, JavaScript, translations and audio samples. Edit the file and reload the page. No build step is required.

Released under [GNU GPL version 2 only](LICENSE). See [audio credits and source material](docs/AUDIO.md) for the embedded TimGM6mb samples.
