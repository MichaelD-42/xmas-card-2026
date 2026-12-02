# Sounds used by the card

## `musyngkite/`

Instrument samples from the **Musyng Kite** soundfont, as pre-rendered by
[midi-js-soundfonts](https://github.com/gleitz/midi-js-soundfonts) (Benjamin Gleitzman),
generated there from `Musyng Kite.sfpack` (<http://www.synthfont.com/SoundFonts/Musyng.sfpack>).

License: [Creative Commons Attribution-ShareAlike 3.0](https://creativecommons.org/licenses/by-sa/3.0/).

Changes made for this card: each file keeps only every second note in the range the card plays
(`make-sounds.mjs` lists the ranges). These cut-down files are released under the same license,
CC BY-SA 3.0.

## `casio-rz1/`

Kick, snare, closed hi-hat and crash from the Casio RZ-1 set in
[smpldsnds/drum-machines](https://github.com/smpldsnds/drum-machines), which describes itself as
"A collection of public domain samples of different drum machines". Copied unchanged.

## `../smplr.mjs`

[smplr](https://github.com/danigb/smplr) 1.3.0 by danigb, the sample player. MIT license, as stated in
its `package.json` and README. Copied unchanged from the npm package (`dist/index.mjs`).
