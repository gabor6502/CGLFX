# Project Configs
cmake_minimum_required(VERSION 3.10.0)
set(CMAKE_CUDA_ARCHITECTURES native)
set(app CGLFX)
project(CGLFX VERSION 0.1.0 LANGUAGES C CXX CUDA)

# GLAD
set(GLAD_DIR ./lib/glad)
set(GLAD_FILES ${GLAD_DIR}/glad.h ${GLAD_DIR}/khrplatform.h ${GLAD_DIR}/glad.c)

# shaderman
set(SHADERMAN_DIR ./lib/shaderman)
set(SHADERMAN_FILES ${SHADERMAN_DIR}/shaderfile.h ${SHADERMAN_DIR}/shaderfile.cpp ${SHADERMAN_DIR}/shaderman.h ${SHADERMAN_DIR}/shaderman.cpp)

#add_executable(${app} ${GLAD_FILES} ${SHADERMAN_FILES} ./src/main.cpp)

# device query test
add_executable(${app} ${GLAD_FILES} ${SHADERMAN_FILES} ./src/deviceQuery.cu)

# library includes
target_include_directories(${app} PRIVATE ${GLAD_DIR})
target_include_directories(${app} PRIVATE ${SHADERMAN_DIR})

# GLFW Linking
add_subdirectory(./lib/glfw-3.5.1/)
target_include_directories(${app} PRIVATE ./lib/glfw-3.5.1/include/)
target_link_libraries(${app} glfw ${GLFW_LIBRARIES})
