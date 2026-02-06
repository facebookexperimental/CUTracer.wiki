CUTracer is configured by environment variables.

## Core Configuration

- `CUTRACER_INSTRUMENT`: comma-separated instrumentation types to enable
  - `opcode_only` (lightest)
  - `reg_trace`
  - `mem_trace`
  - `random_delay`

- `CUTRACER_ANALYSIS`: comma-separated analysis types to enable
  - `proton_instr_histogram` (auto-enables `opcode_only` if not set)
  - `deadlock_detection` (auto-enables `reg_trace`)
  - `random_delay` (requires `CUTRACER_DELAY_NS` to be set)

- `KERNEL_FILTERS`: comma-separated substrings to match kernel names (mangled or unmangled)
  - Example: `KERNEL_FILTERS=add,_Z2_gemm,reduce`

- `INSTR_BEGIN`, `INSTR_END`: static instruction index interval gate during instrumentation
  - Example: `INSTR_BEGIN=0 INSTR_END=1000`

- `TOOL_VERBOSE`: verbosity of tool logs (0/1/2)

## Delay Injection Configuration (random_delay analysis)

These environment variables control the delay injection feature for data race detection:

| Variable | Description | Default |
|----------|-------------|---------|
| `CUTRACER_DELAY_NS` | Fixed delay value in nanoseconds for synchronization instructions | Required for `random_delay` |
| `CUTRACER_DELAY_DUMP_PATH` | Output path for delay config JSON file (dump mode) | Empty (disabled) |
| `CUTRACER_DELAY_LOAD_PATH` | Input path for delay config JSON file (replay mode) | Empty (disabled) |

**Important**: `CUTRACER_DELAY_DUMP_PATH` and `CUTRACER_DELAY_LOAD_PATH` are mutually exclusive. Use DUMP for recording instrumentation patterns, and LOAD for deterministic replay.


## Compression Configuration

- `CUTRACER_ZSTD_LEVEL`: Zstd compression level (1-22)
  - Lower values (1-3): Faster compression, slightly larger output
  - Higher values (19-22): Maximum compression, slower but smallest output
  - Default: 22 (maximum compression)

## Other Environment Considerations

- `CUDA_MANAGED_FORCE_DEVICE_ALLOC=1` is set by the tool to simplify channel memory handling.
- CUDA/NVBit/driver versions must be compatible with your GPU.

## Notes 📝

- When `proton_instr_histogram` is enabled, `opcode_only` is forced internally to minimize overhead and ensure required data is available.
- When `deadlock_detection` is enabled, `reg_trace` is forced internally because loop detection relies on PC and opcode correlation per warp.
- When `random_delay` is enabled, the tool will error out if `CUTRACER_DELAY_NS` is not set or is invalid.
- `KERNEL_FILTERS` uses substring matching against both unmangled and mangled names; any match enables instrumentation for that function and related device functions.


