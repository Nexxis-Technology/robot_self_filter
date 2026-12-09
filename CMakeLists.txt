cmake_minimum_required(VERSION 3.10)
cmake_policy(VERSION 3.28)

if(POLICY CMP0144)
  cmake_policy(SET CMP0144 NEW)
  # PCL's legacy FindFLANN module does not set this policy itself.
  set(CMAKE_POLICY_DEFAULT_CMP0144 NEW)
endif()

if(POLICY CMP0167)
  # The filters package config still calls find_package(Boost); use the
  # config-package behavior to silence the FindBoost removal warning.
  cmake_policy(SET CMP0167 NEW)
endif()

project(robot_self_filter)

# Set C++ standard
if(NOT CMAKE_CXX_STANDARD)
  set(CMAKE_CXX_STANDARD 14)
endif()

#
# Find dependencies
#
find_package(ament_cmake REQUIRED)

# ROS 2 packages
find_package(rclcpp REQUIRED)
find_package(tf2 REQUIRED)
find_package(tf2_ros REQUIRED)
find_package(geometry_msgs REQUIRED)
find_package(sensor_msgs REQUIRED)
find_package(urdf REQUIRED)
find_package(resource_retriever REQUIRED)
find_package(visualization_msgs REQUIRED)
find_package(pcl_conversions REQUIRED)
find_package(pcl_ros REQUIRED) # or use pure PCL, depending on your usage
find_package(filters REQUIRED)
# tinyxml2_vendor is removed in ROS 2 Lyrical; use the system tinyxml2.
find_package(TinyXML2 REQUIRED)
# Bullet
find_package(Bullet REQUIRED)

# Assimp
find_package(assimp QUIET)
if(NOT assimp_FOUND)
  message(WARNING "Assimp not found by find_package. Trying pkg-config fallback.")
  find_package(PkgConfig REQUIRED)
  pkg_check_modules(ASSIMP REQUIRED assimp)
endif()

if(BUILD_TESTING)
  find_package(ament_cmake_gtest REQUIRED)
  find_package(ament_cmake_pytest REQUIRED)
endif()

#
# Include dirs
#
# Depending on how your system or FindBullet.cmake is set up, these might be
# BULLET_INCLUDE_DIR (singular) or bullet_INCLUDE_DIRS (lowercase).
# Check which variables are actually populated in your environment.
include_directories(
  include
  ${BULLET_INCLUDE_DIRS}
  ${ASSIMP_INCLUDE_DIRS}
  ${PCL_INCLUDE_DIRS}
  ${FILTERS_INCLUDE_DIRS}
)

#
# Libraries & definitions
#
add_definitions(${PCL_DEFINITIONS})
if(ASSIMP_FOUND)
  # If the version is above 2.0, set -DASSIMP_UNIFIED_HEADER_NAMES
  if(NOT ${ASSIMP_VERSION} VERSION_LESS "2.0.1150")
    add_definitions(-DASSIMP_UNIFIED_HEADER_NAMES)
    message(STATUS "Assimp version has unified headers")
  else()
    message(STATUS "Assimp version does not have unified headers")
  endif()
endif()

#
# Create libraries
#
# ament_target_dependencies was removed in ROS 2 Lyrical; link the exported
# CMake targets directly instead.
set(ros_target_dependencies
  rclcpp::rclcpp
  tf2::tf2
  tf2_ros::tf2_ros
  urdf::urdf
  resource_retriever::resource_retriever
  pcl_conversions::pcl_conversions
  filters::filter_base
  ${geometry_msgs_TARGETS}
  ${sensor_msgs_TARGETS}
  ${visualization_msgs_TARGETS}
)

add_library(robot_geometric_shapes
  src/load_mesh.cpp
  src/shapes.cpp
  src/bodies.cpp
)

target_link_libraries(robot_geometric_shapes
  PUBLIC
    ${ros_target_dependencies}
    ${BULLET_LIBRARIES}
    ${ASSIMP_LIBRARIES}
    ${PCL_LIBRARIES}
    tinyxml2::tinyxml2
)

add_library(${PROJECT_NAME}
  src/self_mask.cpp
)

target_link_libraries(${PROJECT_NAME}
  PUBLIC
    robot_geometric_shapes
    ${ros_target_dependencies}
    ${ASSIMP_LIBRARIES}
)

#
# Create executables
#
# add_executable(test_filter
#   src/test_filter.cpp
# )

# target_link_libraries(test_filter
#   ${PROJECT_NAME}
#   robot_geometric_shapes
#   ${ASSIMP_LIBRARIES}
# )

add_executable(self_filter
  src/self_filter.cpp
)

target_link_libraries(self_filter
  PRIVATE
    ${PROJECT_NAME}
    robot_geometric_shapes
    ${ASSIMP_LIBRARIES}
)

if(BUILD_TESTING)
  # Test targets get the ROS dependencies transitively through the PUBLIC
  # linkage of robot_geometric_shapes / robot_self_filter.
  ament_add_gtest(test_bodies
    test/test_bodies.cpp
  )
  target_link_libraries(test_bodies
    robot_geometric_shapes
    ${PROJECT_NAME}
  )

  ament_add_gtest(test_self_filter
    test/test_self_filter.cpp
  )
  target_link_libraries(test_self_filter
    robot_geometric_shapes
    ${PROJECT_NAME}
  )

  ament_add_gtest(test_shadow_filtering
    test/test_shadow_filtering.cpp
  )
  target_link_libraries(test_shadow_filtering
    robot_geometric_shapes
    ${PROJECT_NAME}
  )

  add_executable(robot_self_filter_benchmark
    test/benchmark_self_mask.cpp
  )
  target_link_libraries(robot_self_filter_benchmark
    robot_geometric_shapes
    ${PROJECT_NAME}
  )

  ament_add_pytest_test(test_node_smoke
    test/test_node_smoke.py
    TIMEOUT 30
  )
endif()

#
# Install
#
install(
  DIRECTORY include/${PROJECT_NAME}/
  DESTINATION include/${PROJECT_NAME}
)

install(
  DIRECTORY
    launch
    params
  DESTINATION share/${PROJECT_NAME}
)

install(
  TARGETS
    robot_geometric_shapes
    ${PROJECT_NAME}
    self_filter
  ARCHIVE DESTINATION lib
  LIBRARY DESTINATION lib
  RUNTIME DESTINATION lib/${PROJECT_NAME}
)

#
# Export and finalize
#
ament_export_include_directories(
  include
)

ament_export_libraries(
  robot_geometric_shapes
  ${PROJECT_NAME}
  ${BULLET_LIBRARIES}
  ${ASSIMP_LIBRARIES}
)

# Exporting Bullet as a standard ament dependency doesn't typically do anything,
# because Bullet is not a ROS package. It's fine to omit it.
ament_export_dependencies(
  rclcpp
  tf2
  tf2_ros
  geometry_msgs
  sensor_msgs
  urdf
  resource_retriever
  visualization_msgs
  pcl_conversions
  pcl_ros
  filters
  assimp
  TinyXML2
  # bullet  <-- Usually remove this, unless you have a custom bullet ROS package
)

ament_package()
