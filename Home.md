Welcome to the Conda-package-GeNN wiki!

# Problem Description

GeNN (GPU-enhanced Neuronal Networks) is a C++ library for code generation of Spiking Neural Networks (SNNs) to run efficiently on GPUs. While powerful, GeNN currently requires installation from source, which introduces complexity and acts as a barrier to entry for users unfamiliar with the necessary build environments and GPU-specific dependencies.

This complexity arises due to:

* Requirement of a compatible C++ compiler and CUDA toolkit

* Manual setting of environment variables like CUDA_PATH

* Need for specific development libraries (e.g., libffi-dev)

* Compatibility management between CUDA versions and compiler versions

As a result, many users are discouraged from adopting GeNN. A solution to this problem is to build a Conda Forge package that simplifies the installation process and handles dependencies.