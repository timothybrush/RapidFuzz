<h1 align="center">
<img src="https://raw.githubusercontent.com/rapidfuzz/RapidFuzz/main/docs/img/Logo.svg?sanitize=true#gh-light-mode-only" alt="RapidFuzz" width="400">
<img src="https://raw.githubusercontent.com/rapidfuzz/RapidFuzz/main/docs/img/LogoDark.svg?sanitize=true#gh-dark-mode-only" alt="RapidFuzz" width="400">
</h1>
<h4 align="center">Fuzzy string matching and edit distances at C++ speed</h4>

<p align="center">
  <a href="https://github.com/rapidfuzz/RapidFuzz/actions">
    <img src="https://github.com/rapidfuzz/RapidFuzz/workflows/Test%20Build/badge.svg"
         alt="Continuous Integration">
  </a>
  <a href="https://pypi.org/project/rapidfuzz/">
    <img src="https://img.shields.io/pypi/v/rapidfuzz"
         alt="PyPI package version">
  </a>
  <a href="https://www.python.org">
    <img src="https://img.shields.io/pypi/pyversions/rapidfuzz"
         alt="Python versions">
  </a><br/>
  <a href="https://rapidfuzz.github.io/RapidFuzz">
    <img src="https://img.shields.io/badge/-documentation-blue"
         alt="Documentation">
  </a>
  <a href="https://github.com/sponsors/maxbachmann">
    <img src="https://img.shields.io/badge/sponsor-%E2%99%A5-ea4aaa?logo=github-sponsors"
         alt="Sponsor">
  </a>
</p>

<p align="center">
  <a href="#why-rapidfuzz">Why RapidFuzz</a> •
  <a href="#installation">Installation</a> •
  <a href="#benchmark">Benchmark</a> •
  <a href="https://rapidfuzz.github.io/RapidFuzz">Documentation</a>
</p>

---

## Why RapidFuzz

RapidFuzz is a Python library for comparing strings and finding the closest matches in large collections of choices.

- **Many metrics:** Levenshtein, Damerau-Levenshtein, OSA, Indel, LCSseq, Hamming, Jaro and Jaro-Winkler in `rapidfuzz.distance`, plus fuzzy ratios such as `ratio`, `partial_ratio` and `token_set_ratio` in `rapidfuzz.fuzz`.
- **Edit operations:** besides scores, edit operations (editops / opcodes) can be extracted to see exactly how two strings differ.
- **Built for batches:** `rapidfuzz.process` (`extract`, `extractOne`, `cdist`, ...) compares one string, or many, against whole lists of choices, with optional multithreading.
- **Fast:** the core is written in C++ and uses algorithmic optimizations and SIMD to make string matching as fast as possible.

## Installation

```bash
pip install rapidfuzz
```

or with conda:

```bash
conda install -c conda-forge rapidfuzz
```

Python 3.11 or later is required. Pre-built wheels are available for the common platforms. Installing from source requires a C++17 capable compiler:

```bash
git clone --recursive https://github.com/rapidfuzz/rapidfuzz.git
cd rapidfuzz
pip install .
```

## Quickstart

### Find the best matches in a list

```python
>>> from rapidfuzz import process, fuzz, utils
>>> choices = ["Atlanta Falcons", "New York Jets", "New York Giants", "Dallas Cowboys"]
>>> process.extractOne("cowboys", choices, scorer=fuzz.WRatio, processor=utils.default_process)
('Dallas Cowboys', 90.0, 3)
>>> process.extract("new york jets", choices, scorer=fuzz.WRatio, limit=2, processor=utils.default_process)
[('New York Jets', 100.0, 1), ('New York Giants', 78.57142857142857, 2)]
```

Each result is a tuple of `(choice, score, index)`.

### Compare two strings

```python
>>> from rapidfuzz import fuzz
>>> from rapidfuzz.distance import Levenshtein
>>> fuzz.ratio("this is a test", "this is a test!")
96.55172413793103
>>> Levenshtein.distance("kitten", "sitting")
3
```

### Preprocessing

Strings are compared as they are. Differences in case or punctuation change the score. Pass `processor=utils.default_process` to lower-case strings and strip non-alphanumeric characters before comparing. Use `utils.default_process_with_marks` instead for scripts where Unicode marks (e.g. vowel signs) are part of the word and must be kept:

```python
>>> fuzz.WRatio("this is a word", "THIS IS A WORD")
21.42857142857143
>>> fuzz.WRatio("this is a word", "THIS IS A WORD", processor=utils.default_process)
100.0
```

### Where to go next

| Module | Contents |
| --- | --- |
| [`rapidfuzz.fuzz`](https://rapidfuzz.github.io/RapidFuzz/Usage/fuzz.html) | Fuzzy ratios (`ratio`, `partial_ratio`, `token_sort_ratio`, `WRatio`, ...) |
| [`rapidfuzz.distance`](https://rapidfuzz.github.io/RapidFuzz/Usage/distance/index.html) | Edit distances, similarities and edit operations |
| [`rapidfuzz.process`](https://rapidfuzz.github.io/RapidFuzz/Usage/process.html) | Matching against lists of choices, `cdist` and `cpdist` |
| [`rapidfuzz.utils`](https://rapidfuzz.github.io/RapidFuzz/Usage/utils.html) | String preprocessing |


## Benchmark

The following benchmark gives a quick performance comparison between RapidFuzz and FuzzyWuzzy.
More detailed benchmarks for the string metrics can be found in the [documentation](https://rapidfuzz.github.io/RapidFuzz). For this simple comparison I generated a list of 10.000 strings with length 10, that is compared to a sample of 100 elements from this list:
```python
words = [
    "".join(random.choice(string.ascii_letters + string.digits) for _ in range(10))
    for _ in range(10_000)
]
samples = words[:: len(words) // 100]
```

The first benchmark compares the performance of the scorers in FuzzyWuzzy and RapidFuzz when they are used directly
from Python in the following way:
```python3
for sample in samples:
    for word in words:
        scorer(sample, word)
```
The following graph shows how many elements are processed per second with each of the scorers. There are big performance differences between the different scorers. However each of the scorers is faster in RapidFuzz

<img src="https://raw.githubusercontent.com/rapidfuzz/RapidFuzz/main/docs/img/scorer.svg?sanitize=true" alt="Benchmark Scorer">

The second benchmark compares the performance when the scorers are used in combination with cdist in the following
way:
```python3
cdist(samples, words, scorer=scorer)
```
The following graph shows how many elements are processed per second with each of the scorers. In RapidFuzz the usage of scorers through processors like `cdist` is a lot faster than directly using it. That's why they should be used whenever possible.

<img src="https://raw.githubusercontent.com/rapidfuzz/RapidFuzz/main/docs/img/cdist.svg?sanitize=true" alt="Benchmark cdist">

## Support the project

RapidFuzz is maintained in spare time. If it saves you time or runs in your production systems, sponsoring helps pay for bug fixes, reviews, releases and new features.

- [GitHub Sponsors](https://github.com/sponsors/maxbachmann) (monthly or one-time)
- [PayPal](https://www.paypal.com/donate/?hosted_button_id=VGWQBBD5CTWJU)

Companies that depend on RapidFuzz are especially welcome to sponsor.
