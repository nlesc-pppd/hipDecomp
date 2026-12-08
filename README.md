# hipDecomp

An Adaptive Pencil Decomposition Library for AMD GPUs.

`hipDecomp` is a HIP port of the cuDecomp library by NVIDIA, see https://github.com/NVIDIA/cuDecomp.

`hipDecomp` is based on cuDecomp v0.6.1 and supports most of the same features. `NCCL` is replaced by [`RCCL`](https://rocm.docs.amd.com/projects/rccl/en/latest/), and `nvSHMEM` is replaced by [`rocSHMEM`](https://rocm.docs.amd.com/projects/rocSHMEM/en/latest/).
Note that `rocSHMEM` only supports a multi-node configuration for specific network cards. On other systems, it only supports applications running on a single node.

## cuDecomp compatibility
`hipDecomp` can be built in `cuDecomp` compatibility mode by enabling the `HIPDECOMP_USE_CUDECOMP_NAMES` CMake flag. When enabled, the public API of hipDecomp uses the same naming as `cuDecomp`, making it a drop-in replacement for `cuDecomp`.

### Environment variables

The following tables lists the environment variables supported by `hipDecomp`, and their cuDecomp equivalents:
| `hipDecomp` | cuDecomp |
| --- | --- |
| `HIPDECOMP_ENABLE_RCCL_UBR` | `CUDECOMP_ENABLE_NCCL_UBR` |
| `HIPDECOMP_ENABLE_HIPMEM` | `CUDECOMP_ENABLE_CUMEM` |
| `HIPDECOMP_ENABLE_HIP_GRAPHS` | `CUDECOMP_ENABLE_CUDA_GRAPHS` |
| `HIPDECOMP_ENABLE_PERFORMANCE_REPORT` | `CUDECOMP_ENABLE_PERFORMANCE_REPORT` |
| `HIPDECOMP_PERFORMANCE_REPORT_DETAIL` | `CUDECOMP_PERFORMANCE_REPORT_DETAIL` |
| `HIPDECOMP_PERFORMANCE_REPORT_SAMPLES` | `CUDECOMP_PERFORMANCE_REPORT_SAMPLES` |
| `HIPDECOMP_PERFORMANCE_REPORT_WARMUP_SAMPLES` | `CUDECOMP_PERFORMANCE_REPORT_WARMUP_SAMPLES` |
| `HIPDECOMP_PERFORMANCE_REPORT_WRITE_DIR` | `CUDECOMP_PERFORMANCE_REPORT_WRITE_DIR` |
| `HIPDECOMP_USE_COL_MAJOR_RANK_ORDER` | `CUDECOMP_USE_COL_MAJOR_RANK_ORDER` |
| `ROCSHMEM_HEAP_SIZE` | `NVSHMEM_SYMMETRIC_SIZE`* |

* There is no compatibility between rocSHMEM and nvSHMEM: When using `hipDecomp`, ROCSHMEM_HEAP_SIZE must be used instead of NVSHMEM_SYMMETRIC_SIZE, even in cuDecomp compatibility mode.

`hipDecomp` always reads both the `hipDecomp` and cuDecomp named versions of environment variables for compatibility. If both are defined, the `hipDecomp` variant is used.


## License
This library is released under an Apache 2.0 license, which can be found in [LICENSE](LICENSE).
