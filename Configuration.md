## Configuration

CUTracer is configured by environment variables.

- `CUTRACER_INSTRUMENT`: comma-separated instrumentation types to enable
  - `opcode_only` (lightest)
  - `reg_trace`
  - `mem_trace`

- `CUTRACER_ANALYSIS`: comma-separated analysis types to enable
  - `proton_instr_histogram` (enables/forces `opcode_only` if not set)

- `KERNEL_FILTERS`: comma-separated substrings to match kernel names (mangled or unmangled)
  - Example: `KERNEL_FILTERS=add,_Z2_gemm,reduce`

- `INSTR_BEGIN`, `INSTR_END`: static instruction index interval gate during instrumentation
  - Example: `INSTR_BEGIN=0 INSTR_END=1000`

- `TOOL_VERBOSE`: verbosity of tool logs (0/1/2)

Other environment considerations:
- `CUDA_MANAGED_FORCE_DEVICE_ALLOC=1` is set by the tool to simplify channel memory handling.
- CUDA/NVBit/driver versions must be compatible with your GPU.


