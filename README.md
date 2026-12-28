# Awesome GPU Simulators

A curated list of open source GPU simulators, emulators, performance models and open GPU designs, and the papers behind them: tools for studying, testing and running GPU code without the GPU it was written for.

There are several reasons to run GPU code somewhere other than on the GPU. Computer architects use **cycle-level simulators** to try out hardware ideas before anything is built. Systems researchers use **performance models and system simulators** to predict how a large model will train or serve on a cluster they do not have. Developers use **emulators, interpreters and CPU back ends** to run and debug kernels on a laptop or in CI, where no GPU is available. And **open GPU hardware designs** make the inside of a GPU readable and modifiable. This list collects open projects of each kind, plus the papers that describe and validate them.

Entries are ordered alphabetically within each section. Entries marked "(maintained by the list authors)" are disclosed in [Disclosure](#disclosure).

## Contents

- [Cycle-level simulators](#cycle-level-simulators)
- [Performance models and system simulators](#performance-models-and-system-simulators)
- [Emulators, interpreters and CPU back ends](#emulators-interpreters-and-cpu-back-ends)
- [Open GPU hardware](#open-gpu-hardware)
- [Learning resources](#learning-resources)
- [Papers](#papers)
- [Related lists](#related-lists)

## Cycle-level simulators

- [Accel-Sim](https://github.com/accel-sim/accel-sim-framework) - Simulation framework for modern NVIDIA GPUs that drives GPGPU-Sim with traces or PTX and is validated against real hardware.
- [Akita](https://github.com/sarchlab/akita) - Go simulation engine for architecture models such as MGPUSim.
- [gem5](https://github.com/gem5/gem5) - Modular computer-system simulator whose GPU model runs AMD GCN3 and Vega code alongside the CPU and memory system.
- [GPGPU-Sim](https://github.com/gpgpu-sim/gpgpu-sim_distribution) - Cycle-level simulator of NVIDIA-style GPUs that runs unmodified CUDA and OpenCL applications.
- [MGPUSim](https://github.com/sarchlab/mgpusim) - Parallel simulator of AMD GPUs written in Go, designed for multi-GPU systems.
- [SST Elements](https://github.com/sstsimulator/sst-elements) - Component library for the Structural Simulation Toolkit, including the Balar GPU model.

## Performance models and system simulators

- [ASTRA-sim](https://github.com/astra-sim/astra-sim) - Simulator of distributed training systems that models compute, collective communication and hierarchical networks.
- [GenZ](https://github.com/astra-sim/GenZ-LLM-Analyzer) - Analytical model of LLM inference latency and throughput across hardware platforms.
- [LLMCompass](https://github.com/PrincetonUniversity/LLMCompass) - Hardware evaluation framework that estimates the latency, area and cost of LLM inference on candidate accelerator designs.
- [LLMServingSim](https://github.com/casys-kaist/LLMServingSim) - Simulator of LLM serving infrastructure, including heterogeneous and disaggregated deployments.
- [SimAI](https://github.com/aliyun/SimAI) - Simulator of large-model training on GPU clusters, covering the framework, collective communication and network layers.
- [Vidur](https://github.com/microsoft/vidur) - Simulator of LLM inference systems that predicts latency and throughput for different models, hardware and scheduler settings.

## Emulators, interpreters and CPU back ends

- [chipStar](https://github.com/CHIP-SPV/chipStar) - Compiles HIP and CUDA programs to SPIR-V and runs them through OpenCL or Level Zero, including on CPU OpenCL drivers such as PoCL.
- [gpuemu](https://github.com/skelf-labs/gpuemu) - GPU-less correctness oracle for CUDA and Triton kernels that fuzzes inputs against fp64 references, with a PTX interpreter for running Triton kernels on a CPU (maintained by the list authors).
- [Numba CUDA](https://github.com/NVIDIA/numba-cuda) - CUDA target for Numba, with a built-in simulator that runs CUDA kernels in the Python interpreter for debugging.
- [PoCL](https://github.com/pocl/pocl) - Portable OpenCL implementation that runs OpenCL kernels on CPUs and other devices.
- [SwiftShader](https://github.com/google/swiftshader) - CPU implementation of the Vulkan graphics API, used to run GPU graphics workloads where no GPU is available.
- [Triton](https://github.com/triton-lang/triton) - Language and compiler for GPU kernels whose interpreter mode (`TRITON_INTERPRET=1`) runs kernels on the CPU with NumPy.
- [Triton CPU](https://github.com/triton-lang/triton-cpu) - Experimental CPU back end that compiles Triton kernels to native CPU code.
- [ZLUDA](https://github.com/vosen/ZLUDA) - Translation layer that runs unmodified CUDA applications on non-NVIDIA GPUs.

## Open GPU hardware

- [MIAOW](https://github.com/VerticalResearchGroup/miaow) - Open source RTL implementation of a GPU compute unit based on the AMD Southern Islands ISA.
- [Ventus](https://github.com/THU-DSP-LAB/ventus-gpgpu) - GPGPU processor written in Chisel that builds on the RISC-V vector extension (Mulan PSL v2 licence).
- [Vortex](https://github.com/vortexgpgpu/vortex) - Open source RISC-V GPGPU with an RTL design, a cycle-level simulator (SimX) and an OpenCL software stack.

## Learning resources

- [GPU Puzzles](https://github.com/srush/GPU-Puzzles) - Notebook exercises for learning CUDA programming, run on Numba's CUDA simulator so no GPU is needed.

## Papers

- [A Hardware Evaluation Framework for Large Language Model Inference](https://arxiv.org/abs/2312.03134) - Paper that introduced LLMCompass.
- [Accel-Sim: An Extensible Simulation Framework for Validated GPU Modeling](https://doi.org/10.1109/ISCA45697.2020.00047) - Paper describing Accel-Sim and its validation against several generations of NVIDIA GPUs.
- [Analyzing CUDA Workloads Using a Detailed GPU Simulator](https://doi.org/10.1109/ISPASS.2009.4919648) - Paper that introduced GPGPU-Sim.
- [ASTRA-sim2.0](https://arxiv.org/abs/2303.14006) - Paper on modelling hierarchical networks and disaggregated systems for large-model training.
- [MGPUSim: Enabling Multi-GPU Performance Modeling and Optimization](https://doi.org/10.1145/3307650.3322230) - Paper describing the MGPUSim simulator for AMD multi-GPU systems.
- [Vidur: A Large-Scale Simulation Framework for LLM Inference](https://arxiv.org/abs/2405.05465) - Paper describing Vidur and its accuracy against real deployments.
- [Vortex: Extending the RISC-V ISA for GPGPU and 3D-Graphics](https://arxiv.org/abs/2110.10857) - Paper describing the Vortex open GPGPU.

## Related lists

- [Awesome GPU](https://github.com/Jokeren/Awesome-GPU) - Resources on GPU programming, tools, compilers and research.
- [Awesome GPU Engineering](https://github.com/goabiaryan/awesome-gpu-engineering) - Material on GPU engineering for AI systems.
- [Awesome GPU Kernel Correctness](https://github.com/skelf-labs/awesome-gpu-kernel-correctness) - Tools, benchmarks and papers for checking that GPU kernels compute the right answer (maintained by the list authors).

## Disclosure

Entries marked "(maintained by the list authors)" are maintained by Skelf Labs, which also maintains this list. They are held to the same inclusion criteria as every other entry and are not given priority in ordering.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

To the extent possible under law, the contributors have waived all copyright and related rights to this list under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked projects keep their own licences.
