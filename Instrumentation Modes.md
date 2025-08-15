## Instrumentation Modes

### opcode_only (lightweight)
- Emits: opcode ID, warp ID, PC, kernel_launch_id, CTA IDs
- Use for: Proton instruction histogram; lowest overhead

### reg_trace (medium)
- Emits: per-thread register values (plus unified registers), opcode ID, PC
- Use for: register value tracing and dataflow inspection

### mem_trace (heavy)
- Emits: 32-lane memory addresses for memory-reference instructions
- Use for: memory access pattern analysis

### Combining modes
- `CUTRACER_INSTRUMENT` accepts comma-separated values. Analyses may also enable required modes implicitly.
- `proton_instr_histogram` auto-enables `opcode_only`.


