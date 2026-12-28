# RustyTorrent

A desktop BitTorrent client for Windows, Linux and macOS. RustyTorrent can adjust transfer limits automatically to keep other applications responsive.

**Download directly without a GitHub account.** If you already have RustyTorrent, see [how to check for updates](#check-for-updates-in-the-app).

[Support and troubleshooting](SUPPORT.md) · [Privacy policy](PRIVACY.md)

## Download

Windows and Linux use **[0.0.26](https://github.com/johnpilon/RustyTorrent-Downloads/releases/tag/v0.0.26)**. Both experimental Mac builds use **[0.0.21](https://github.com/johnpilon/RustyTorrent-Downloads/releases/tag/v0.0.21)**. Choose a package below or [install from the command line](#install-from-the-command-line).

| Platform | Download |
| --- | --- |
| Windows 10 or 11 · x64 | [Windows installer (.msi)](https://github.com/johnpilon/RustyTorrent-Downloads/releases/download/v0.0.26/RustyTorrent-0.0.26-windows-x64.msi) · [Portable ZIP](https://github.com/johnpilon/RustyTorrent-Downloads/releases/download/v0.0.26/RustyTorrent-0.0.26-windows-x64.zip) |
| Debian or Ubuntu · x86_64 | [Debian package (.deb)](https://github.com/johnpilon/RustyTorrent-Downloads/releases/download/v0.0.26/rustytorrent_0.0.26-1_amd64.deb) |
| Other Linux · x86_64 | [AppImage](https://github.com/johnpilon/RustyTorrent-Downloads/releases/download/v0.0.26/RustyTorrent-0.0.26-x86_64.AppImage) · [Portable archive (.tar.gz)](https://github.com/johnpilon/RustyTorrent-Downloads/releases/download/v0.0.26/RustyTorrent-0.0.26-linux-x86_64.tar.gz) |
| Apple Silicon · macOS 13+ | [Apple Silicon ZIP](https://github.com/johnpilon/RustyTorrent-Downloads/releases/download/v0.0.21/RustyTorrent-0.0.21-macos-arm64.zip) |
| Intel · macOS 13+ | [Intel ZIP](https://github.com/johnpilon/RustyTorrent-Downloads/releases/download/v0.0.21/RustyTorrent-0.0.21-macos-x86_64.zip) |

The matching `.sha256` text files are listed under **Assets** on each release page. Windows on ARM, 32-bit Windows and Linux on ARM are not packaged.

Windows 10 and 11 x64 users can also install RustyTorrent free from the [Microsoft Store](https://apps.microsoft.com/detail/9NMQQ8QKM4R2). The Store handles updates. New versions appear there after Microsoft approves them.

## First launch

The default **Whichever VPN is connected** setting waits for a VPN before starting transfers and searches. Connect your VPN to resume automatically. To use your regular connection for this session, choose **Continue without VPN**. Select **Remember my choice** only if you want to allow that fallback on future launches. If you previously selected a specific adapter, RustyTorrent keeps that selection.

## Check for updates in the app

Microsoft Store installations use **Microsoft Store → Downloads**. If you see an older version after updating, choose **File → Exit** before reopening the app. [Check which copy is running on Linux](SUPPORT.md#i-installed-an-update-but-still-see-an-older-version).

For direct downloads on Windows and Linux, choose **Help → Check for updates** on 0.0.27 or later. In earlier versions, choose **Help → About RustyTorrent → Check for updates**. No GitHub account, token or GitHub CLI is required.

**On 0.0.23 or 0.0.24**, choose the package that matches your installation and install it manually. Choose **File → Exit** first, then reopen RustyTorrent and confirm the version in About.

**Starting with 0.0.25**, choose **Update now** when a signed update is available for your installation. RustyTorrent downloads the matching package, checks its signature, size and SHA-256, saves transfer progress and reopens your profile after installation. You can cancel during the download. Debian and Ubuntu may ask for permission. If your installation cannot update in place, choose a manual download.

**Settings → Interface → Check for updates on startup** is off by default. Turn it on for a notification when a newer build is available. You choose when to install it. Starting with 0.0.27, updates and source setup can use your system connection while the torrent VPN is disconnected. Update requests honor your configured proxy. GitHub and other services may see your regular IP address. Searches and transfers keep their adapter restrictions.

**No password prompt on Linux?** On Debian, Ubuntu and Mint with 0.0.27 or later, choose **Use a terminal for authorization** before **Update now**. On older versions, exit the app and use the [Debian installation command](#linux-x86_64).

**Upgrading from 0.0.22 or earlier?** Use the download links on this page once. The older updater points to the previous distribution site and may ask you to sign in. You can skip that prompt. Mac users can check this page for new builds.

## Install from the command line

Quit RustyTorrent before upgrading. Expand the instructions for your platform and copy the complete block. Each command downloads a specific release and checks its SHA-256 before installation. If verification fails, stop and check the release page.

### Windows x64

Run the MSI to install for your Windows account. For a portable copy, extract the ZIP and run `rustytorrent.exe`. Windows packages are unsigned and SmartScreen may warn. Keep security protections enabled. A matching checksum confirms the download’s contents. It does not establish publisher identity.

<details>
<summary>Install with PowerShell</summary>

Copy the entire block into PowerShell. It checks the installer before opening it.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $msi = Join-Path $env:TEMP "RustyTorrent-$([guid]::NewGuid()).msi"
    $url = 'https://github.com/johnpilon/RustyTorrent-Downloads/releases/download/v0.0.26/RustyTorrent-0.0.26-windows-x64.msi'
    Write-Host 'Downloading and verifying RustyTorrent...'
    curl.exe --fail --location --silent --show-error --output $msi $url
    if ($LASTEXITCODE -ne 0) { throw "Download failed" }
    $expected = "db3de23b449b9eb564f3f3ffcbd5d0ac07b3abfbe2ca3c4e09ddcc072ab6342c"
    if ((Get-FileHash -LiteralPath $msi -Algorithm SHA256).Hash -ne $expected) { throw "Checksum mismatch" }
    Start-Process msiexec.exe -ArgumentList "/i `"$msi`"" -Wait
}
```

</details>

### Linux x86_64

On Debian or Ubuntu, use the DEB package. For a standalone app, mark the AppImage executable and run it. The portable archive includes an optional per-user installer. Linux needs glibc 2.35 or later, system CA certificates and a graphical desktop.

<details>
<summary>Install on Debian or Ubuntu</summary>

```sh
(
    set -eu
    work=$(mktemp -d)
    cd "$work"
    pkg=rustytorrent_0.0.26-1_amd64.deb
    curl -fL --progress-bar -o "$pkg" "https://github.com/johnpilon/RustyTorrent-Downloads/releases/download/v0.0.26/$pkg"
    printf '%s  %s\n' 'a8f800f5373698bce35a42fe0b475097454775073bd29d822d1f63a72bc4f6b9' "$pkg" | sha256sum -c -
    sudo apt install "./$pkg"
)
```

</details>

<details>
<summary>Install for your Linux account without root access</summary>

```sh
(
    set -eu
    work=$(mktemp -d)
    cd "$work"
    pkg=RustyTorrent-0.0.26-linux-x86_64.tar.gz
    curl -fL --progress-bar -o "$pkg" "https://github.com/johnpilon/RustyTorrent-Downloads/releases/download/v0.0.26/$pkg"
    printf '%s  %s\n' '3abfe989505afda0ca49fa54698bb7eff130da87beeb78441893df080ce4bec3' "$pkg" | sha256sum -c -
    tar -xzf "$pkg"
    ./rustytorrent/install-user.sh
)
```

</details>

### macOS 13 or later

Open **Apple menu → About This Mac**. If it lists an Apple chip, choose **Apple Silicon**. If it lists an Intel processor, choose **Intel**.

Unzip the download and move `RustyTorrent.app` to Applications. These experimental builds use ad hoc signatures and have no Apple notarization. Read the included `README.txt` before opening the app. Magnet links and Finder file associations are not registered automatically. The tray, login startup, native completion notifications and power actions are unavailable.

<details>
<summary>Install from Terminal</summary>

This selects the correct processor and checks the ZIP and app signature. If you are upgrading, quit RustyTorrent and move the previous app out of `~/Applications` first.

```sh
(
    set -eu
    arch=x86_64
    if [ "$(sysctl -n hw.optional.arm64 2>/dev/null)" = 1 ]; then arch=arm64; fi
    name=RustyTorrent-0.0.21-macos-$arch
    dest="$HOME/Applications/RustyTorrent.app"
    if [ -e "$dest" ]; then echo "Move the existing $dest first."; exit 1; fi
    work=$(mktemp -d)
    cd "$work"
    base=https://github.com/johnpilon/RustyTorrent-Downloads/releases/download/v0.0.21
    curl -fLsS -o "$name.zip" "$base/$name.zip"
    case "$arch" in
        arm64) hash=e4b48755540b9daddbfccfbf33c2b740eca9b108a38d88ebb0f4965a44260dd2 ;;
        x86_64) hash=5c0182cb72e1f4577e7937de0565d24ebf65f66c3bbea2d3d0715430dd4b94de ;;
    esac
    printf '%s  %s\n' "$hash" "$name.zip" | shasum -a 256 -c -
    ditto -x -k "$name.zip" .
    codesign --verify --strict "$name/RustyTorrent.app"
    mkdir -p "$HOME/Applications"
    mv "$name/RustyTorrent.app" "$dest"
    open "$dest"
)
```

</details>

## About these downloads

This repository hosts [official packages and release notes](https://github.com/johnpilon/RustyTorrent-Downloads/releases). GitHub automatically creates source archives from this repository’s documentation and licenses. Use the platform downloads above to install the app.

RustyTorrent is available under the [MIT](LICENSE-MIT) or [Apache 2.0](LICENSE-APACHE) license. Each package includes third-party notices.
