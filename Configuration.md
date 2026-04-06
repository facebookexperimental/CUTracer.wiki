CUTracer is configured entirely through environment variables. This page is the complete reference.

## Core Configuration

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `CUDA_INJECTION64_PATH` | path | — | Path to `lib/cutracer.so`. The CUDA driver uses this to load CUTracer |
| `CUTRACER_INSTRUMENT` | string (comma-separated) | `""` (none) | Instrumentation types to enable. See values below |
| `CUTRACER_ANALYSIS` | string (comma-separated) | `""` (none) | Analysis types to enable. See values below |
| `KERNEL_FILTERS` | string (comma-separated) | `""` (all kernels) | Kernel name substring filters (matched against both mangled and unmangled names). Example: `KERNEL_FILTERS=add,_Z2_gemm,reduce` |
| `INSTR_BEGIN` | uint32 | `0` | Start of the static instruction index interval for instrumentation |
| `INSTR_END` | uint32 | `UINT32_MAX` | End of the static instruction index interval for instrumentation |
| `TOOL_VERBOSE` | int | `0` | Tool log verbosity level (0 = quiet, 1 = verbose, 2 = more verbose) |

### `CUTRACER_INSTRUMENT` Values

| Value | Overhead | Description |
|-------|----------|-------------|
| `opcode_only` | Lightest 🪶 | Collects opcode ID, warp ID, PC, CTA IDs, kernel_launch_id. Used for instruction histograms |
| `reg_trace` | Medium 🔬 | Collects per-thread register values including uniform registers |
| `mem_addr_trace` | Heavy 🧠 | Collects 32-lane memory access addresses |
| `mem_value_trace` | Heaviest 💾 | Collects memory addresses + values (up to 128-bit per lane), plus memory space, load/store direction, and access width |
| `tma_trace` | Medium 📦 | TMA descriptor tracing for UTMALDG/UTMASTG/UTMAREDG instructions on Hopper/Blackwell GPUs |
| `random_delay` | Low 🔀 | Injects delays before synchronization instructions for data race detection |

> ⚠️ Enabling both `mem_addr_trace` and `mem_value_trace` triggers a warning. `mem_value_trace` already includes address information, so there is usually no need to enable both.

### `CUTRACER_ANALYSIS` Values

| Value | Auto-enables Instrumentation | Description |
|-------|------------------------------|-------------|
| `proton_instr_histogram` | `opcode_only` | Per-warp instruction histogram, segmented by clock regions |
| `deadlock_detection` | `reg_trace` | Kernel hang detection based on warp loop signatures |
| `random_delay` | `random_delay` instrumentation | Random delay injection on synchronization instructions. Requires `CUTRACER_DELAY_NS` |

When an analysis auto-enables an instrumentation type, you do **not** need to repeat it in `CUTRACER_INSTRUMENT`.

---

## Output Configuration

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `CUTRACER_TRACE_OUTPUT_DIR` | path | `""` (current working directory) | Output directory for trace files. Must already exist, be a directory (not a file), and be writable |
| `CUTRACER_TRACE_FORMAT` | string or int | `ndjson` (`2`) | Trace output format. Accepts string names (case-insensitive) or numeric values. See values below |
| `CUTRACER_ZSTD_LEVEL` | int | `9` | Zstd compression level (1–22). Only takes effect when format is `zstd` (`1`) |

> **Deprecated:** `TRACE_FORMAT_NDJSON` is still accepted as a fallback if `CUTRACER_TRACE_FORMAT` is not set, but it is deprecated and will print a deprecation notice. Use `CUTRACER_TRACE_FORMAT` instead.

### `CUTRACER_TRACE_FORMAT` Values

| String | Numeric | Format | Description |
|--------|---------|--------|-------------|
| `text` | `0` | Text | Plain-text format, human-readable |
| `zstd` | `1` | NDJSON + Zstd | Compressed NDJSON (`.ndjson.zst`) |
| `ndjson` | `2` | NDJSON | **Default**. Uncompressed NDJSON, useful for debugging |
| `clp` | `3` | CLP Archive | CLP archive format |

Unrecognized string names or out-of-range numeric values cause a fatal error.

### `CUTRACER_ZSTD_LEVEL` Range

- **1–3**: Faster compression, slightly larger output
- **19–22**: Maximum compression, slower but smallest output
- **Default: 9** (balanced compression speed and ratio)
- Invalid values (< 1 or > 22) fall back to `9` with a warning

---

## Instruction Category Filtering

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `CUTRACER_INSTR_CATEGORIES` | string (comma-separated) | `""` (no filter — all instructions instrumented) | Only instrument instructions belonging to the specified categories |

### Supported Categories

| Category | Matched SASS Instructions | Description |
|----------|---------------------------|-------------|
| `mma` | HGMMA, UTCHMMA, UTCIMMA, UTCQMMA, UTCOMMA | Matrix Multiply-Accumulate |
| `tma` | UTMALDG, UTMASTG, UTMAREDG | Tensor Memory Access |
| `sync` | WARPGROUP.DEPBAR | Synchronization |

- Case-insensitive
- Empty or unset means all instructions are instrumented (no filtering)
- Setting the variable with no valid category names prints a WARNING

**Example** — trace only MMA and TMA instructions:

```bash
CUTRACER_INSTR_CATEGORIES=mma,tma \
CUTRACER_INSTRUMENT=reg_trace \
CUDA_INJECTION64_PATH=./lib/cutracer.so \
python3 your_kernel.py
```

---

## Delay Injection Configuration (random_delay analysis)

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `CUTRACER_DELAY_NS` | uint64 | `0` | Delay value in nanoseconds. Must be positive (≤ UINT32_MAX) when `random_delay` analysis is enabled |
| `CUTRACER_DELAY_DUMP_PATH` | path | `""` (disabled) | Output path for delay config JSON (dump mode — records random delay pattern) |
| `CUTRACER_DELAY_LOAD_PATH` | path | `""` (disabled) | Input path for delay config JSON (replay mode — deterministically reproduces a recorded pattern) |

> ⚠️ `CUTRACER_DELAY_DUMP_PATH` and `CUTRACER_DELAY_LOAD_PATH` are **mutually exclusive**. Setting both causes a FATAL exit.

See [[Analyses#Data Race Detection (random_delay)]] for full usage details including dump/replay workflow.

---

## Debug Configuration

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `CUTRACER_DUMP_CUBIN` | int | auto | Set to `1` to dump cubin files for instrumented kernels, `0` to disable. When not set, **auto-enabled** whenever any instrumentation is active. The log indicates `enabled (auto)` vs `enabled` |

---

## Implicitly Set Variables

These are set automatically by CUTracer at startup. Users should **not** set them manually:

| Variable | Value | Description |
|----------|-------|-------------|
| `CUDA_MANAGED_FORCE_DEVICE_ALLOC` | `1` | Simplifies channel memory handling |

CUDA/NVBit/driver versions must be compatible with your GPU.

---

## Quick Reference (alphabetical)

| Variable | Section |
|----------|---------|
| `CUDA_INJECTION64_PATH` | Core |
| `CUDA_MANAGED_FORCE_DEVICE_ALLOC` | Implicit |
| `CUTRACER_ANALYSIS` | Core |
| `CUTRACER_DELAY_DUMP_PATH` | Delay Injection |
| `CUTRACER_DELAY_LOAD_PATH` | Delay Injection |
| `CUTRACER_DELAY_NS` | Delay Injection |
| `CUTRACER_DUMP_CUBIN` | Debug |
| `CUTRACER_INSTR_CATEGORIES` | Instruction Category Filtering |
| `CUTRACER_INSTRUMENT` | Core |
| `CUTRACER_TRACE_OUTPUT_DIR` | Output |
| `CUTRACER_ZSTD_LEVEL` | Output |
| `INSTR_BEGIN` | Core |
| `INSTR_END` | Core |
| `KERNEL_FILTERS` | Core |
| `TOOL_VERBOSE` | Core |
| `CUTRACER_TRACE_FORMAT` | Output |

---

## Notes 📝

- When `proton_instr_histogram` is enabled, `opcode_only` is forced internally to minimize overhead and ensure required data is available.
- When `deadlock_detection` is enabled, `reg_trace` is forced internally because loop detection relies on PC and opcode correlation per warp.
- When `random_delay` analysis is enabled, the tool will FATAL exit if `CUTRACER_DELAY_NS` is not set or is zero.
- `KERNEL_FILTERS` uses substring matching against both unmangled and mangled names; any match enables instrumentation for that function and related device functions.
- Enabling additional instrumentation modes increases overhead and output volume; prefer the minimal set that satisfies your analysis.
