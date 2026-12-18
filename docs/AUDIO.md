# 音源与署名 / Audio credits

HarpLab 的口琴参考音使用 TimGM6mb.sf2 的 General MIDI Harmonica 音色（程序号 22），通过 FluidSynth 渲染后压缩成 MP3。采样内嵌于 [index.html](../index.html) 的 `harp-sample-data` 中，以 MIDI 音符编号为键。播放时，浏览器选取邻近采样并调整音高。

HarpLab uses the General MIDI Harmonica preset (program 22) from TimGM6mb.sf2. The notes were rendered with FluidSynth and encoded as MP3. The `harp-sample-data` JSON block in [index.html](../index.html) stores these samples as Base64 by MIDI note number. Web Audio transposes the nearest available sample for playback.

**TimGM6mb.sf2**

Copyright © 2004 Tim Brechbill

Copyright © 2010 David Bolton

[GNU General Public License version 2 only](../LICENSE)

- [Debian source package and original SoundFont archive](https://deb.debian.org/debian/pool/main/t/timgm6mb-soundfont/)
- [Original source archive, version 1.3](https://deb.debian.org/debian/pool/main/t/timgm6mb-soundfont/timgm6mb-soundfont_1.3.orig.tar.gz)
- [Copyright and licensing record](https://metadata.ftp-master.debian.org/changelogs/main/t/timgm6mb-soundfont/timgm6mb-soundfont_1.3-5_copyright)

SHA-256 of the original source archive `timgm6mb-soundfont_1.3.orig.tar.gz`

```text
af8f3a00e416dfb262bcaa904a1c84df04a51b72bbc1313aed012bc754bdf99b
```
