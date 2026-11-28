# Common variables.
cmake_minimum_required  (VERSION 3.16)
project                 (munkres-cpp)
set (munkres-cpp_VERSION_MAJOR 2)
set (munkres-cpp_VERSION_MINOR 0)

add_compile_definitions ($<$<CONFIG:Debug>:DEBUG>)

include_directories (${PROJECT_SOURCE_DIR}/src)
include_directories (${PROJECT_SOURCE_DIR}/src/adapters)

# Sources.
set (
    MunkresCppLib_SOURCES
    ${PROJECT_SOURCE_DIR}/src/munkres.cpp
)

# Headers.
set (
    MunkresCppLib_HEADERS
    ${PROJECT_SOURCE_DIR}/src/matrix.h
    ${PROJECT_SOURCE_DIR}/src/matrix.cpp
    ${PROJECT_SOURCE_DIR}/src/munkres.h

)

option(BOOST_MATRIX_ADAPTER "Build boost::numeric::ublas::matrix adapter" OFF)
if(BOOST_MATRIX_ADAPTER)
    find_package(Boost REQUIRED)
endif()

add_subdirectory(${PROJECT_SOURCE_DIR}/src/adapters)

# Library.
add_library (
    munkres STATIC
    ${MunkresCppLib_SOURCES}
)
target_compile_features (munkres PUBLIC cxx_std_11)
target_compile_options (munkres PRIVATE $<$<CXX_COMPILER_ID:GNU>:-Wall;-Wextra>)

install (TARGETS munkres                DESTINATION lib     PERMISSIONS OWNER_READ OWNER_WRITE GROUP_READ WORLD_READ)
install (FILES ${MunkresCppLib_HEADERS} DESTINATION include/munkres PERMISSIONS OWNER_READ OWNER_WRITE GROUP_READ WORLD_READ)

target_include_directories(munkres INTERFACE ${PROJECT_SOURCE_DIR}/src)
if(BOOST_MATRIX_ADAPTER)
    target_link_libraries(munkres PUBLIC Boost::boost)
endif()

# Binary example
set (MunkresCppBin_SOURCES ${PROJECT_SOURCE_DIR}/examples/main.cpp)
add_executable (munkres.bin EXCLUDE_FROM_ALL ${MunkresCppBin_SOURCES})
target_link_libraries (munkres.bin munkres)
add_custom_target (example)
add_dependencies  (example munkres.bin)

option(MUNKRESCPP_DEVEL_MODE "Configure project in development mode." OFF)
if (MUNKRESCPP_DEVEL_MODE)
    # Enable the ExternalProject_Add directive.
    # Which used for getting external tools for the Project.
    include (ExternalProject)


    # Testing
    enable_testing ()
    add_subdirectory (tests)


    # Benchmarking
    add_subdirectory (benchmarks)


    # Custom target to build everything.
    add_custom_target  (full)
    add_dependencies (
        full
        munkres
        example
        tests
        benchmarks
    )

    # celero needs curses library
    #find_package(Curses)
    #include_directories(${CURSES_INCLUDE_DIR})

    # Static code analyse.
    set (CppCheck_REPORT ${PROJECT_BINARY_DIR}/cppcheck.report)
    add_custom_command (
        OUTPUT  ${CppCheck_REPORT}
        COMMAND cppcheck ${MunkresCppLib_SOURCES} ${MunkresCppBin_SOURCES} -I${PROJECT_SOURCE_DIR}/src -I${PROJECT_SOURCE_DIR} --enable=all --force --inconclusive > cppcheck.report 2>&1
    )
    add_custom_target  (cppcheck DEPENDS ${CppCheck_REPORT})
    set_directory_properties (PROPERTIES ADDITIONAL_MAKE_CLEAN_FILES ${CppCheck_REPORT})
endif (MUNKRESCPP_DEVEL_MODE)
