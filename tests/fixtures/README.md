# Decoder regression fixture

`tone.mp3` is a generated 1-second 440 Hz sine wave, stereo 44.1 kHz, 128 kbps MP3, with the bit reservoir disabled. It contains no user music or recorded performance.

Generated with the bundled FFmpeg:

```powershell
ffmpeg -f lavfi -i sine=frequency=440:duration=1 -ar 44100 -ac 2 -c:a libmp3lame -b:a 128k -reservoir 0 -write_xing 0 -id3v2_version 0 -write_id3v1 0 tone.mp3
```

The decoder tests mutate a later frame to an incompatible MPEG layer while retaining frame length. A single damaged frame must not discard the rest of the stream; a long run of damaged frames must still produce an error. Mutations are made in temporary files, leaving this fixture unchanged.
