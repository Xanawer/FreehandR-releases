# FreehandR downloads

FreehandR is a coding agent with a native Mac window, a terminal interface and a local browser interface.

**[Get the latest release](https://github.com/Xanawer/FreehandR-releases/releases/latest)** ·
[All versions and release notes](https://github.com/Xanawer/FreehandR-releases/releases)

<a href="https://xanawer.github.io/FreehandR-releases/demo/">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="demo/FreehandR-poster.jpg">
    <img src="demo/FreehandR.webp" width="1120"
         alt="One FreehandR session: diagnose a bug in the terminal, fix it in the Mac app and test it in the browser.">
  </picture>
</a>

[Watch in HD with playback controls and transcript](https://xanawer.github.io/FreehandR-releases/demo/)

## Install with Homebrew (Apple Silicon, macOS 13+)

```sh
brew install --cask Xanawer/apps/freehand-rust
freehandr --version
```

This installs the Mac app and the `freehandr` command. To upgrade, quit the app and run `brew upgrade --cask freehand-rust`.

## Install a specific version or download manually

Choose a version, then download the file for your platform **and `SHA256SUMS`** from that same release.
Use a new folder for each version. The release notes include the exact commands for that build.

| Platform | Download | Installation |
| --- | --- | --- |
| Linux x86-64, glibc 2.35+ | `.tar.gz` | Verify, extract and install `freehandr` in `~/.local/bin`. |
| Apple Silicon, macOS 13+ | `.dmg`, when listed | Verify, open the signed disk image and drag FreehandR to Applications. |

The **Source code** links contain this download page, not an installer. If a release has no DMG,
check earlier releases for a Mac build. The optional Electron workbench isn't bundled.

To upgrade or roll back, quit the app and replace it with the selected version. Back up `~/.freehand`
before downgrading. On Linux, run `freehandr --version` to confirm the installed version.

**Only run FreehandR in projects you trust.** It can run shell commands with your permissions, without
confirmation. Keep the local browser link, session files and credentials private.
