## Analysis – Proton Instruction Histogram

Counts instruction mnemonics per warp between consecutive clock reads.

### How regions are defined
- CUTracer records opcode IDs of `CS2R SR_CLOCK*` during instrumentation.
- At runtime, for each warp: first clock = start, second = stop (emit region), third = start, etc.
- Nested scopes are not supported; consecutive clocks alternate start/stop.

### Enable and run
```bash
CUDA_INJECTION64_PATH=/home/findhao/d/CUTracer/lib/cutracer.so \
CUTRACER_ANALYSIS=proton_instr_histogram \
KERNEL_FILTERS=<kernel_substring> \
./your_app
```

### Outputs
- Per-kernel CSV: `kernel_<hash>_iter<idx>_<name>_hist.csv`
  - Columns: `warp_id,region_id,instruction,count`
- Tool log: `cutracer_main_YYYYMMDD_HHMMSS.log`

### Triton/Proton workflow (recommended)
1. Run with CUTracer to produce histogram CSV and tool log.
2. Run without CUTracer to produce a clean `*.chrome_trace`.
3. Join them using `scripts/parse_instr_hist_trace.py` to compute IPC-like metrics.

See also: [[Triton/Proton Integration]].


