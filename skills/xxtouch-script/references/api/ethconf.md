# ethconf

**Requires XXTouch versions after 20261128.** Supports iOS 9.0 and later.

Read and write saved system network service settings by interface in the current network set. Use the built-in global `ethconf`; `require("ethconf")` also returns the module. The XXTouch process needs permission to write system network preferences.

For settings that follow a Wi-Fi name (SSID), including a saved network that is currently disconnected, use [wificonf](wificonf.md).

## APIs

| Call | Parameters and defaults | Success | Failure |
| --- | --- | --- | --- |
| `ethconf.interfaces()` | No arguments | Array of interface names in current system service order, `nil` | `nil, errMsg` |
| `ethconf.get_config(interface)` | Optional interface name; defaults to `"en0"` | Full saved service configuration table, `nil` | `nil, errMsg` |
| `ethconf.set_config(config)` | Table containing at least one of `IPv4`, `DNS`, or `Proxies` | `true, nil` | `false, errMsg` |

Errors are English strings. For writes, select an interface with `Interface = "en2"` or `Interface = {DeviceName = "en2"}`; omission selects `"en0"`. If multiple services use the same interface name, the last one in current service order is selected.

`interfaces()` lists configured services. `get_config()` reads saved settings; use [device.ifaddrs](device.ifaddrs.md), such as `device.ifaddrs("IPv4")`, to inspect addresses actually assigned to interfaces.

```lua
local config = assert(ethconf.get_config())
assert(ethconf.set_config({
    Interface = config.Interface,
    DNS = {ConfigMethod = "Manual", ServerAddresses = {"192.168.1.53"}},
}))
assert(ethconf.set_config({Interface = config.Interface, DNS = {}}))
```

## Configuration groups

These fields and validation rules also apply to `wificonf.set_config`. Supply at least one group. Omitted groups keep their saved values; supplied groups replace their managed mode fields. Invalid input in any group rejects the entire write. IPv6 interface configuration is not a writable group.

| Group | Supported fields and modes | Explicit `{}` |
| --- | --- | --- |
| `IPv4` | `ConfigMethod = "DHCP"` with optional string `DHCPClientID`; `"Manual"` with nonempty, equally sized string arrays `Addresses` and `SubnetMasks`, plus optional `Router`; `"BOOTP"` also accepts `"BootP"`. Addresses and router must be IPv4, and subnet masks must be contiguous. | Restore DHCP |
| `DNS` | `ServerAddresses` accepts IPv4 and IPv6 address strings; optional string `DomainName` and string array `SearchDomains`. Manual DNS requires at least one server; `ConfigMethod = "Manual"` is optional. `ConfigMethod = "Automatic"` restores automatic DNS. | Restore automatic DNS |
| `Proxies` | Manual HTTP/HTTPS proxies, an HTTP(S) PAC URL, or disabled proxies; see below. `ExceptionsList` is an array of strings and is preserved when omitted, including when switching modes. | Disable proxies while preserving stored credentials and exceptions |

```lua
assert(ethconf.set_config({
    Interface = "en2",
    IPv4 = {
        ConfigMethod = "Manual",
        Addresses = {"192.168.50.20"},
        SubnetMasks = {"255.255.255.0"},
        Router = "192.168.50.1",
    },
    DNS = {ServerAddresses = {"192.168.50.53"}},
}))
```

Use addresses appropriate for the selected network. The interface must already have a configured system service.

## Proxy settings and credentials

Enable a manual HTTP proxy with `HTTPEnable = 1`, `HTTPProxy`, and `HTTPPort`. HTTPS uses `HTTPSEnable`, `HTTPSProxy`, and `HTTPSPort`. Supply a host name or IP address without a URL scheme, path, or embedded credentials. Ports are integers from 1 to 65535. Enable flags accept booleans or `0` / `1`.

```lua
assert(ethconf.set_config({
    Interface = "en0",
    Proxies = {
        HTTPEnable = 1, HTTPProxy = "proxy.example.com", HTTPPort = 3128,
        HTTPSEnable = 1, HTTPSProxy = "proxy.example.com", HTTPSPort = 3128,
        HTTPProxyUsername = "alice",
        HTTPProxyPassword = "example password:@",
    },
}))
```

Nonempty `HTTPProxyUsername` and `HTTPProxyPassword` enable authentication. The same credentials are saved for each enabled HTTP and HTTPS endpoint, even when their hosts or ports differ. Pass the password as literal text, including Unicode, spaces, colons, and `@`; do not URL-encode it.

`HTTPProxyPassword` is write-only and stored in the system keychain. `get_config()` can return `HTTPProxyUsername` and `HTTPProxyAuthenticated`, but never the password. Omitting the password preserves stored credentials. To change a password, read the proxy group, assign the new password, and submit it with its endpoint and username:

```lua
local proxy = assert(ethconf.get_config("en0")).Proxies
proxy.HTTPProxyAuthenticated = true
proxy.HTTPProxyPassword = "replacement password"
assert(ethconf.set_config({Interface = "en0", Proxies = proxy}))
```

To clear saved authentication, retain the manual proxy host, port, and username in the read-back group, set `HTTPProxyAuthenticated = false`, and submit it without a password. An empty password is invalid. To disable the proxy temporarily while keeping credentials, submit `Proxies = {}` instead.

Credentials are shared by proxy protocol, host, port, and username across interfaces and SSIDs. Changing a password, switching accounts, or explicitly clearing authentication at the same endpoint can affect other configurations using the old credentials. Supply credentials for a new endpoint or account when needed.

For PAC, supply an HTTP or HTTPS URL. `ProxyAutoConfigEnable = 1` is optional when the URL is present; PAC mode disables the manual HTTP/HTTPS settings.

```lua
assert(ethconf.set_config({
    Interface = "en0",
    Proxies = {ProxyAutoConfigURLString = "https://proxy.example.com/proxy.pac"},
}))
```

## Saved settings and runtime behavior

The system saves preferences before applying them. A failure whose message starts with `configuration saved but not applied` means the write was saved; read it back with `get_config()` and resubmit the same configuration to retry applying it.

iOS can cache successful proxy credentials. After a password change, a first request may still use the old password and receive `407`; a later request may use the new one. Clearing a keychain entry does not guarantee that already cached credentials disappear immediately.

The iOS Wi-Fi details page prefers configuration saved for the current SSID. On some firmware, its fallback to interface settings leaves the proxy port and password fields blank even when `get_config()` and actual proxy traffic are correct. Use [wificonf](wificonf.md) when the settings should belong to that Wi-Fi network. Fully close and reopen Settings after saving; secure password fields may appear blank in screenshots even when the on-device field displays dots.
