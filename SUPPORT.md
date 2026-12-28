# RustyTorrent support

For help, email [johnpilon@gmail.com](mailto:johnpilon@gmail.com). Include the operating system, how you installed the app, the version shown in **Help → About RustyTorrent**, what you expected and what happened. Remove private filenames, magnet links, IP addresses, tokens and passwords from screenshots or logs before sharing. Never send your whole profile.

## I installed an update but still see an older version

Choose **File → Exit** first. Opening the app while a window is still running routes you back to that window. Closing a window can also leave the client running in the Windows notification area.

On Debian, Ubuntu or Linux Mint, compare the installed package and the version your shell finds. If you use a VPN launcher, reopen the app through that launcher to keep its network isolation.

```sh
dpkg-query -W rustytorrent
/usr/bin/rustytorrent --version
rustytorrent --version
```

If the package has the right version but the menu still opens an older copy, check your personal launcher and command search path.

```sh
command -v rustytorrent
grep '^Exec=' "${XDG_DATA_HOME:-$HOME/.local/share}/applications/rustytorrent.desktop" 2>/dev/null
```

An older per-user installation can take precedence. If you want to keep using the Debian package, use the original portable folder’s `./install-user.sh --remove` to retire its menu entry and executable. Check the path first. This leaves settings and downloads in place. If you use an AppImage, update the shortcut to open the new file.

## How do I update?

Microsoft Store installations use **Microsoft Store → Downloads**. For direct downloads, see the [installation and update guide](README.md). Keep the same installation method when updating.

On 0.0.27 or later, open **Help → Check for updates**. If your Debian-based desktop does not show a password prompt over remote desktop, choose **Use a terminal for authorization** before **Update now**. If prompted, choose **Install in terminal** or **Copy install command**. Keep the updater open until it verifies the installation.

## A magnet link is waiting for metadata

You can keep searching while the app gets a file list. In 0.0.27, choose **View transfers** to check each pending item. The folder picker appears when the list is ready unless you turned it off. Choose **Review later** to save your choices and **Review…** in Transfers to continue.

The app needs a reachable peer that has the file list. Check the network adapter and VPN connection, then check whether the torrent has active peers. You can cancel the lookup and try later. A .torrent file from the original distributor already contains the file list.

[Privacy policy](PRIVACY.md)
