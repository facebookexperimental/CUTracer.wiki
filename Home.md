CUTracer is a debugging toolkit for NVIDIA GPU kernels, built on NVBit. Its runtime library instruments CUDA kernels at the SASS level without rebuilding the application. The `cutracer` command records per-warp traces, exposes data races with delay injection (`stress`, `reduce`), stops hung kernels with a per-warp report, runs NVIDIA Compute Sanitizer, and diagnoses a failing test end to end (`diagnose`).

🎯 Get started:

- [Quickstart](Quickstart)
- [Concepts](Concepts)
- [Examples](Examples)

📚 Reference:

- [Configuration](Configuration)
- [Instrumentation Modes](Instrumentation-Modes)
- [Instrumentation Plans](Instrumentation-Plans)
- [Outputs and File Formats](Outputs-and-File-Formats)
- [API and Data Structures](API-and-Data-Structures)

🔬 Analyses and workflows:

- [Analyses](Analyses)
- [Automated Diagnosis Service](Automated-Diagnosis-Service)
- [Post-processing: IPC Merge](Post-processing-IPC-Merge)
- [Triton_Proton Integration](Triton_Proton-Integration)

🔧 Architecture and development:

- [Architecture](Architecture)
- [Developer Guide](Developer-Guide)
- [Build, Test, and CI](Build-Test-and-CI)
- [Code Formatting](Code-Formatting)

❓ Help:

- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)

If you only have 5 minutes, read Quickstart and Analyses.

Welcome to the CUTracer wiki!
