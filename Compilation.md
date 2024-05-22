# Compiling Grapheus

To compile the Grapheus project, please follow the instructions below. Ensure that you have the necessary dependencies and tools installed.

## Prerequisites

- **CUDA 11.7 or Higher:** Grapheus requires CUDA version 11.7 or higher. Please do not use versions below this as they are not supported.
- **CMake:** Ensure that CMake is installed on your system. You can download it from [here](https://cmake.org/download/).

## Steps to Compile Grapheus

### 1. Clone the Repository

First, clone the Grapheus repository to your local machine:

```bash
git clone https://github.com/Luecx/Grapheus.git
cd grapheus
```

### 2. Set Up CUDA

Make sure CUDA is properly installed and configured on your system. You can verify your CUDA installation with the following command:

```bash
nvcc --version
```

This should output the version of CUDA installed on your system. Ensure it is 11.7 or higher.

### 3. Create a Build Directory

Create a separate build directory to keep your source directory clean:

```bash
mkdir build
cd build
```

### 4. Run CMake

Run CMake to configure the project:

```bash
cmake ..
```

This command will generate the necessary build files based on the CMake configuration in the source directory.

### 5. Compile the Project

Compile the project using the generated build files. You can do this by running:

```bash
make
```

or if you are using a multi-core processor, you can speed up the compilation with:

```bash
make -j$(nproc)
```

### 6. Verify the Build

After the compilation is complete, you can verify the build by running any tests or executing the compiled binaries as per your project's instructions.

## Additional Notes

- If you encounter any issues during the compilation process, please check the [issues section](https://github.com/Luecx/Grapheus/issues) on the repository for known issues or troubleshooting tips.
- For any further assistance, feel free to open a new issue or contact the maintainers.

By following these steps, you should be able to successfully compile the Grapheus project. Happy coding!