find_package(Catch2 3 CONFIG REQUIRED)

add_executable(robot_tests
    tests/sample_test.cpp
    tests/RobotTests.cpp
    src/Robot.cpp
)

target_include_directories(robot_tests PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/include)

target_link_libraries(robot_tests PRIVATE Catch2::Catch2WithMain)

add_test(
    NAME robot_tests
    COMMAND robot_tests
)
