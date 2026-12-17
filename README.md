# Satellite Signal Demodulation

Recovers three songs from a single noisy recording in which each one is modulated onto a different carrier frequency, simulating a phone receiving several satellite downlinks at once. Written in MATLAB for ECE 313 at The University of Texas at Austin (Fall 2026).

## How it works

1. **Nulling filters:** cascaded FIR filters remove the two unwanted signals.
2. **Demodulation:** multiplying by the carrier shifts the remaining song back to baseband.
3. **Lowpass filter:** removes the high-frequency copies left by demodulation.

| Signal | Carrier | Nulls used | Recovered piece |
| --- | --- | --- | --- |
| Song 1 | 7,630 Hz | 2 | Joplin, *The Entertainer* |
| Song 2 | 15,000 Hz | 6 | Chopin, *Nocturne Op. 9 No. 2* |
| Song 3 | 19,911 Hz | 6 | Tchaikovsky, *Swan Lake* |

## Files

```
src/     demodulate_satellite_signals.m (main script) and plotting helpers
audio/   received signal, with the three recovered songs in recovered/
docs/    report.pdf and the published MATLAB output
```

## Running it

Requires MATLAB with the Signal Processing Toolbox. Set `src/` as the current folder, then run:

```matlab
demodulate_satellite_signals
```

The script plays audio, opens the analysis plots, and rewrites the files in `audio/recovered/`.

## Credits

By Mayank Konduri, Luka Vukmirica, and Devansh Joshi. The assignment, starter code, and received signal were provided by Dr. Brian Evans and Alice Liu.
