# CMake

The easiest way to integrate SwearJar into your CMake project is using the `FetchContent` module. This allows you to just download the code as needed during the configure step and build it alongside your project during the build step.

## C++ Version
SwearJar relies on some language features that can only be found in C++14 and thus you need:

```cmake
set(CMAKE_CXX_STANDARD 14) # Or 17, 20, etc
```

## `FetchContent` configuration
```cmake
# Use the FetchContent module to automatically download SwearJar
include(FetchContent)
FetchContent_Declare(
        SwearJar
        GIT_REPOSITORY https://github.com/pkuehne/swearjar.git
        GIT_TAG        development # Or whatever tag you prefer
        )

# This turns off SwearJar's unit tests and examples
option(SJ_BUILD_TESTS OFF)
option(SJ_BUILD_EXAMPLES OFF)

# Make swearjar libraries available
FetchContent_MakeAvailable(SwearJar)
```

## Which library to use
SwearJar provides two separate libraries. Most people will use the `swearjar` library like so:

```cmake
target_link_libraries(yourprogram swearjar)
```

This includes all the core widgets and components as well as a wrapper for `ncursesw`. 

If you need to specifically exclude `ncursesw`, because you have your own underlying graphics system for example, you can link instead against `swearjarbase` and derive your own implementation class from `CursesInterface`. You should also use `swearjarbase` in your unit tests, if you are writing tests around the UI and how widgets behave.