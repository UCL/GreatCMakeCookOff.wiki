It is sometimes usefull to copy files form one place to another during the compilation stage. For
instance, this makes it possible to create a python package inside the build directory and use it
during testing. The process is to create a dummy target and add files to it:

```cmake
include(TargetCopyFiles)
add_custom_target(mynewtarget)
add_copy_file(mynewtarget thisfile DESTINATION this/directory)

```

A few options are available, as described below:

```
add_copy_file(
   <target>                          -- target name
   [DESTINATION <destination>]       -- Directory where files will be copied
                                        Defaults to current binary directory
   [GLOB <glob>]                     -- A glob to find target files to copy
   [REPLACE <pattern> <replacement>] -- string(REGEX REPLACE) arguments on output filename
   [FILES <list of files>]           -- list of files to copy. Cannot be used with GLOB or ARGN.
   [<list of files>]                 -- list of files to copy. Cannot be used with GLOB or FILES.
)
```