# Smoothing
Both `--analyze` and `--csv2wav` can be used with the `--smoothing` argument. Smoothing reduces high-frequency oscillations in the waveforms, which visually look like fast ripples or jaggedness.

Example:
```Bash
python3 lamp.py --csv2wav=simulation1/simlog1.csv --smoothing=hanning,11
```

Example:
```Bash
python3 lamp.py --csv2wav=oct_13_2019/lamp_data_0.dat --smoothing=hanning,51
```

The first smoothing argument is the type of [window function](https://en.wikipedia.org/wiki/Window_function) to use. `hanning` should be fine to use by default. The second argument is the length of the window, which is basically the number of samples that you average over when recomputing each point.