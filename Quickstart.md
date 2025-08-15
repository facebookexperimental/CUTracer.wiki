## Quickstart

Minimal steps to build CUTracer, attach it to an app, and collect instruction histograms.

### Prerequisites
- CUDA toolkit installed and `nvcc` in PATH
- NVBit supported GPU/driver

### Build CUTracer
```bash
cd /home/findhao/d/CUTracer
make ARCH=sm_90 -j$(nproc)
ls lib/cutracer.so
```

### Run a CUDA app with CUTracer (opcode-only + histogram)
```bash
CUDA_INJECTION64_PATH=/home/findhao/d/CUTracer/lib/cutracer.so \
CUTRACER_ANALYSIS=proton_instr_histogram \
KERNEL_FILTERS=add_kernel \
./your_app
```

Outputs (in current working directory):
- `cutracer_main_YYYYMMDD_HHMMSS.log` (tool log)
- `kernel_<hash>_iter<idx>_<name>_hist.csv` (per-kernel histograms)

### End-to-end example (Triton Proton test)
```bash
cd /home/findhao/d/CUTracer/tests/proton_tests

# 1) Collect instruction histogram using CUTracer (filtered to add_kernel)
CUDA_INJECTION64_PATH=/home/findhao/d/CUTracer/lib/cutracer.so \
CUTRACER_ANALYSIS=proton_instr_histogram \
KERNEL_FILTERS=add_kernel \
python ./vector-add-instrumented.py

# 2) Generate a clean Chrome trace without CUTracer for accurate timing
python ./vector-add-instrumented.py

# 3) Parse and join traces into IPC-like CSV
python /home/findhao/d/CUTracer/scripts/parse_instr_hist_trace.py \
  --chrome-trace ./vector.chrome_trace \
  --cutracer-trace ./kernel_*_add_kernel_hist.csv \
  --cutracer-log ./cutracer_main_*.log \
  --output vectoradd_ipc.csv
```

Next: [[Analysis – Proton Instruction Histogram]] and [[Configuration]].


