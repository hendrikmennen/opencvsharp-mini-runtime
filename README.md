# OpenCvSharp 4 Runtime for OneWare Studio

Includes all modules needed for OneWare

## Packages

Two variants are published for every `win`/`osx`/`ubuntu.24.04` × `x64`/`arm64` target:

| Package | OpenCV modules |
| --- | --- |
| `OneWare.OpenCvSharp4.runtime.<os>-<arch>` | `core`, `imgproc`, `video`, `videoio` |
| `OneWare.OpenCvSharp4.extended.runtime.<os>-<arch>` | the above plus `features2d`, `flann`, `calib3d` |

Use the `extended` package when you need feature detection/matching
(`SIFT`, `ORB`, `BFMatcher`, `FlannBasedMatcher`) or `findHomography`.
Only install one variant per application — both provide `OpenCvSharpExtern`.
