# jenkspy-blood: a port of the Python library jenkspy in Blood

jenkspy-blood is an independent port of part of the Python library [jenkspy](https://github.com/mthh/jenkspy) 0.4.1 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: natural breaks, for example to colour a map. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/algorithms.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`jenks_breaks`

**Limits:** No `JenksNaturalBreaks` class. Returns Python numbers instead of NumPy ones. The original is written in C.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/jenkspy-blood.git
cd jenkspy-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("jenkspy")
```

## Tests

3 tests in Blood, and 172 cases with the same result as the original.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| 1,000 values, 6 classes | 4.1 | 4.51 | about the same |
| 1,000 values, 20 classes | 12.5 | 10.3 | 1.2 times faster |
| 20 values, 4 classes | 0.0202 | 0.00688 | 2.9 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

The original jenkspy already uses compiled code, and that is what the port was compared with.

## Questions

### Can jenkspy-blood replace the Python library jenkspy?

Only for the part it covers: `jenks_breaks`. No `JenksNaturalBreaks` class. Returns Python numbers instead of NumPy ones. The original is written in C. For input it does not cover it stops with an error. You build it yourself, and importing jenkspy still loads the original.

### Is jenkspy-blood faster than jenkspy?

In the main task (1,000 values, 6 classes) this project measured 4.1 ms for the original and 4.51 ms for the Blood version, which is about the same. No measured task was slower.

### Does jenkspy-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
