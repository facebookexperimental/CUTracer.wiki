## Triton/Proton Integration

### Example kernel
`tests/proton_tests/vector-add-instrumented.py` uses `pl.scope("load_ops")` to inject implicit clock reads delimiting regions.

### Two-pass workflow
1) With CUTracer to collect instruction histogram (filtered to the target kernel):
```bash
CUDA_INJECTION64_PATH=/home/findhao/d/CUTracer/lib/cutracer.so \
CUTRACER_ANALYSIS=proton_instr_histogram \
KERNEL_FILTERS=add_kernel \
python ./vector-add-instrumented.py
```

2) Without CUTracer to generate a clean Chrome trace:
```bash
python ./vector-add-instrumented.py
```

3) Join traces to compute IPC-like metrics:
```bash
python /home/findhao/d/CUTracer/scripts/parse_instr_hist_trace.py \
  --chrome-trace ./vector.chrome_trace \
  --cutracer-trace ./kernel_*_add_kernel_hist.csv \
  --cutracer-log ./cutracer_main_*.log \
  --output vectoradd_ipc.csv
```

This produces `vectoradd_ipc.csv` summarizing per-region instruction counts with timing alignment from Chrome trace.


