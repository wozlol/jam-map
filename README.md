# Jam Map

![Jam Map](photo.jpg)

Jam Map shows the MIDI notes being played on a touchscreen, as a keyboard layout and as guitar tab. MIDI goes in, gets split, and one output gets remapped the peculiar way the Korg Volca Sample needs. Anyone can find new guitar licks by tumbling through the green spots on screen, so no one has to fully learn the song to join in.

The case is a clear Sony action cam box, with plastic animals as mounting hardware.

The Jam Map code later ended up in Patchling, the [FoxWizard](https://woz.lol/foxwizard/) editor.

## Hardware

Arduino Uno with a MIDI shield and a 480x320 LCD shield.

## Code

- [`JamMap/JamMap.ino`](JamMap/JamMap.ino)

## Credits

Based on Volca Sample Synth by Mauricio Maisterrena (2015), with its note-to-pitch remap for the Korg Volca Sample. His copyright notice is kept in the sketch.

## Write-Up

Photos, video and the full story are on [woz.lol](https://woz.lol/jam-map/).

## License

MIT, see [LICENSE](LICENSE).
