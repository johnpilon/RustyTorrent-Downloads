# RustyTorrent privacy policy

Effective December 28, 2026

RustyTorrent is a desktop BitTorrent client published by 2188354 Alberta Inc. It runs on your computer without a RustyTorrent account. The app does not send usage analytics or automatic crash reports to the publisher. We do not sell your personal information.

## What other computers can see

BitTorrent is a public file-sharing protocol. When you add a magnet link, request metadata, download or seed, other peers, trackers and distributed hash table nodes may learn your network address, port, torrent identifier, client information and transfer status. Peers can request pieces of files you share. Uploads may continue after a download finishes. Protocol encryption does not make your activity anonymous.

Depending on your settings, RustyTorrent may contact local devices for peer discovery and port mapping, DNS resolvers to look up network names, and public network endpoints or your gateway to measure latency. These services can see the address making the request. You can adjust discovery, proxy, network adapter and Automatic mode settings, pause transfers, stop seeding or exit the application. A VPN or proxy has its own privacy practices.

## Searches, feeds and downloads

Search terms go to the sources you enable when you run a search. You can review, disable or remove sources in Search → Sources. Optional catalog and plugin requests contact GitHub and the hosts of the plugins you choose. Starting with 0.0.27, source setup uses the system connection even when the selected torrent VPN is disconnected. This includes browsing, installing and updating plugins and testing a feed. These services can see your connection address. Testing a feed sends the API key you provide to that feed. Searches and torrent downloads still use the selected adapter settings. In earlier desktop releases, Internet Archive was enabled initially and opening Sources could refresh the catalog automatically. Python plugins run locally with your user permissions and may contact other services. Only install plugins you trust.

Web seeds, RSS subscriptions and URLs you open contact the relevant servers. Feeds can refresh in the background. These services may receive your address, requested URL, search terms and credentials you supply. Disable refresh or remove a feed to stop its automatic requests.

Microsoft handles Store installation and updates under the [Microsoft Privacy Statement](https://privacy.microsoft.com/privacystatement). Direct-download editions contact GitHub when you check for updates. Starting with version 0.0.25, you can enable **Settings → Interface → Check for updates on startup**. This option is off by default. When enabled, RustyTorrent checks once per launch. Starting with 0.0.27, checks and downloads use the system connection and respect the configured proxy. This can expose your regular IP address to GitHub even if torrent transfers are waiting for a VPN. Earlier versions use the selected network adapter and proxy settings. GitHub receives the app version and network request details, including the address making the request. The check sends no torrent list, file paths or search terms. You choose whether to download an update. Downloads and these public help pages are hosted by GitHub under its [privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## Local storage and control

Settings, torrent metadata, file paths, progress, search sources, feeds, logs, recovery copies and network statistics can be stored in your profile. They are used to run the app, resume transfers and troubleshoot problems. Treat this folder as sensitive. Some configuration files can include access keys or private URLs in plain text. Protect the profile with your operating system account permissions. Anyone with access to it or to your backups may be able to read it.

You can remove individual transfers and choose whether to keep downloaded files. Profile data may remain after removal or uninstall. To clear local data, exit RustyTorrent, back up anything you want to keep and remove the relevant profile and backup files. Downloaded files in other locations are separate. Review custom profile folders carefully because they can contain downloads. Deleting local data does not erase information other participants or services already received.

## Contact and requests

Diagnostic bundles are created locally on request. Review them before sharing. If you email support, the publisher and its email provider receive your address and the information you send. We use it to respond and investigate your request. Contact [johnpilon@gmail.com](mailto:johnpilon@gmail.com) to ask about access, correction or deletion of information you sent to us, or to report a privacy concern. We cannot remove data from other peers or independent services.
