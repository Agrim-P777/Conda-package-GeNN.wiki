My understanding is that GeNN (GPU-enhanced Neuronal Network) is designed to leverage NVIDIA GPUs through CUDA for neuronal network simulations. Since CUDA is not supported on Apple's M-series chips, which use ARM architecture, running GeNN natively on Apple Silicon Macs would not be straightforward. 
However, there are potential workarounds:
1. **Using Rosetta 2:** Apple's Rosetta 2 allows x86 applications to run on ARM-based Macs by translating Intel-based code. While this might enable GeNN to run, performance could be suboptimal, and compatibility isn't guaranteed.
2. **Virtualization:** Setting up a virtual machine with an x86-based operating system could allow GeNN to operate within that environment. This approach requires significant resources and may introduce latency.
3. **Alternative Hardware:** Utilizing an external NVIDIA GPU (eGPU) might be considered, but macOS support for eGPUs has limitations, especially on Apple Silicon devices.
4. **Only CPU-Mode:** If CUDA is not supported, we will be limited to CPU-only simulations.
