## Build, Test, and CI

### Build
- `make ARCH=<sm_XX>` builds `lib/cutracer.so`
- `inject_funcs.cu` is compiled with special flags; `ptxas` version gates may alter `-maxrregcount`

### Local tests
- C++ baseline and injected run: `tests/vectoradd`
- Python Triton/Proton example: `tests/proton_tests`

Helper script:
```bash
cd /home/findhao/d/CUTracer/.ci
./run_tests.sh                      # all
TEST_TYPE=proton ./run_tests.sh     # only proton workflow
```

Key validations in tests:
- CUTracer run creates kernel log and matches CTA/warp EXIT lines
- Histogram CSV header: `warp_id,region_id,instruction,count`
- Generated IPC CSV has more than a minimal number of lines

### CI
- See `.github/workflows/test.yml` for matrix and environment provisioning.


