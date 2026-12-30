# Anime Player Rust / FFmpeg Engine

Windows desktop player and settings application, with the original AnimeLibrary WPF project.

## Source archive

`animeplayer-source.zip` in the repository root holds the full uploaded source package:

- `animeplayer-rs/` — Rust player (`animeplayer.exe`), Rust settings app (`animesettings.exe`) and the original `AnimeLibrary` WPF project
- `thumbnails/` — updated `thumbfast.lua`, its tests and the optional `ap-thumbd` Rsmedia thumbnail helper (Rust)
- `libmpv-build/` — scripts and licenses describing how libmpv/mpv were built (reference only; not compiled in CI)
- `fetch-vapoursynth.ps1` — builds the portable VapourSynth folder

## Build

A GitHub Actions workflow (`.github/workflows/build-windows.yml`) builds everything on `windows-latest` and publishes the portable package as a downloadable artifact. Open **Actions → Build Windows → latest run → Artifacts** and download `animeplayer-windows-x64`.

The workflow extracts `animeplayer-source.zip`, installs every build dependency and bundles every runtime dependency:

| Dependency | How it is provided |
| --- | --- |
| MSVC toolchain, `link.exe`, `rc.exe`, Windows SDK | `ilammy/msvc-dev-cmd@v1` (runner's Visual Studio 2022) |
| Rust stable, `x86_64-pc-windows-msvc` | `dtolnay/rust-toolchain@stable` |
| .NET 10 SDK (AnimeLibrary WPF) | `actions/setup-dotnet@v4` |
| LLVM / `libclang` (bindgen for `rsmpeg`) | runner LLVM, Chocolatey fallback |
| FFmpeg 8.1 shared build (headers, `.lib` import libs, `ffmpeg.exe`, `ffprobe.exe`, DLLs) | pinned `FFmpeg-Builds/FFmpeg-Builds` release asset |
| `libmpv-2.dll`, `mpv.exe` | pinned `zhongfly/mpv-winbuild` release assets |
| MSVC runtime DLLs | copied from the runner's Visual Studio redistributable folder |
| VapourSynth portable runtime | `fetch-vapoursynth.ps1` |

Built and packaged into `artifacts/animeplayer-windows-x64.zip`:

- `animeplayer.exe`, `animesettings.exe` — Rust release builds (resources compiled with `rc.exe`)
- `AnimeLibrary.exe` (+ WPF native DLLs) — self-contained single-file .NET 10 publish
- `ap-thumbd.exe` — optional Rsmedia thumbnail helper, built against FFmpeg 8.1 shared
- `libmpv-2.dll`, `mpv.exe`, `ffmpeg.exe`, `ffprobe.exe` + FFmpeg DLLs, MSVC runtime DLLs
- `portable_config/scripts/thumbfast.lua` and `portable_config/script-opts/thumbfast.conf`
- `vapoursynth-portable/` and `BUILD-INFO.txt`

`animeplayer.exe` loads `libmpv-2.dll` from its own folder at runtime; the package ships it alongside FFmpeg and the other runtime files so it runs without extra installation.
