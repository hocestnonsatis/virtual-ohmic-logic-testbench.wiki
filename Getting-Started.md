# Getting Started

## Build

```bash
cmake -S . -B build
cmake --build build
```

## Run the default scenario suite

```bash
cd build && ./volt
```

This writes `results.csv` in the working directory.

## Run benchmark mode

```bash
cd build && ./volt --benchmark
```

This writes `benchmark.csv`.

## Run with custom weights and inputs

```bash
cd build && ./volt --weights ../your_weights.csv --inputs ../your_inputs.csv
```

- `--weights` accepts N x M CSV values in `[-1, 1]`
- `--inputs` must contain exactly N values in `[0, 1]`

## Optional physics override

```bash
cd build && ./volt --config ../volt.example.json
```

Use this to tune parameters such as `I_min`, `I_range`, `G_max`, and noise settings.
# Getting Started

## Build

```bash
cmake -S . -B build
cmake --build build
```

## Run the default scenario suite

```bash
cd build && ./volt
```

This writes `results.csv` in the working directory.

## Run benchmark mode

```bash
cd build && ./volt --benchmark
```

This writes `benchmark.csv`.

## Run with custom weights and inputs

```bash
cd build && ./volt --weights ../your_weights.csv --inputs ../your_inputs.csv
```

- `--weights` accepts N x M CSV values in `[-1, 1]`
- `--inputs` must contain exactly N values in `[0, 1]`

## Optional physics override

```bash
cd build && ./volt --config ../volt.example.json
```

Use this to tune parameters such as `I_min`, `I_range`, `G_max`, and noise settings.
