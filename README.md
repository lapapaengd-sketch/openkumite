# OpenKumite

A 3D fighting game engine in Rust. It runs natively (`wgpu` + `winit`), in the browser (WebAssembly), and on Android, with local multiplayer and online rollback netplay.

OpenKumite is an original clean-room engine inspired by the mechanics and feel of classic 3D arcade fighters such as Tekken, rather than a decompilation or 1:1 recreation of any existing game.

| Path | What it is |
|---|---|
| `app/` | `openkumite`, the main application: windowing, frame loop, input, menus, HUD, modes, saves, replays, online rooms, debug tools |
| `crates/kumite_catalog/` | Game IDs, pack IDs, and rules for resolving installed content |
| `crates/kumite_packs/` | Manifest checks, runtime file checks, and content pack installation |
| `crates/kumite_sim/` | Deterministic 60 Hz fight simulation driven by JSON game data (no renderer) |
| `crates/kumite_game/` | Fight rules, character state machines, collision, and multi-fighter modes |
| `crates/kumite_assets/` | Content packs, glTF models, animations, audio, and draw commands |
| `crates/kumite_render/` | Shared GPU, surface, scene renderer, palette/post-processing passes, frame capture |
| `crates/kumite_audio/` | Audio output, music and sound effects, reverb, and offline mixing |
| `crates/kumite_fs/` | File reads: local disk natively, web server or browser storage in WebAssembly |
| `crates/kumite_net/` | UDP, WebRTC, room messages, input prediction, rollback, and lockstep sessions |
| `crates/serve/` | Small local web server for the browser build (Range requests, pre-compressed files) |
| `web/` | Browser build: `index.html` and build / compress / serve / preload scripts |
| `fuzz/` | `cargo-fuzz` targets for file and network parsers |
| `vendor/matchbox_socket/` | WebRTC transport with `rustls` and per-peer handshake error handling |
| `vendor/winit/` | Patched `winit` (gamepad stick and d-pad support on Android) |
| `flake.nix` | Nix flake for Linux: package and development shell |
| `check.sh` | Formatting, clippy, tests, `cargo deny`, and fuzzing |

## Assets & Content Packs

On desktop, point OpenKumite at an **asset root** containing `manifest.json` and your fighter/stage packs. OpenKumite checks the following locations in order:

1. `--assets DIR`
2. The `OPENKUMITE_ASSETS` environment variable
3. `assets/` next to the executable
4. Per-OS application data directories:
   - macOS: `.app/Contents/Resources/assets` and `~/Library/Application Support/OpenKumite/assets`
   - Windows: `%APPDATA%\OpenKumite\assets`
   - Linux: `$XDG_DATA_HOME/openkumite/assets` (`~/.local/share`), then `$XDG_DATA_DIRS` (`/usr/local/share`, `/usr/share`)
5. The repository's `assets/`

You can reuse an existing compatible asset root with `openkumite --assets "/path/to/assets"`.

## Running natively

```sh
cargo run --release --bin openkumite
cargo run --release --bin openkumite -- --help     # full command-line reference
```

Supported modes include Arcade, VS, Team Battle, Time Attack, Survival, Practice, Watch CPU, multi-fighter Tag/Brawl (up to 4 players), and Online.

### Nix (Linux)

`flake.nix` builds the engine and `serve` for `x86_64` and `aarch64` Linux. Flakes must be enabled (`experimental-features = nix-command flakes`).

```sh
nix run github:openkumite/openkumite -- --assets DIR   # run without a checkout
nix profile add github:openkumite/openkumite           # install openkumite and serve
nix build                                              # in a checkout: result/bin/openkumite, result/bin/serve
nix develop                                            # toolchain and libraries for check.sh and the browser build
```

On NixOS, add the flake as an input and put `inputs.openkumite.packages.${pkgs.system}.default` in `environment.systemPackages` (or `home.packages`). On other distributions, if a Nix-built binary cannot find the system's GPU driver, launch it through [nixGL](https://github.com/nix-community/nixGL).

### Controls

| | Move | Buttons 1 2 3 4 (LP RP LK RK) | Start |
|---|---|---|---|
| One player | Arrows or WASD | U I J K | Enter |
| VS, player 1 | WASD | F G V B | |
| VS, player 2 | Arrows | `;` `'` `.` `/` (or numpad 4 5 1 2) | |
| Gamepad | D-pad or stick | Face buttons 1–4 | Start (Select = back) |

Tap up/down to sidestep. Standing still or holding back guards highs and mids; crouching guards lows. `Esc` pauses. In multi-fighter modes, **Target** (`Tab` or `O` for P1, `,` or numpad `3` for P2, `R3` on gamepad) cycles lock-on between opponents. Keys and pad buttons can be rebound in Options.

### Debug and testing

`F1` debug panel, `F2` pause, `F3` step frame, `F4` hit volumes, `F5` reset round, `F6`/`F7` recording and P2 behaviour, `F8` free camera, `F9` infinite health, `F10` video statistics, `F12` screenshot, `-` / `=` speed, `M` sound.

Useful flags:

```sh
openkumite --fight --models A,B --stage N        # straight into a free fight
openkumite --shot out.png --frames 120           # headless screenshot
openkumite --screen select --shot select.png     # render a menu screen
openkumite --keys "30:start,60:b1,400:shot" --quit-after 600   # scripted run
openkumite --replay latest --shot out.png --frames 600 --keys "400:right"   # seek in a replay
openkumite --mode vs --ai 1,2 --ai-style 1:rushdown,2:random   # CPU-controlled seats
```

Headless example tools live in `crates/kumite_game/examples/` (`cpu_match`, `trace`, `ko_trace`, etc.).

## Android build

The Android renderer tries Vulkan first and falls back to OpenGL ES if setup fails. The selected GPU and backend appear in `adb logcat -s openkumite`.

`sh packaging/android/build.sh` builds `target/android/openkumite.apk` for `arm64` devices (requires `ANDROID_HOME`, `ANDROID_NDK_HOME`, `cargo-ndk`, and a JDK). Play with on-screen touch controls or a gamepad. For development, `adb push <assets> /sdcard/Android/data/io.github.openkumite/files/` copies an asset root directly into place.

## Browser build

```sh
sh web/build.sh          # wasm + JS glue into web/pkg (installs wasm-bindgen-cli on first use); --fast for a quicker build
sh web/serve.sh          # http://127.0.0.1:8770/ ; `sh web/serve.sh 8080 --bind 0.0.0.0` for a LAN
```

On Windows, `web\build.bat [--fast]` does the same (compressed copies come from `web\compress.ps1`: gzip, and brotli under PowerShell 7); serve with `cargo run --release -p serve -- 8770 web`.

`web/serve.sh` links `web/assets` to `OPENKUMITE_ASSETS` (or `../assets`). `sh web/make_preload.sh` regenerates `web/preload.json`, the files fetched before the first screens show.

The browser build stores packs in the origin-private file system (OPFS) and supports PWA installation (`web/sw.js`) for offline use.

## Online play

Players meet in a room on a [matchbox](https://github.com/johanhelsing/matchbox) signalling server and connect over WebRTC; matches use rollback netcode (`ggrs`). The room's creator hosts it, with up to four players.

```sh
openkumite --online ROOM [--signal ws://HOST:PORT] [--name NICK] [--locals 1|2] [--host-room]
```

Without `--signal`, a local `matchbox_server` on port `3536` is used.

For direct UDP on a LAN, run `openkumite --host 7000` on the host and `openkumite --join HOST_IP:7000` on other devices (add `--locals 2` to share a device).

## Saves

Records, unlocks, and settings are kept as JSON in the system's application data folder (macOS `~/Library/Application Support/OpenKumite`, Windows `%APPDATA%\OpenKumite`, Linux `$XDG_DATA_HOME/openkumite`), or in local storage in a browser. `OPENKUMITE_SAVE_DIR` overrides the folder.

## Replays & Video Export

Matches are recorded deterministically as compact `.okreplay` files containing the match setup and per-frame inputs (a few KB per match). Replays can be exported, imported, and verified across platforms (macOS, Linux, Windows, and WebAssembly).

Native builds can also render replays off-screen at 60 fps to MP4 (HEVC on macOS, AV1 via `rav1e` elsewhere, with Opus audio):

```sh
openkumite --export-video ID|latest --out FILE.mp4 [--size 1920x1080] [--no-hud] [--free-cam YAW,PITCH,DIST,X,Y,Z]
```

`sh packaging/demo_videos.sh` records headless AI-vs-AI matches and exports them to MP4.

## Development

```sh
sh check.sh commit   # rustfmt, clippy (native, wasm, fuzz) with -D warnings, tests
sh check.sh push     # the above and cargo deny (default)
sh check.sh all 60   # the above and every fuzz target for 60 s each
```

Code rules (workspace lints): no `unsafe` (except macOS haptics FFI), and no `unwrap` / `expect` / `panic!` on untrusted external input (files or network packets).

## License

OpenKumite's code is licensed under the [MIT licence](LICENSE-MIT).
See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for vendored code.
