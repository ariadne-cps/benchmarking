# Ariadne Benchmarking

[![macOS Status](https://github.com/ariadne-cps/benchmarking/actions/workflows/macos.yml/badge.svg)](https://github.com/ariadne-cps/benchmarking/actions/workflows/macos.yml)
[![Ubuntu Status](https://github.com/ariadne-cps/benchmarking/actions/workflows/ubuntu.yml/badge.svg)](https://github.com/ariadne-cps/benchmarking/actions/workflows/ubuntu.yml)
[![Windows Status](https://github.com/ariadne-cps/benchmarking/actions/workflows/win.yml/badge.svg)](https://github.com/ariadne-cps/benchmarking/actions/workflows/win.yml)
[![Sanitizers Status](https://github.com/ariadne-cps/benchmarking/actions/workflows/sanitizers.yml/badge.svg)](https://github.com/ariadne-cps/benchmarking/actions/workflows/sanitizers.yml)
[![Coverage Status](https://github.com/ariadne-cps/benchmarking/actions/workflows/coverage.yml/badge.svg)](https://github.com/ariadne-cps/benchmarking/actions/workflows/coverage.yml)
[![codecov](https://codecov.io/gh/ariadne-cps/benchmarking/branch/main/graph/badge.svg)](https://codecov.io/gh/ariadne-cps/benchmarking)

Ariadne Benchmarking provides reusable C++20 facilities for measuring,
comparing and reporting performance experiments. The code being measured
remains in its owning repository. See the
[Ariadne dependency structure](https://github.com/ariadne-cps/ariadne/blob/main/doc/structure.md).

## Features

- Explicit preparation, timed operation and verification boundaries, with configurable warm-ups.
- Finite timing samples and descriptive statistics, including median, median absolute deviation, nearest-rank p95 and sample variance.
- Bounded calibration from caller-supplied pilot measurements without invoking or mutating the measured operation.
- Typed parameter axes and lazy Cartesian-product configurations.
- Type-safe N-way comparisons, paired speedups and slowdown aggregates.
- Configurable reports and dynamic-width tables with descriptive and numeric columns.
- Logging-backed progress and command-line configuration.
- Compiler optimization barriers that keep measured results observable without printing inside timed loops.

## Dependencies

- A C++20 compiler, CMake and Git are required.
- [Ariadne Logging](https://github.com/ariadne-cps/logging) is the direct production dependency and provides Utility transitively.
- [Ariadne Build](https://github.com/ariadne-cps/build) provides the shared CMake infrastructure; CMake initializes the pinned submodules.
- [Ariadne Testing](https://github.com/ariadne-cps/testing) is used only by standalone tests and is not linked into production targets.
- Doxygen is optional for API documentation; Python 3, BibTeX and Perl are required for citations.

## Build

```bash
git clone https://github.com/ariadne-cps/benchmarking.git
cd benchmarking
cmake -S . -B build-release -DCMAKE_BUILD_TYPE=Release
cmake --build build-release --parallel --target ariadne-benchmarking
cmake --install build-release --prefix install
```

CMake initializes the required Build, Logging and Testing submodules; recursive
submodule cloning is unnecessary.

## Tests

```bash
cmake -S . -B build-debug -DCMAKE_BUILD_TYPE=Debug -DWARNINGS_AS_ERRORS=ON
cmake --build build-debug --parallel --target tests
ctest --test-dir build-debug --output-on-failure
```

The standalone test runner accepts `--concise --logtonull` to keep test
summaries concise while discarding Logger output without suppressing enabled
logging expressions.

## API documentation

Generate hierarchical HTML and XML documentation, including the aggregated
module bibliography, with:

```bash
cmake -S . -B build-docs -DDOXYFILE_LATEX=OFF
cmake --build build-docs --target doc-html
```

See the [development guide](doc/development.md) for consumer integration,
test-runner details, comparison reports and table examples.

## Scientific methods and attribution

The statistical methods used for benchmark summaries and comparisons are
attributed at their implementation sites. The implementation documents its
specific conventions (including the unscaled MAD and nearest-rank p95) rather
than implying that all statistical packages use identical definitions.

## Contribution guidelines

If you would like to contribute to Ariadne Benchmarking, please contact the developer:

- Luca Geretti <luca.geretti@univr.it>
