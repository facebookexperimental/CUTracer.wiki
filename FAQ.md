## FAQ

### Do I need to recompile my app?
No. CUTracer attaches via `CUDA_INJECTION64_PATH`.

### How to reduce overhead?
Prefer `proton_instr_histogram` (auto-enables `opcode_only`), filter kernels, narrow instruction intervals.

### Can I trace registers and memory simultaneously?
Yes. Use `CUTRACER_INSTRUMENT=reg_trace,mem_trace`. Expect higher overhead and larger outputs.

### Why are regions empty?
Your kernel may not execute clock instructions. Insert scopes (e.g., Triton `pl.scope`) or ensure clock reads occur.

### Where are outputs written?
Current working directory of the traced process.


