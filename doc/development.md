# Ariadne Benchmarking development guide

This guide contains detailed directory, integration and reporting information
for maintainers and consumer repositories.

## Directory conventions

- `include/benchmarking/`: reusable benchmark tools.
- `tests/`: isolated, semantic tests of the tools.
- `tutorial/`: one buildable C++ tutorial with an ordinary benchmark followed by A/B.
- `ss/`: pinned Build, Logging, Testing submodules.
- There is deliberately **no `benchmarks/` directory** in this repository.

## Build and test

```sh
git clone --recurse-submodules https://github.com/ariadne-cps/benchmarking.git
cd benchmarking
cmake -S . -B build-debug -DCMAKE_BUILD_TYPE=Debug -DWARNINGS_AS_ERRORS=ON
cmake --build build-debug --parallel --target tests
ctest --test-dir build-debug --output-on-failure
```

The six test executables use Logging's dedicated test runner. CTest invokes
them with `--concise --logtonull`, keeping test summaries concise and
discarding Logger output without suppressing enabled logging expressions.
Direct execution without flags instead shows full test-case reports and
normal Logger diagnostics. These are independent options. The specialised
runner is confined to test code, and the Logging repository's own tests
retain visible Logger output.

## Integration in consumer repositories

With a pinned Benchmarking gitlink and the corresponding Build refactoring,
call `setup_standalone_project(...)` once in the root CMake project.
Build's standalone orchestration initializes Benchmarking independently of
Testing. Benchmarking creates the aggregate `benchmarks` target and registers
the consumer's own `benchmarks/CMakeLists.txt` when present.
Link `ariadne-benchmarking` **only** to dedicated benchmark executables,
along with the owning project's linked library. Do not add the Benchmarking
interface to the production module's `INTERFACE_LINK_LIBRARIES`.

The standalone test setup uses the shared
`setup_standalone_project` API; benchmark registration remains
opt-in and isolated from production targets.

## Contributions

Please open issues or pull requests in this repository for common benchmarking
facilities. Domain-specific benchmark cases and oracles remain in their
respective Ariadne repositories.


## Tabular output for comparisons

The generic table API supports FloatDP/FloatMP-style reports without
incorporating backend-specific ratio calculations:

~~~cpp
using namespace Ariadne::Benchmarking;
TableOptions options = TableOptions::ruled();
options.group_columns = {0u};
Table table({
    {"Backend"}, {"Operation"},
    {"Bits", 0u, TableAlignment::Right},
    {"Median (ns)", 0u, TableAlignment::Right}
}, options);
table.add_row({"floatdp", "add_nearest", "53", Table::number(12.345)});
table.add_row({"floatmp", "add_nearest", "53", Table::number(23.456)});
std::string text = table.str();
~~~

Each column width is the maximum length of its heading and every already
formatted displayed cell; no default fixed width is imposed. Clients can
choose left/right alignment, column separators, optional top/header/group/
bottom rules, and grouping by any number of descriptive columns. Explicit
minimum column widths are available when a fixed layout is desired.

The Report class uses the same engine. Its old two-descriptor add API remains
available, while set_dimension_columns, set_table_options, and add_row allow
multidimensional tables. Computations such as FloatMP/FloatDP slowdown,
geometric mean, weighted total-time slowdown, and worst case remain in the
owning benchmark, which can format them through the generic Table.

## Comparing implementations

`ComparisonBattery<ImplA,ImplB,...>` instantiates the same templated workload
for each concrete type and uses `Runner` to measure each registered operation.
Each configuration may provide its own inputs. `ComparisonResults` pairs
implementations using operation and configuration, rejects missing or duplicate
rows, and reports candidate/reference slowdown or its reciprocal speedup.

`ComparisonReports` supports any number of independently configured views:
raw timing statistics, paired comparisons and aggregate comparisons. Each view
chooses its own columns and order. Aggregation offers geometric mean slowdown,
total-time ratio and worst slowdown, either per configuration or over all
configurations. The second part of the same tutorial demonstrates only the simplest A/B
case; full N-way and configurable-report behavior is exercised by tests.

## Development checks

Configure a separate Debug build with coverage enabled:

```bash
cmake -S . -B build-coverage -DCMAKE_BUILD_TYPE=Debug -DCOVERAGE=ON
cmake --build build-coverage --parallel --target coverage
```

The Sanitizers workflow runs the repository's configured AddressSanitizer,
UndefinedBehaviorSanitizer and ThreadSanitizer checks. See the corresponding
GitHub Actions workflows for the platform-specific matrix.
