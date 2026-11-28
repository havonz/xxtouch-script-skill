# wificonf

**Requires XXTouch versions after 20261128.** Bundled with the arm64 main library; supports iOS 9.0 and later.

Read and write saved IPv4, DNS, and proxy settings by Wi-Fi name (SSID). Use the built-in global `wificonf`; `require("wificonf")` also returns the module. For settings selected by interface in the current network set, use [ethconf](ethconf.md).

## APIs

| Call | Parameters and defaults | Success | Failure |
| --- | --- | --- | --- |
| `wificonf.networks()` | No arguments | Sorted array of saved SSID strings with duplicates removed, `nil` | `nil, errMsg` |
| `wificonf.get_config(ssid)` | Optional SSID string; omission selects the currently connected Wi-Fi | Configuration table, `nil` | `nil, errMsg` |
| `wificonf.set_config(config)` | Table with optional `SSID` and at least one of `IPv4`, `DNS`, or `Proxies`; omission of `SSID` selects the currently connected Wi-Fi | `true, nil` | `false, errMsg` |

Errors are English strings. Select a network with a nonempty SSID string, not `Interface`. A saved but disconnected SSID is valid. A network that is neither saved nor connected returns an error, as does omitting the SSID when Wi-Fi is disconnected.

Writing a disconnected network only saves its settings. It keeps the current connection and applies the target settings when the device later connects to that SSID.

## Read-back fields

| Field | Meaning |
| --- | --- |
| `SSID` | Selected Wi-Fi name |
| `HasCustomConfig` | Boolean indicating whether that SSID has its own configuration; `false` means it inherits defaults |
| `IPv4`, `DNS`, `Proxies` | Saved configuration groups; proxy passwords are omitted |

The first write creates a dedicated configuration using the existing IPv4, IPv6, DNS, and proxy settings as its baseline, then updates the supplied groups. Creating it for the current Wi-Fi can renew the DHCP lease and change the device's LAN address.

## Configure a saved Wi-Fi network

Use [ethconf's configuration fields](ethconf.md#configuration-groups) and [proxy authentication rules](ethconf.md#proxy-settings-and-credentials). Replace `"Office Wi-Fi"` with an SSID already saved on the device.

```lua
local wifi = require("wificonf")
for _, ssid in ipairs(assert(wifi.networks())) do
    print(ssid)
end

local ssid = "Office Wi-Fi"
assert(wifi.set_config({
    SSID = ssid,
    DNS = {ServerAddresses = {"192.168.1.53"}},
    Proxies = {
        HTTPEnable = 1, HTTPProxy = "proxy.example.com", HTTPPort = 3128,
        HTTPSEnable = 1, HTTPSProxy = "proxy.example.com", HTTPSPort = 3128,
        HTTPProxyUsername = "alice",
        HTTPProxyPassword = "example password:@",
    },
}))
local saved = assert(wifi.get_config(ssid))
print(saved.SSID, saved.HasCustomConfig, saved.Proxies.HTTPPort)
```

## Update and reset

Omitted groups keep their saved values. Invalid input in any group rejects the entire write. `IPv4 = {}` restores DHCP, `DNS = {}` restores automatic DNS, and `Proxies = {}` disables proxies while preserving stored credentials and exceptions. Resetting all three groups retains the SSID's dedicated configuration record.

```lua
-- Omit SSID to restore automatic DNS only for the current connection.
assert(wificonf.set_config({DNS = {}}))

assert(wificonf.set_config({
    SSID = "Office Wi-Fi",
    IPv4 = {}, DNS = {}, Proxies = {},
}))
```

`HTTPProxyPassword` is write-only. Writing back a configuration from `get_config()` retains the password when the endpoint and account are unchanged. Supply a new password when needed for a different endpoint or account. Credentials for the same proxy protocol, host, port, and username are shared across SSIDs and interfaces; clearing or changing them can affect other configurations. To clear credentials, submit the read-back manual proxy group with `HTTPProxyAuthenticated = false` and no password, keeping its host, port, and username.

For the current Wi-Fi, preferences are saved before they are applied. If an error starts with `Wi-Fi configuration saved but not applied`, inspect `get_config(ssid)` and resubmit the configuration to retry applying it.

The iOS Wi-Fi details page reads the SSID's dedicated configuration, including manual proxy port and authentication account. Fully close and reopen Settings to refresh its display. See [proxy caching and Settings display behavior](ethconf.md#saved-settings-and-runtime-behavior).
