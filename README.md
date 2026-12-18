# seamcat-rust — release downloads

Unofficial modified version derived from SEAMCAT (ECC). This repository
contains **release binaries only** — no source code. The source lives in a
private repository. If you use this program, you are responsible for the
modifications, per the upstream licence notice (clause 3.3b/3.3c): this is
an unofficial version, not endorsed by ECC/CE."PT.

## Install (macOS / Linux, Homebrew)

```sh
brew tap itthipatA/seamcat
brew trust itthipatA/seamcat
brew install seamcat-rust
seamcat-rust            # start; UI at http://127.0.0.1:8791
seamcat-rust update     # update to the latest release
brew uninstall seamcat-rust
```

## Install (Windows, Scoop)

```powershell
scoop bucket add seamcat https://github.com/itthipatA/seamcat-rust-releases
scoop install seamcat-rust
seamcat-rust
```

## Manual install (no package manager)

Download the asset for your system from the Releases page, unzip anywhere,
and run `bin/seamcat-rust` (macOS/Linux) or `bin\seamcat-rust.cmd`
(Windows). Put your own `.sws` scenario files in the `workspace/` folder
next to the binary; updates never touch that folder.

Stop the server with Ctrl-C. Port: `SEAMCAT_PORT` (default 8791).
