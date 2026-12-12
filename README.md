# CUDA OpenGL Fractal Generator

Generate and view fractals with CUDA and OpenGL

## CUDA Installation Help

Follow the guide [here](https://developer.nvidia.com/cuda-downloads).

### Linux Path

To keep NVCC up to date, run these after installation:

`export PATH=/usr/local/cuda-<version>/bin:$PATH`
`export CUDA_HOME=/usr/local/cuda-<version>`

## Compiling
Run `cmake ./CMakeLists.txt -B ./build` from the root directory.