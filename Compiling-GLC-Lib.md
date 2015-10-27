### Building GLC for QT 5.5 or higher (Current versions 3dregpoui)
1. Clone a [3D Repo fork of GLC Lib](https://github.com/3drepo/GLC_lib)
2. Switch to tag `Version_3_0_0`
3. Compile using Qt 5.5.0 or higher.
(Note: You may run into compilation issues if the GLC library lives in a path that has spaces.)

### Building GLC for QT 5.4 or older (Some old revision of 3drepogui)
1. Clone a [3D Repo fork of GLC Lib](https://github.com/3drepo/GLC_lib)
2. Switch to tag `Version_2_5_1`
3. Compile using Qt 5.4.2 or older. Note that from Qt 5.5 onwards there is a shift to dynamic OpenGL and Angle selection which is currently unsupported by GLC Lib.