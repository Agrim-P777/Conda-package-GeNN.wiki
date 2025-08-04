### Getting the NVIDIA CUDA Compiler

Because GeNN is a code generator, conda needs to provide end users with a functioning CUDA compiler to compile generated code.

1. The nvidia toolkit available via the default channels **does not** include the CUDA compiler.
2. The cudatoolkit-dev package available from the conda-forge channel includes GPU-accelerated libraries, debugging and optimization tools, a C/C++ compiler and a runtime library. This package consists of a post-install script that downloads and installs the full CUDA toolkit (NVCC compiler and libraries, but not the exception of CUDA drivers).
3. In general if we go with the nvcc_linux-64 meta-package is the most robust approach to obtain NVCC and still use Conda to manage all the other dependencies is to install the NVIDIA CUDA Toolkit on your system and then install a meta-package [nvcc_linux-64](https://anaconda.org/nvidia/nvcc_linux-64) from conda-forge which configures our Conda environment to use the NVCC installed on our system together with the other CUDA Toolkit components installed inside the Conda environment. While this approach seems to be more robust then relying on cudatoolkit-dev, this is more involved as it requires installing a particular version of the NVIDIA CUDA Toolkit on our system first.

### Ways to handle missing NVIDIA drivers:

1. Use nvidia-pyindex to Check for Drivers
Before compiling GeNN-generated CUDA code, check if the system has the required NVIDIA driver installed:
```bash
nvidia-smi
```

If this command fails, the user does not have the NVIDIA driver installed.
We can guide users to install the correct driver by adding an installation script in the Conda package.

2. Provide an NVIDIA Driver Installation Script
We can include a script that checks for and installs the NVIDIA drivers if they are missing.

Script to Detect and Install NVIDIA Drivers (`install_nvidia_driver.sh`)
```bash
#!/bin/bash

# Check if NVIDIA driver is installed
if ! command -v nvidia-smi &> /dev/null; then
    echo "NVIDIA driver not found. Installing..."
    
    # Detect OS and install the correct package
    if [[ -f /etc/debian_version ]]; then
        # Ubuntu/Debian
        sudo apt update
        sudo apt install -y nvidia-driver-535
    elif [[ -f /etc/redhat-release ]]; then
        # RHEL/CentOS
        sudo dnf install -y kernel-devel epel-release
        sudo dnf install -y nvidia-driver-535
    else
        echo "Unsupported OS. Please install NVIDIA drivers manually."
        exit 1
    fi

    echo "Installation complete. Please reboot your system."
else
    echo "NVIDIA driver is already installed."
fi
```
3. Including the Script in the Conda Package
In the meta.yaml file, adding:

```yaml
build:
  script:
    - chmod +x install_nvidia_driver.sh
    - ./install_nvidia_driver.sh
```
This will run the script during package installation.

4. Alternative: Using NVIDIA’s cuda-drivers Conda Package
If we want Conda to manage drivers, NVIDIA provides a `cuda-drivers` package, but it only works inside Conda environments and **does not** modify the system kernel drivers:

```bash
conda install -c nvidia cuda-drivers
This can be useful for containerized environments but does not replace a system-wide NVIDIA driver.
```

### Managing the CUDA toolkit

In Conda, CUDA dependencies are handled through a combination of meta-packages, version pinning, and pre-built binaries that are often statically or dynamically linked against specific versions of the CUDA toolkit and its components.

1. CUDA Toolkit Packages
Conda provides packages like:
* cudatoolkit: The official NVIDIA CUDA Toolkit (e.g., cudatoolkit=11.8)
* cuda: Meta-packages provided by nvidia channel (e.g., cuda=12.1)
* cudnn, nccl, cutensor: CUDA-related libraries (provided under nvidia channel)

2. nvidia Channel (Newer Approach)
NVIDIA has an official nvidia Conda channel providing:

* Modular packages (e.g., cuda-nvcc, cuda-runtime, cuda-cudart, etc.)
* Full CUDA stacks with better compatibility for multiple components
* This allows more fine-grained control and mirrors how system packages are structured on Linux.

Important Note:
_cudatoolkit includes only the runtime and libraries necessary to run GPU-accelerated apps (not to compile them)._
_cuda packages from the nvidia channel may include additional tools like nvcc, cuda-gdb, etc._



