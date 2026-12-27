# Anime Player Rust / FFmpeg Engine

Windows desktop player and settings application, with the original AnimeLibrary WPF project.

## Build

A GitHub Actions workflow builds the Windows x64 release binaries and publishes them as a downloadable artifact. Open **Actions → Build Windows → latest run → Artifacts**.

The player loads `libmpv-2.dll` dynamically at runtime; that dependency is not included in this source package and must be placed beside `animeplayer.exe`.

The uploaded project source archive is stored in `.github/source/` as split Base64 parts and reconstructed by the Windows workflow before building.
