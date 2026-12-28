# RustyTorrent support

For help, email [johnpilon@gmail.com](mailto:johnpilon@gmail.com). Include the operating system, how you installed the app, the version shown in **Help → About RustyTorrent**, what you expected and what happened. Remove private filenames, magnet links, IP addresses, tokens and passwords from screenshots or logs before sharing. Never send your whole profile.

## I installed an update but still see an older version

Choose **File → Exit** first. Opening the app while a window is still running routes you back to that window. Closing a window can also leave the client running in the Windows notification area.

On Debian or Ubuntu, check the installed package and launch it directly.

```sh
dpkg-query -W rustytorrent
/usr/bin/rustytorrent --version
/usr/bin/rustytorrent
```

If this opens the right version but the menu still opens an older copy, check your personal launcher and command search path.

```sh
command -v rustytorrent
grep '^Exec=' "${XDG_DATA_HOME:-$HOME/.local/share}/applications/rustytorrent.desktop" 2>/dev/null
```

An older per-user installation can take precedence. If you want to keep using the Debian package, use the original portable folder’s `./install-user.sh --remove` to retire its menu entry and executable. Check the path first. This leaves settings and downloads in place. If you use an AppImage, update the shortcut to open the new file.

## How do I update?

Microsoft Store installations use **Microsoft Store → Downloads**. For direct downloads, see the [installation and update guide](README.md). Keep the same installation method when updating.

## A magnet link is waiting for metadata

The app needs a reachable peer that has the file list. Check the network adapter and VPN connection, then check whether the torrent has active peers. You can cancel the lookup and try later. A .torrent file from the original distributor already contains the file list.

[Privacy policy](PRIVACY.md)
