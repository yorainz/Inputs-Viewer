# Windows 2.2091 compatibility port

This source tree has been updated to target Windows Geometry Dash 2.2091 and Geode SDK 6.0.0.

Changes:
- `mod.json`: Geode minimum changed to 6.0.0; Windows game target changed to 2.2091; mod version set to v1.4.2.
- `CMakeLists.txt`: minimum CMake version raised to 3.25 for the current Geode SDK build system.

This is a source update, not a compiled `.geode` release. It has not been compiled or runtime-tested in this environment because the Geode SDK and Windows build toolchain are not installed here. Build it on Windows with the Geode 6.0.0 SDK, then test in Geometry Dash 2.2091 before treating it as confirmed working.
