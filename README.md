# OpenWrt WireGuard Recovery

A small, independent OpenWrt service that keeps a configured WireGuard interface attached to whichever configured netifd uplink currently has an IPv4 default route.

It does not select Wi-Fi networks, know about SSIDs or priorities, or modify wireless configuration. Wi-Fi selection remains the sole responsibility of `openwrt-wifi-failover`.

## Behavior

- Supports an arbitrary ordered list of logical uplink interfaces.
- Detects an uplink only when netifd reports it up with an IPv4 address and default route.
- Starts the target WireGuard interface when it is down.
- Renews the target through netifd when the active uplink, address, gateway, metric, or DNS server changes.
- Uses OpenWrt's `wireguard_watchdog` to re-resolve inactive hostname endpoints.
- Rate-limits full tunnel recovery when handshakes remain stale.
- Stores runtime state only in memory and does not write secrets.

OpenWrt's watchdog scans every active WireGuard interface. This service invokes it only after finding a stale, keepalive-enabled hostname peer on its configured target, which limits but does not change that system-wide behavior.

## Layout

```text
files/etc/config/wireguard-recovery
files/etc/init.d/wireguard-recovery
files/usr/sbin/wireguard-recovery
```

## Configuration

The included UCI configuration is:

```uci
config recovery 'main'
        option enabled '1'
        option interface 'wg0'
        list uplink 'wlan_panda'
        list uplink 'wlan_endeavour'
        option poll_interval '30'
        option stale_handshake '180'
        option recovery_cooldown '30'
        option watchdog '/usr/bin/wireguard_watchdog'
```

All interface names are configuration values. The script contains no `wg0`, Wi-Fi network, SSID, or priority assumptions.

| Option | Meaning |
|---|---|
| `enabled` | Whether procd starts the service. |
| `interface` | Named WireGuard logical interface in `/etc/config/network`. |
| `uplink` | Repeatable named logical interface that may provide the default route. |
| `poll_interval` | Seconds between state checks. |
| `stale_handshake` | Handshake age in seconds before endpoint recovery begins. Keep this at least 180 for OpenWrt's watchdog. |
| `recovery_cooldown` | Minimum seconds between disruptive stale-handshake recoveries. |
| `watchdog` | Path to OpenWrt's endpoint re-resolution helper. |

Uplinks are checked in listed order. Normally only one is up when used with a single-radio Wi-Fi selector.

## Installation

Copy files with SCP rather than entering file contents through a console:

```sh
scp -O files/usr/sbin/wireguard-recovery root@ROUTER:/usr/sbin/wireguard-recovery
scp -O files/etc/init.d/wireguard-recovery root@ROUTER:/etc/init.d/wireguard-recovery
scp -O files/etc/config/wireguard-recovery root@ROUTER:/etc/config/wireguard-recovery
```

Then validate and enable it:

```sh
chmod 0755 /usr/sbin/wireguard-recovery /etc/init.d/wireguard-recovery
chmod 0644 /etc/config/wireguard-recovery
/bin/sh -n /usr/sbin/wireguard-recovery /etc/init.d/wireguard-recovery
/usr/sbin/wireguard-recovery --check
/etc/init.d/wireguard-recovery enable
/etc/init.d/wireguard-recovery start
```

Add the non-UCI files to `/etc/sysupgrade.conf` so they survive sysupgrade. `/etc/config/wireguard-recovery` is preserved with normal OpenWrt configuration.

## Credentials

This project contains no WireGuard keys, Wi-Fi credentials, or endpoint secrets. Configure them locally in OpenWrt's `network` and `wireless` UCI packages. Do not add exported device configuration to this project.

## Verification

```sh
/usr/sbin/wireguard-recovery --check
service wireguard-recovery status
logread -e wireguard-recovery
ifstatus wg0
wg show wg0
```

For a failover test, change the available uplink and verify that the service logs the new logical uplink, renews the configured WireGuard interface, and produces a recent handshake without changing Wi-Fi selection itself.
