# Umka Unoffical CMake Port

This branch provides CMake build system support and packaging via CPS. CMake 4.4.2 and later is required, ninja is recommended for building.

Building:

```bash
# You can find options via inspecting options.cmake
cmake -S ${srcdir} -B ${builddir} -G Ninja ${options} -DCMAKE_INSTALL_PREFIX=${install_path}
cmake --build build
cmake --install build
```

Consuming: 

```bash
cmake -S ${srcdir} -B ${builddir} -G Ninja -DCMAKE_PREFIX_PATH=${install_path}
cmake --build build
```

```cmake
find_package(umka)
## Link the library
target_link_libraries($PROJECT PRIVATE umka::c_library)
## Run the interpreter
add_custom_target(run
    COMMAND
        $<TARGET_FILE:umka::interpreter>
        ${CMAKE_CURRENT_SOURCE_DIR}/main.um
    WORKING_DIRECTORY
        ${CMAKE_CURRENT_SOURCE_DIR}
    USES_TERMINAL
)
```
