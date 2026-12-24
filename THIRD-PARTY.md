# Open-source components in DT Connect

DT Connect is © DataCraft. Its installers and its browser extension also carry the open-source programs and data below, each under its own license. The engines run as separate programs the app starts; their source is at the upstream projects linked here, at the release each DT Connect version was built from.

| Component | Used for | License | Source |
| --- | --- | --- | --- |
| Xray-core | VLESS, VMess, Trojan, Shadowsocks, Hysteria 2, WireGuard | MPL-2.0 | https://github.com/XTLS/Xray-core |
| sing-box | The system-wide tunnel on Windows, Linux and macOS | GPL-3.0-or-later | https://github.com/SagerNet/sing-box |
| Wintun | sing-box's network adapter on Windows | Wintun prebuilt binaries license | https://www.wintun.net |
| OpenVPN | OpenVPN connections (Windows and Android builds) | GPL-2.0 with the OpenSSL linking exception | https://github.com/OpenVPN/openvpn |
| TAP-Windows6 | OpenVPN's adapter on Windows | GPL-2.0 | https://github.com/OpenVPN/tap-windows6 |
| ovpn-dco-win | OpenVPN's fast adapter on Windows | see upstream | https://github.com/OpenVPN/ovpn-dco-win |
| WireGuard for Windows (wireguard.exe, wg.exe, with WireGuardNT) | WireGuard on Windows | MIT; WireGuardNT's prebuilt driver under WireGuard LLC's binary license | https://git.zx2c4.com/wireguard-windows · https://git.zx2c4.com/wireguard-nt |
| OpenSSL | OpenVPN's cryptography on Android | Apache-2.0 | https://github.com/openssl/openssl |
| LZ4, LZO | OpenVPN compression on Android | BSD-2-Clause, GPL-2.0 | https://github.com/lz4/lz4 · https://www.oberhumer.com/opensource/lzo/ |
| hev-socks5-tunnel | Android's tunnel to Xray | MIT | https://github.com/heiher/hev-socks5-tunnel |
| Electron | The desktop app | MIT | https://github.com/electron/electron |
| ZXing | QR code scanning on Android | Apache-2.0 | https://github.com/zxing/zxing |
| ws | The app's local connection to the browser extension | MIT | https://github.com/websockets/ws |
| React, React DOM | The windows of the app and the extension | MIT | https://github.com/facebook/react |
| AdAway default blocklist, by Kicelo, Dominik Schuermann and contributors | Ad and tracker sites in the extension (names merged and left out, companies added) | CC BY 3.0 | https://github.com/AdAway/adaway.github.io |
| Scam Blocklist by DurableNapkin | The dangerous sites the extension starts with | MIT | https://github.com/durablenapkin/scamblocklist |
| Vazirmatn | Persian font | OFL-1.1 | https://github.com/rastikerdar/vazirmatn |
| Lucide | Icons | ISC | https://github.com/lucide-icons/lucide |
| Natural Earth via world-atlas | The world map | Public domain / ISC | https://github.com/topojson/world-atlas |
| flag-icons | Country flags | MIT | https://github.com/lipis/flag-icons |

The extension replaces its list of dangerous sites every day with public ones it downloads itself, which are not part of the package: HaGeZi's Threat Intelligence Feeds (GPL-3.0, https://github.com/hagezi/dns-blocklists) and abuse.ch's URLhaus (CC0, https://gitlab.com/malware-filter/urlhaus-filter).

The desktop installers carry these license texts in the app's `resources/bin/licenses` folder; each full text is also in the component's repository linked above. For the exact source of a GPL component of a given DT Connect release, ask DataCraft support and it will be provided.
