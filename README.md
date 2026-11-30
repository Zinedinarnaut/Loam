# Loam

An attempt to run GTA VI on PC.

Loam is a Windows compatibility layer for Xbox Series software. It runs the game's x86-64 code on the host, supplies the console APIs it calls, and translates its GPU work for Direct3D 12.

[Build and run](#build-and-run) · [Benchmarks](#benchmarks) · [Progress](https://zinedinarnaut.github.io/Loam/progress.html) · [Changelog](CHANGELOG.md) · [Architecture](docs/architecture.md) · [Asset policy](docs/asset-policy.md)

## Status

**Nov 30 update.** Three of the four RTX pipeline checks are verified. Defrag’s test shader reused overlapping shared memory in both wave orders on the RTX 5060 Ti. It preserved the expected values across all 256 synthetic lanes. The private CPU fixture also verified that lower-half lanes stay inactive at the upper helper’s entry across all three incoming paths. The in-game scheduler still needs integration. All eight compatible Cascading Shadows dispatches sampled in the Nov 30 startup replay had zero workgroups. [Pipeline details](https://zinedinarnaut.github.io/Loam/progress.html#task-d3d12-pipelines)

[![System libraries](https://zinedinarnaut.github.io/Loam/registry.svg?v=2)](https://zinedinarnaut.github.io/Loam/progress.html#registry) [![Named GFX10 ALU opcode slots](https://zinedinarnaut.github.io/Loam/gfx10-alu.svg?v=3)](https://zinedinarnaut.github.io/Loam/progress.html#shader-opcodes) [![Named GFX10 memory and export opcode slots](https://zinedinarnaut.github.io/Loam/gfx10-memory.svg?v=3)](https://zinedinarnaut.github.io/Loam/progress.html#shader-opcodes) [![Opening scene benchmark](https://zinedinarnaut.github.io/Loam/fps.svg?v=2)](https://zinedinarnaut.github.io/Loam/progress.html#benchmark)

[![Progress map with VOP3, SMEM, and the four RTX shader checks](https://zinedinarnaut.github.io/Loam/status-map.svg?v=13)](https://zinedinarnaut.github.io/Loam/progress.html#status-map)

[Shader opcode details](https://zinedinarnaut.github.io/Loam/progress.html#shader-opcodes) · [Progress history](https://zinedinarnaut.github.io/Loam/progress.html#earlier)

<sub>* System libraries count entries in the [Windows resolver registry](crates/victory-hle/src/modules/mod.rs). Green shader cells are named by the [GFX10 decoder](crates/victory-shader/src/gfx10/mod.rs). Gray cells include reserved values. Each 64-bit alias in VOP3 has its own cell. DXIL translation is tested separately.</sub>

In the Nov 30 RTX replay, three scripted inputs moved the player away from the barred window. The new view stayed lit for more than a minute after the final input, and Windows stayed above its memory reserve. [Playability details](https://zinedinarnaut.github.io/Loam/progress.html#roadmap-details)

**Shader translation.** Synthetic tests cover selected VOP3 and SMEM forms. The tiles track the remaining mission-level checks. [VOP3](https://zinedinarnaut.github.io/Loam/progress.html#task-shader-translation) · [SMEM](https://zinedinarnaut.github.io/Loam/progress.html#task-smem)

## Benchmarks

| Opening prison scene | FPS | Median frame time | P95 frame time | Intervals |
| --- | ---: | ---: | ---: | ---: |
| Movement pulses and new camera view, sparse uploads | 4.23 | 230 ms | 282 ms | 281 |
| Barred-window view, sparse uploads without gap joining | 5.38 | 184 ms | 201 ms | 383 |
| Barred-window view, sparse uploads joining 256-byte gaps | 5.36 | 184 ms | 205 ms | 410 |
| Barred-window view, changed-only buffer uploads (alternating test) | 5.26 | 188 ms | 207 ms | 401 |
| Barred-window view, full buffer uploads (alternating test) | 5.20 | 190 ms | 208 ms | 372 |
| Barred-window view, 1.5 GiB GPU upload budget | 5.15 | 192 ms | 218 ms | 262 |
| Barred-window view, Wide hash (matched test) | 4.97 | 195 ms | 226 ms | 278 |
| Barred-window view, Serial hash (matched test) | 3.21 | 306 ms | 348 ms | 182 |
| Barred-window view, lower-memory preset | 3.28 | 303 ms | 328 ms | 170 |
| Doorway view, serial hash | 3.24 | 304 ms | 330 ms | 269 |
| Bunks view, wide hash with limited texture catch-up | 3.15 | 328 ms | 360 ms | 178 |

**Nov 30 movement test.** The 70-second window starts at the first movement input and contains 66.4 seconds of complete frame intervals. Most of the sample covers the new view after input ended.

**Nov 30 GPU profile.** In a settled 256-frame RTX 5060 Ti sample, game command lists averaged 92.7 ms of GPU time per frame. Measured pipeline ranges totaled 71.8 ms, with the four largest mesh-related ranges totaling 15.1 ms. The measurement uses extra timestamp queries and includes nearby GPU commands between pipeline binds.

**Nov 29 sparse-upload test.** Joining 256-byte gaps cut the median sampled upload range count from 2,940 to about 2,062 per frame. Both settings measured 184 ms median on the same stationary RTX 5060 Ti replay. Each row uses five alternating phases.

**Nov 27 buffer-upload test.** With Wide hashing, the changed-only mode cut sampled card uploads from 107.5 to 46.2 MB per frame. Each upload mode pooled complete frame reports from five phases in the same stationary scene.

The matched hash tests used the same build, stationary view, and Series S settings on an RTX 5060 Ti. The separate GPU upload run rendered the room after movement, then reached the Windows memory reserve. The sustained gameplay target is **33.3 ms per frame (about 30 FPS)**. [Full results](https://zinedinarnaut.github.io/Loam/progress.html#benchmark) · [Benchmark data](site/progress.json)

## Build and run

### Requirements

- **Build on Windows 10 or 11 (x64).** Install Git, Rust via [rustup](https://rustup.rs/), and the **Desktop development with C++** workload with the Windows SDK. [Microsoft C++ Build Tools](https://learn.microsoft.com/en-us/cpp/build/building-on-the-command-line)
- **To run a title,** you need an AVX2 CPU, a Direct3D 12 GPU with Shader Model 6.6 and mesh shaders, and your own Xbox Series title files.

### 1. Build Loam

Open PowerShell and run the following. If you already cloned Loam, start with `rustup toolchain install` from the repository folder.

```powershell
git clone https://github.com/Zinedinarnaut/Loam.git
Set-Location Loam
rustup toolchain install
cargo build --locked --release -p victory
```

The build produces `target\release\victory.exe`, Loam's command-line tool.

For BCPack texture decoding, set `$env:LOAM_BCPACK_TABLES` to the path of a local table file you’re authorized to use, then run the build command again. Keep the file outside the checkout. [Asset policy](docs/asset-policy.md#local-bcpack-tables)

### 2. Check your title executable

Replace the example path with your own Xbox Series executable. Keep it alongside its title files in a folder outside the checkout. The `inspect` command reads the executable and prints its details.

```powershell
$titleExe = 'D:\XboxTitles\Example\Game.exe'
.\target\release\victory.exe inspect $titleExe
```

### 3. Run the title

```powershell
.\target\release\victory.exe run $titleExe --execute --console series-s
```

`--execute` starts the title. `--console series-s` selects the profile used for the benchmark above. The default profile is Series X.

Loam defaults to `%LOCALAPPDATA%\victory\cache` for generated files and `%LOCALAPPDATA%\victory\data` for saves and crash logs. To change those locations, use [victory.example.toml](victory.example.toml) as the template for `victory.toml` and run `.\target\release\victory.exe config` to check the paths.

### Record a benchmark

In PowerShell 7, enable frame logging and run the same scene with a fixed camera. Keep the settings and camera view consistent when comparing runs.

```powershell
$env:VICTORY_FRAME_LOG = '1'
$env:VICTORY_LOG = 'info'
$logPath = Join-Path $env:TEMP "loam-$(Get-Date -Format yyyyMMdd-HHmmss).log"
.\target\release\victory.exe run $titleExe --execute --console series-s 2>&1 |
    Tee-Object -FilePath $logPath
```

After the run, find a `frame times:` line when the camera was steady. Copy its timestamp, including the `Z` or UTC offset, and choose a point with at least 60 seconds of log after it.

```powershell
$start = Read-Host 'Timestamp at the start of the benchmark'
.\scripts\Measure-FrameTime.ps1 -LogPath $logPath -AnchorTimestamp $start -DurationSeconds 60
```

[Runtime notes and debug options](UPSTREAM.md)

## Credits

Loam starts from the work of Marvisak, fxceless, and contributors. [VIctory](https://github.com/Marvisak/VIctory) · [fxceless fork](https://github.com/fxceless/victory-fork) · [GPL-3.0-or-later](LICENSE)
