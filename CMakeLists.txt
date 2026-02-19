cmake_minimum_required(VERSION 3.10)
project(atomsim)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Find required packages
find_package(PkgConfig REQUIRED)
find_package(glew CONFIG REQUIRED)
find_package(glfw3 CONFIG REQUIRED)
find_package(glm CONFIG REQUIRED)
find_package(OpenGL REQUIRED)
find_package(glu REQUIRED)

# Add executable for 2D atom simulation
add_executable(atom2d src/atom.cpp)
target_link_libraries(atom2d 
    GLEW::GLEW
    glfw
    glm::glm
    ${OPENGL_LIBRARIES}
    ${GLU_LIBRARIES}
)

# Add executable for raytracer version
add_executable(atom_raytracer src/atom_raytracer.cpp)
target_link_libraries(atom_raytracer 
    GLEW::GLEW
    glfw
    glm::glm
    ${OPENGL_LIBRARIES}
    ${GLU_LIBRARIES}
)

# Add executable for realtime version
add_executable(atom_realtime src/atom_realtime.cpp)
target_link_libraries(atom_realtime 
    GLEW::GLEW
    glfw
    glm::glm
    ${OPENGL_LIBRARIES}
)

# Add executable for 2D wave version
add_executable(wave_atom_2d src/wave_atom_2d.cpp)
target_link_libraries(wave_atom_2d 
    GLEW::GLEW
    glfw
    glm::glm
    ${OPENGL_LIBRARIES}
    ${GLU_LIBRARIES}
)
