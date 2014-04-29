# Options
* CMAKE_BUILD_TYPE should be "Release"
* USE_PNG should be On
* USE_OGGVORBIS should be On

# Files to package
## Windows (32/64)
* openomf.exe
* SDL2.dll
* OpenAL32.dll
* README.md
* LICENSE
* "resources/" directory (empty)
* "plugins/" directory (empty)

## Debian (32/64)
Just run `cpack ..`, that should make a good enough package for now.
