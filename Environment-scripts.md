In order to run newly compiled programs in the build directory, it is generally useful to set the `LD_LIBRARY_PATH` (and `DYLD_LIBRARY_PATH` on Macs) to point towards the location of external or internal libraries. To this end, there are two new functions:

```cmake
add_to_ld_path(<PATH>) # Add PATH to a file located in BUILD_DIRECTORY/paths
add_to_py_paths(<PATH>) # Add PATH to file located in BUILD_DIRECTORY/paths/pypaths.pth
```

```cmake
create_environment(
  [PATH <path/to/script>]            # Name of the script to create
                                     # Defaults to envscript.sh
  [EXECUTABLE <path/to/executable>]  # An executable to ... execute
  [WORKING_DIRECTORY <wd>]           # A directory to navigate to before execution
  [PYTHON]                           # Also changes PYTHONPATH
)
```