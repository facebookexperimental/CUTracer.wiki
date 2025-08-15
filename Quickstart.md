## Quickstart

Minimal steps to build CUTracer, attach it to an app, and collect instruction histograms.

### Prerequisites
- CUDA toolkit installed and `nvcc` in PATH
- A C++ compiler (like g++)
- Git (for cloning dependencies)

### 1. Install Dependencies
First, run the script to download and set up NVBit.
```bash
cd /home/findhao/d/CUTracer
./install_third_party.sh
```

### 2. Build CUTracer
```bash
make -j$(nproc)
ls lib/cutracer.so
```