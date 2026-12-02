# Worktree Manager

Worktree Manager shows the linked checkouts of a Git repository in one window. Add a repository once to see which branch each worktree has checked out, where it lives on disk, and whether it has local changes.

**Original application by nino (Nino Annighoefer) and the [upstream Worktree Manager contributors](https://github.com/nino/worktree-manager).** This independently maintained edition adds a GTK menu fix for WSLg and installation instructions for Ubuntu on WSL2. It is based on [upstream revision d1ad48b](https://github.com/nino/worktree-manager/tree/d1ad48b89e2036353d27039c5d4a1025a13b41a2).

## What you can do

The repository model, Git operations, native interfaces and configuration come from upstream.

- Group worktrees by repository. See branch names, paths, staged and unstaged changes, untracked files, and ahead/behind indicators.
- Create worktrees from new or existing branches, switch branches, push, or pull with fast-forward checks. Removing a dirty worktree requires additional confirmation.
- Open a checkout in an editor, terminal, or file manager. The app watches for changes made outside its window.
- Search from the keyboard and keep repository settings across launches.

## Platform support

| Environment | Implementation and verification |
| --- | --- |
| Ubuntu 24.04 under WSL2 with WSLg | Verified Linux release build with GTK 4.14.5. The Windows Start menu shortcut launched the Linux GUI without a terminal. |
| Linux desktop | Inherited GTK 4 backend. The Linux suite also ran under Xvfb. A separate physical Linux desktop was not tested for this edition. |
| macOS | Inherited native AppKit implementation. The upstream project distributes macOS builds. This edition has not verified or published a macOS build. |
| Native Windows | Inherited Win32 implementation. This edition has not verified a native Windows build. The verified Windows launcher uses WSLg. |

### WSLg hamburger menu fix

The original GTK menu button requested a popup anchored to the button. On WSLg the popup could appear far from the app. Minimizing the parent left the menu visible as a separate Windows surface. Switching to the X11 backend under WSLg also reproduced the orphan.

On the standard WSLg displays, this edition draws the dropdown inside the application window, directly below its hamburger button. It uses the existing menu model, actions, enabled states and shortcut bindings. Other displays continue to use GTK’s native menu button. Verification on WSLg covered outside click, Escape, a second button click, item selection, moving, minimizing and closing the window, plus Find, Select All, Ctrl+F, F10 and Ctrl+W.

## Build and install on Linux or WSL2

Use stable Rust with Cargo, Git 2.36 or later, a C build toolchain, pkg-config and GTK 4.14 or later with development headers. On WSL2, use a distribution with WSLg GUI support. Run the Linux commands below **inside the distribution**.

On Ubuntu 24.04, install the native prerequisites. Xvfb and xauth are used by the test suite. curl and Python 3 are used by the optional icon and shortcut steps.

```sh
sudo apt-get install build-essential pkg-config libgtk-4-dev git xvfb xauth curl python3
```

Install stable Rust using [rustup](https://rustup.rs/) if needed. Check the toolchain and GTK installation, then build from the committed lockfile. Two Cargo jobs keep the build usable alongside other work.

```sh
rustup toolchain install stable
cargo +stable --version
git --version
pkg-config --atleast-version=4.14 gtk4 && pkg-config --modversion gtk4
git clone https://github.com/stevenaustenlynn/worktree-manager.git
cd worktree-manager
env -u POSTHOG_KEY -u POSTHOG_HOST cargo +stable build --release --locked -j 2
install -Dm755 target/release/worktree-manager "$HOME/.local/bin/worktree-manager"
```

Launch it with `"$HOME/.local/bin/worktree-manager"`. To try an empty profile first, run `WTM_USER_DATA="$(mktemp -d)" "$HOME/.local/bin/worktree-manager"`.

### Linux desktop entry and original icon

The original 256×256 PNG is available directly from the pinned upstream revision. The following installs it for your account after checking its SHA-256 digest. Run this section in Bash.

```bash
(
  set -eu
  icon="$HOME/.local/share/icons/hicolor/256x256/apps/uk.org.plinth.worktree-manager.png"
  download=$(mktemp)
  trap 'rm -f "$download"' EXIT
  curl -fLsS https://raw.githubusercontent.com/nino/worktree-manager/d1ad48b89e2036353d27039c5d4a1025a13b41a2/build/icon.png -o "$download"
  echo "1291f8f791e498485325786d2cd18a80b324ca9f84cd2579990ebf1b7bb5019f  $download" | sha256sum --check
  install -Dm644 "$download" "$icon"
  mkdir -p "$HOME/.local/share/applications"
  cat > "$HOME/.local/share/applications/uk.org.plinth.worktree-manager.desktop" <<DESKTOP
[Desktop Entry]
Type=Application
Name=Worktree Manager
Exec="$HOME/.local/bin/worktree-manager"
Icon=$icon
Terminal=false
Categories=Development;RevisionControl;
DESKTOP
)
```

### Windows Start menu shortcut

Look for **Worktree Manager** in Start. On the verified installation WSLg did not register the per-user desktop entry automatically. The following fallback launches the Linux executable with `wslg.exe` and displays the upstream icon.

First, in **Ubuntu**, wrap the installed PNG in a Windows ICO container. This preserves the original pixels.

```sh
python3 - <<'PY'
from pathlib import Path
import struct

icon = Path.home() / ".local/share/icons/hicolor/256x256/apps/uk.org.plinth.worktree-manager.png"
png = icon.read_bytes()
header = struct.pack("<HHH", 0, 1, 1)
entry = struct.pack("<BBBBHHII", 0, 0, 0, 0, 1, 32, len(png), 22)
icon.with_suffix(".ico").write_bytes(header + entry + png)
PY
```

Then run this in **Windows PowerShell**. Set the distribution name to the one shown by `wsl.exe --list --quiet`. The script creates a per-user shortcut and copies its icon to a persistent Windows directory.

```powershell
$ErrorActionPreference = 'Stop'
$distro = 'Ubuntu'
$linuxHome = (wsl.exe -d $distro -- printenv HOME).Trim()
$wslg = Join-Path $env:ProgramFiles 'WSL\wslg.exe'
if (!(Test-Path $wslg)) { throw "Could not find the WSLg launcher at $wslg" }
$icons = Join-Path $env:LOCALAPPDATA 'Worktree Manager'
$programs = Join-Path ([Environment]::GetFolderPath('Programs')) $distro
New-Item -ItemType Directory -Force -Path $icons, $programs | Out-Null
$ico = Join-Path $icons 'worktree-manager.ico'
$source = "\\wsl.localhost\$distro" + $linuxHome.Replace('/', '\') + '\.local\share\icons\hicolor\256x256\apps\uk.org.plinth.worktree-manager.ico'
Copy-Item -LiteralPath $source -Destination $ico
$link = (New-Object -ComObject WScript.Shell).CreateShortcut((Join-Path $programs 'Worktree Manager.lnk'))
$link.TargetPath = $wslg
$link.Arguments = "-d `"$distro`" --cd `"~`" -- `"$linuxHome/.local/bin/worktree-manager`""
$link.IconLocation = "$ico,0"
$link.Save()
```

## Usage and configuration

1. Choose **Add Repository** and select a local Git checkout. Selecting a linked worktree also resolves to its primary checkout.
2. Expand the repository to inspect its worktrees. Use a row’s controls for Git operations or to open that checkout.
3. Open **Settings** for application preferences, or the repository’s gear for its primary branch and initialization command.

| Setting | Behavior |
| --- | --- |
| Worktrees root | Defaults to `~/.claude-worktrees`. New worktrees are placed below the repository name. |
| Editor command | Defaults to `code`. Use `{path}` in a custom editor command. |
| Primary branch | Detected from `origin/HEAD` when available, then local branch candidates. Can be set per repository. |
| Init command | Optional per-repository command run in a newly created worktree. Empty by default. |
| Copy ignored files | Optional support for the repository’s `.worktreeinclude` rules. Off by default. |
| Profile directory | On Linux, `$XDG_CONFIG_HOME/worktree-manager` or `~/.config/worktree-manager`. Set `WTM_USER_DATA` to choose a separate profile. |

Settings save as you edit. The profile holds the repository list, configuration, cached snapshot and window state.

**Background Git access.** On startup the app checks registered repositories for an `origin` remote and runs `git fetch --prune` in eligible repositories. It waits **8 minutes 43 seconds** after a cycle before running another. Fetching contacts the remote and can update or prune remote-tracking refs. Repositories without `origin` are skipped by this loop.

**Telemetry and feedback.** The build command above unsets both PostHog build variables. This build cannot send error reports or feedback to PostHog. Upstream supports opt-in error reporting in release builds compiled with a key and host. In an enabled build, explicitly sending feedback submits that message independently of the error-reporting preference. Git’s remote traffic is separate.

## Testing and development

Run the locked workspace suite from the checkout. The test profile, Git configuration and temporary repositories are isolated from your normal app profile.

```sh
(
  set -eu
  scratch=$(mktemp -d)
  mkdir -p "$scratch/home" "$scratch/profile" "$scratch/tmp"
  export CARGO_HOME="${CARGO_HOME:-$HOME/.cargo}" RUSTUP_HOME="${RUSTUP_HOME:-$HOME/.rustup}"
  export HOME="$scratch/home" TMPDIR="$scratch/tmp" WTM_USER_DATA="$scratch/profile"
  export GIT_CONFIG_NOSYSTEM=1 GIT_CONFIG_GLOBAL=/dev/null GDK_BACKEND=x11
  env -u POSTHOG_KEY -u POSTHOG_HOST xvfb-run -a cargo +stable test --workspace --locked -j 2
)
```

The verified Ubuntu build passed **260 checks** (245 Rust tests and 15 GTK conformance checks). A separate WSLg smoke test used a disposable repository with linked worktrees and no remote. It verified repository grouping, branch names, paths, clean and untracked status, and persistence across relaunches. The menu and Start menu checks above used the actual WSLg desktop.

For an interactive development run, use `WTM_USER_DATA="$(mktemp -d)" cargo +stable run --locked`. The shared UI lives in `crates/wtm-ui`, Git and persistence in `crates/wtm-core`, and the Linux menu implementation in `crates/wtm-gtk/src/menus.rs`.

## License and credit

The Rust workspace is MIT-licensed. Nino Annighoefer and the original contributors created Worktree Manager. Steven Austen Lynn’s contributions in this edition cover the WSLg compatibility changes and fork documentation. The upstream workspace declares MIT and each of its eight crate manifests inherits that declaration. The original project icon is credited to upstream and linked at its original revision. [MIT license](LICENSE) · [Upstream license declaration](https://github.com/nino/worktree-manager/blob/d1ad48b89e2036353d27039c5d4a1025a13b41a2/Cargo.toml#L8) · [Original project](https://github.com/nino/worktree-manager)
