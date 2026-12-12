cmake_minimum_required(VERSION 3.10.0)
set(CMAKE_CUDA_ARCHITECTURES native)
project(CGFX VERSION 0.1.0 LANGUAGES C CXX CUDA)

# GLAD
set(GLAD_DIR ./lib/glad)
set(GLAD_FILES ${GLAD_DIR}/glad.h ${GLAD_DIR}/khrplatform.h ${GLAD_DIR}/glad.c)

# shaderman
set(SHADERMAN_DIR ./lib/shaderman)
set(SHADERMAN_FILES ${SHADERMAN_DIR}/shaderfile.h ${SHADERMAN_DIR}/shaderfile.cpp ${SHADERMAN_DIR}/shaderman.h ${SHADERMAN_DIR}/shaderman.cpp)

add_executable(CUDAGLFractal  ${GLAD_FILES} ${SHADERMAN_FILES} ./src/main.cpp)

# library includes
target_include_directories(CUDAGLFractal PRIVATE ${GLAD_DIR})
target_include_directories(CUDAGLFractal PRIVATE ${SHADERMAN_DIR})

# GLFW Linking
add_subdirectory(./lib/glfw-3.4/)
target_include_directories(CUDAGLFractal PRIVATE ./lib/glfw-3.4/include/)
target_link_libraries(CUDAGLFractal glfw ${GLFW_LIBRARIES})
