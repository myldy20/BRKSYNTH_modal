cmake_minimum_required(VERSION 3.20)
project(BRKSYNTH_modal VERSION 1.0.0 LANGUAGES CXX)

include(GNUInstallDirs)

option(BRKSYNTH_MODAL_ENABLE_VECTOR "Enable architecture-specific four-lane modal kernels" ON)

add_library(brksynth_modal STATIC
    src/brk_modal.cpp
    src/brk_modal_quality.cpp
    src/brk_modal_auto_quality.cpp
)
add_library(BRKSYNTH::modal ALIAS brksynth_modal)

target_include_directories(brksynth_modal
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
)
target_compile_features(brksynth_modal PUBLIC cxx_std_17)

if(BRKSYNTH_MODAL_ENABLE_VECTOR)
    target_compile_definitions(brksynth_modal PRIVATE BRK_MODAL_ENABLE_VECTOR=1)
else()
    target_compile_definitions(brksynth_modal PRIVATE BRK_MODAL_ENABLE_VECTOR=0)
endif()

target_compile_options(brksynth_modal PRIVATE
    $<$<CXX_COMPILER_ID:GNU,Clang>:-Wall -Wextra -Wpedantic>
)

set_target_properties(brksynth_modal PROPERTIES
    OUTPUT_NAME brksynth_modal
    POSITION_INDEPENDENT_CODE ON
)

install(TARGETS brksynth_modal
    EXPORT BRKSYNTHModalTargets
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
)
install(DIRECTORY include/ DESTINATION ${CMAKE_INSTALL_INCLUDEDIR})
install(EXPORT BRKSYNTHModalTargets
    FILE BRKSYNTHModalTargets.cmake
    NAMESPACE BRKSYNTH::
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/BRKSYNTH_modal
)
