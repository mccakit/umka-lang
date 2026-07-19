set(sources
    ${CMAKE_CURRENT_SOURCE_DIR}/umka_api.c
    ${CMAKE_CURRENT_SOURCE_DIR}/umka_common.c
    ${CMAKE_CURRENT_SOURCE_DIR}/umka_compiler.c
    ${CMAKE_CURRENT_SOURCE_DIR}/umka_const.c
    ${CMAKE_CURRENT_SOURCE_DIR}/umka_decl.c
    ${CMAKE_CURRENT_SOURCE_DIR}/umka_expr.c
    ${CMAKE_CURRENT_SOURCE_DIR}/umka_gen.c
    ${CMAKE_CURRENT_SOURCE_DIR}/umka_ident.c
    ${CMAKE_CURRENT_SOURCE_DIR}/umka_lexer.c
    ${CMAKE_CURRENT_SOURCE_DIR}/umka_runtime.c
    ${CMAKE_CURRENT_SOURCE_DIR}/umka_stmt.c
    ${CMAKE_CURRENT_SOURCE_DIR}/umka_types.c
    ${CMAKE_CURRENT_SOURCE_DIR}/umka_vm.c)
add_library(umka_lib ${sources})
target_compile_definitions(umka_lib PRIVATE UMKA_BUILD UMKA_EXT_LIBS)
target_include_directories(
    umka_lib
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
        $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>)
if(LINUX)
    target_link_libraries(umka_lib PUBLIC m)
endif()
add_custom_command(
    TARGET umka_lib
    POST_BUILD
    COMMAND
        ${CMAKE_COMMAND} -E copy $<TARGET_FILE:umka_lib>
        ${CMAKE_CURRENT_BINARY_DIR})

add_executable(umka_exe)
set_target_properties(
    umka_exe
    PROPERTIES
        BUILD_RPATH "$ORIGIN:$ORIGIN/../lib" INSTALL_RPATH
        "$ORIGIN:$ORIGIN/../lib")
target_sources(umka_exe PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/umka.c)
target_compile_definitions(umka_exe PRIVATE UMKA_BUILD UMKA_EXT_LIBS)
target_link_libraries(umka_exe PRIVATE umka_lib)

install(
    TARGETS umka_lib
    EXPORT umka-targets
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR})

install(
    PACKAGE_INFO umka
    EXPORT umka-targets
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cps/umka)

file(GLOB UMKA_PUBLIC_HEADERS
    "${CMAKE_CURRENT_SOURCE_DIR}/*.h"
)
install(
    FILES ${UMKA_PUBLIC_HEADERS}
    DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/umka
)
