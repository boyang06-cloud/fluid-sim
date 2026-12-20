
cmake_minimum_required (VERSION 3.8)

project(FluidSimulationSystem VERSION 1.0
		DESCRIPTION "A simple system for fluid simulation"
		LANGUAGES C CXX)

# Allow bundled legacy dependencies (e.g. glm) to configure on CMake 4+.
if(NOT DEFINED CMAKE_POLICY_VERSION_MINIMUM)
	set(CMAKE_POLICY_VERSION_MINIMUM 3.5)
endif()

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_compile_definitions(NOMINMAX)

if(MSVC)
	add_compile_options(/source-charset:utf-8)
elseif(MINGW)
	add_compile_options(-finput-charset=UTF-8)
endif()

# where to find the .h
if(MINGW)
	find_package(glfw3 CONFIG REQUIRED)
	get_target_property(FLUID_GLFW_INCLUDE_DIRS glfw INTERFACE_INCLUDE_DIRECTORIES)
	set(FLUID_GLFW_HEADER_DIR "")
	foreach(_dir IN LISTS FLUID_GLFW_INCLUDE_DIRS)
		if(EXISTS "${_dir}/GLFW/glfw3.h")
			set(FLUID_GLFW_HEADER_DIR "${_dir}/GLFW")
			break()
		endif()
	endforeach()
	set(FLUID_GLFW_LIBS glfw opengl32 gdi32)
	include_directories(
		"./third_party/imgui/include"
		${FLUID_GLFW_INCLUDE_DIRS}
		"${FLUID_GLFW_HEADER_DIR}"
		"./third_party/glad/include"
		"./third_party/boost_1_84_0"
		"./third_party/glm"
		"./third_party/stb"
		"./common/include"
		"./fluid2d/"
		"./fluid2d/Lagrangian/include"
		"./fluid2d/Eulerian/include"
		"./fluid3d/"
		"./fluid3d/Lagrangian/include"
		"./fluid3d/Eulerian/include"
		"./ui/include"
		"."
	)
else()
	set(FLUID_GLFW_LIBS "${PROJECT_SOURCE_DIR}/third_party/glfw/lib/glfw3.lib")
	include_directories(
		"./third_party/imgui/include"
		"./third_party/glfw/include"
		"./third_party/glad/include"
		"./third_party/boost_1_84_0"
		"./third_party/glm"
		"./third_party/stb"
		"./common/include"
		"./fluid2d/"
		"./fluid2d/Lagrangian/include"
		"./fluid2d/Eulerian/include"
		"./fluid3d/"
		"./fluid3d/Lagrangian/include"
		"./fluid3d/Eulerian/include"
		"./ui/include"
		"."
	)
endif()

# third party
add_subdirectory("./third_party/imgui")
add_subdirectory("./third_party/glad")
add_subdirectory("./third_party/glm")

# common
add_subdirectory("./common")

# 2d simulation scheme
add_subdirectory("./fluid2d/Lagrangian")
add_subdirectory("./fluid2d/Eulerian")

# 3d simulation scheme
add_subdirectory("./fluid3d/Lagrangian")
add_subdirectory("./fluid3d/Eulerian")

# ui
add_subdirectory("./ui")

# exe
add_executable (FluidSimulationSystem "code.cpp" "code.h")

# just need ui's lib to run
target_link_libraries(FluidSimulationSystem PRIVATE ui)
# target_include_directories(${PROJECT_NAME} PRIVATE "./ui/include")


