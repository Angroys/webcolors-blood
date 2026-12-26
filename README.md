# webcolors-blood: a port of the Python library webcolors in Blood

webcolors-blood is an independent port of part of the Python library [webcolors](https://github.com/ubernostrum/webcolors) 25.10.0 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: colour names and values for the web. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/graphics.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`name_to_hex`, `name_to_rgb`, `hex_to_name`, `hex_to_rgb`, `rgb_to_name`, `rgb_to_hex`, `normalize_hex`, `html5_parse_simple_color` and `html5_parse_legacy_color`

**Limits:** The functions with percentages are not offered. **Most single lookups are slower**, because the call from Python into Blood costs more than the lookup. The gain is in `html5_parse_legacy_color` and in `names_to_rgb`, a function for whole lists that the original does not have.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/webcolors-blood.git
cd webcolors-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("webcolors")
```

## Tests

4 tests in Blood, and 2213 cases with the same result as the original.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Look up 1,000 names, one call each | 1.87 | 1.67 | 1.1 times faster |
| Find the names of 1,000 values, one call each | 0.919 | 2.75 | 3.0 times slower |
| Parse 300 old HTML colours | 1.24 | 0.503 | 2.5 times faster |
| Look up 1,000 names, in one call with Blood | 1.75 | 0.485 | 3.6 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can webcolors-blood replace the Python library webcolors?

Only for the part it covers: `name_to_hex`, `name_to_rgb`, `hex_to_name`, `hex_to_rgb`, `rgb_to_name`, `rgb_to_hex`, `normalize_hex`, `html5_parse_simple_color` and `html5_parse_legacy_color`. The functions with percentages are not offered. **Most single lookups are slower**, because the call from Python into Blood costs more than the lookup. The gain is in `html5_parse_legacy_color` and in `names_to_rgb`, a function for whole lists that the original does not have. For input it does not cover it stops with an error. You build it yourself, and importing webcolors still loads the original.

### Is webcolors-blood faster than webcolors?

In the main task (Look up 1,000 names, one call each) this project measured 1.87 ms for the original and 1.67 ms for the Blood version, which is 1.1 times faster. 1 of the 4 measured tasks was slower.

### Does webcolors-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under BSD-3-Clause, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
