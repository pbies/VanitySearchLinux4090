2026-12-15

**Fix in `GPU/GPUEngine.cu`, inside `PrintCudaInfo()`, in the device loop:**

Replace:
```cpp
      sComputeMode[deviceProp.computeMode]);
```
with:
```cpp
      sComputeMode[computeMode]);
```

Right after `cudaGetDeviceProperties(&deviceProp, i);` in the same loop, add:
```cpp
    int computeMode = 0;
    cudaDeviceGetAttribute(&computeMode, cudaDevAttrComputeMode, i);
```

**One-liner alternative.** This assumes the call is written exactly as `cudaGetDeviceProperties(&deviceProp, i);`:
```bash
sed -i 's/sComputeMode\[deviceProp.computeMode\]/sComputeMode[computeMode]/; s/cudaGetDeviceProperties(&deviceProp, i);/cudaGetDeviceProperties(\&deviceProp, i);\n    int computeMode = 0;\n    cudaDeviceGetAttribute(\&computeMode, cudaDevAttrComputeMode, i);/' GPU/GPUEngine.cu
```

Then rebuild with `./00build`.

**Possible follow-up errors under CUDA 13**, if your copy uses these fields elsewhere in the file. Replace each the same way:
- `deviceProp.clockRate` → `cudaDeviceGetAttribute(&v, cudaDevAttrClockRate, dev)`
- `deviceProp.memoryClockRate` → `cudaDevAttrMemoryClockRate`
- `deviceProp.kernelExecTimeoutEnabled` → `cudaDevAttrKernelExecTimeout`

**Runtime note for the RTX 4090 (sm_89):** `_ConvertSMVersion2Cores` in 1.19 has no table entry for SM version 8.9. Without one, it falls back to the last entry and prints a warning. Add this before the `{-1, -1}` terminator in `nGpuArchCoresPerSM[]`:
```cpp
      {0x86, 128},
      {0x89, 128},
```
