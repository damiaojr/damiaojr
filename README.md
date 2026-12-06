# damiaojr

Linux desktop tooling and shell plugins for [Omarchy](https://omarchy.org/).

## Omarchy Plugins

### [TunnelBear VPN](https://github.com/damiaojr/omarchy-tunnelbear)

Shell bar widget and keyboard-driven panel for connecting to TunnelBear OpenVPN servers via NetworkManager (`nmcli`).

- Live connection and country indicator
- 44 bundled server profiles with instant keyboard filtering
- Automatic rollback on failed switch
- Rootless operation and live Omarchy theme integration

```bash
omarchy plugin add https://github.com/damiaojr/omarchy-tunnelbear --enable
omarchy bar put io.github.damiaojr.tunnelbear --section right
```

### [Last.fm Scrobbler](https://github.com/damiaojr/omarchy-lastfm-scrobbler)

Shell bar plugin that scrobbles YouTube Music (or any MPRIS media player) to Last.fm.

- Now Playing updates and automatic scrobbling via MPRIS
- `" - Topic"` artist cleanup and offline retry queue
- In-bar progress panel
- Zero third-party Python dependencies

```bash
omarchy plugin add https://github.com/damiaojr/omarchy-lastfm-scrobbler --enable
```
