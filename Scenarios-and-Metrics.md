# Scenarios and Metrics

VOLT runs multiple predefined scenarios to compare ideal behavior with non-ideal effects.

## Main Metrics

- **MSE**: mean-squared error between reconstructed output and reference current
- **Max absolute error**: largest absolute current error per scenario
- **Measured SNR (dB)**: `mean(I_ref^2) / MSE`
- **ADC theory SQNR (dB)**: idealized quantization baseline

## Scenario Groups

- **A**: ideal baseline
- **B**: low ADC resolution
- **C**: thermal noise
- **D**: read disturb accumulation
- **E**: combined low ADC + noise + disturb
- **F**: two-layer flow (layer output re-quantized into next layer DAC input)
- **G/H**: analog activation variants
- **I**: write endurance impact

## Output Files

- `results.csv`: per-scenario metrics
- `benchmark.csv`: throughput sweep data from benchmark mode
# Scenarios and Metrics

VOLT runs multiple predefined scenarios to compare ideal behavior with non-ideal effects.

## Main Metrics

- **MSE**: mean-squared error between reconstructed output and reference current
- **Max absolute error**: largest absolute current error per scenario
- **Measured SNR (dB)**: `mean(I_ref^2) / MSE`
- **ADC theory SQNR (dB)**: idealized quantization baseline

## Scenario Groups

- **A**: ideal baseline
- **B**: low ADC resolution
- **C**: thermal noise
- **D**: read disturb accumulation
- **E**: combined low ADC + noise + disturb
- **F**: two-layer flow (layer output re-quantized into next layer DAC input)
- **G/H**: analog activation variants
- **I**: write endurance impact

## Output Files

- `results.csv`: per-scenario metrics
- `benchmark.csv`: throughput sweep data from benchmark mode
