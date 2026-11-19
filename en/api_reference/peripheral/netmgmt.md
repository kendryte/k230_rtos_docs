# Network Management (NetMgmt) API Reference

## Overview

The network management HAL provides Wi-Fi (STA and AP modes), LAN, network device discovery, and default route management
interfaces. Network interface cards are automatically registered by drivers, and applications access them through logical interfaces or dynamic device names; they should not rely on fixed
hardware device names.

## API Reference

### Wi-Fi STA Functionality

#### Physical Device Selection

##### netmgmt_wlan_select_device

**Description**

Selects the physical WLAN device used by subsequent role interfaces.

**Syntax**

```c
int netmgmt_wlan_select_device(enum netmgmt_wlan_device device, enum rt_netif_t itf);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `device` | `NETMGMT_WLAN_DEVICE_AUTO`, `USB`, `SDIO`, or `SPI`; | Input |
| `itf` | `RT_NET_DEV_WLAN_STA` or `RT_NET_DEV_WLAN_AP`. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| `-1` | The selected device is unavailable or the parameters are invalid. |

**Notes**

The selection affects all subsequent `netmgmt_wlan_*` and `netmgmt_utils_*`
calls based on STA/AP roles. In a multi-Wi-Fi device environment, select the physical device before performing connection, scanning, or IP configuration operations.

#### Automatic Reconnect Management

##### netmgmt_wlan_sta_get_auto_reconnect

**Description**

Gets the automatic reconnection status

**Syntax**

```c
int netmgmt_wlan_sta_get_auto_reconnect(int* enable);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `enable` | Pointer for storing the status (0=disabled, 1=enabled) | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| `-1` | Failure. |

##### netmgmt_wlan_sta_set_auto_reconnect

**Description**

Enables/disables automatic reconnection

**Syntax**

```c
int netmgmt_wlan_sta_set_auto_reconnect(int enable);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `enable` | 0 disables, 1 enables | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| `-1` | Failure. |

#### Connection Management

##### netmgmt_wlan_sta_connect_with_ssid

**Description**

Connect to an AP using an SSID and password

**Syntax**

```c
int netmgmt_wlan_sta_connect_with_ssid(char* ssid, char* password);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `ssid` | Network SSID | Input |
| `password` | Network password | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| `-1` | Failure. |

##### netmgmt_wlan_sta_connect_with_scan_info

**Description**

Connect to an AP using scan information

**Syntax**

```c
int netmgmt_wlan_sta_connect_with_scan_info(struct rt_wlan_info_t* info, char* password);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `info` | Pointer to scan result information | Input |
| `password` | Network password | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| `-1` | Failure. |

##### netmgmt_wlan_sta_disconnect_ap

**Description**

Disconnect from the current AP

**Syntax**

```c
int netmgmt_wlan_sta_disconnect_ap(void);
```

**Parameters**

None.

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| `-1` | Failure. |

##### netmgmt_wlan_sta_isconnected

**Description**

Check the connection status

**Syntax**

```c
int netmgmt_wlan_sta_isconnected(int* status);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `status` | Pointer for storing the status (1=connected, 0=disconnected) | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| `-1` | Failure. |

#### AP Information Retrieval

##### netmgmt_wlan_sta_get_ap_info

**Description**

Gets information about the connected AP

**Syntax**

```c
int netmgmt_wlan_sta_get_ap_info(struct rt_wlan_info_t* info);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `info` | Pointer for storing AP information | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| `-1` | Failure. |

##### netmgmt_wlan_sta_get_rssi

**Description**

Gets the signal strength (RSSI)

**Syntax**

```c
int netmgmt_wlan_sta_get_rssi(int* rssi);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `rssi` | Pointer for storing the RSSI value | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| `-1` | Failure. |

#### Scan Function

##### netmgmt_wlan_sta_scan

**Description**

Scan available APs

**Syntax**

```c
int netmgmt_wlan_sta_scan(int* ap_num, struct rt_wlan_info_t ap_infos[RT_WLAN_STA_SCAN_MAX_AP]);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `ap_num` | Pointer for storing the number of discovered APs | Output |
| `ap_infos` | Array for storing AP information | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| `-1` | Failure. |

##### netmgmt_wlan_sta_scan_with_ssid

**Description**

Scan for a specific SSID

**Syntax**

```c
int netmgmt_wlan_sta_scan_with_ssid(char* ssid, struct rt_wlan_info_t* ap_info);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `ssid` | SSID to search for | Input |
| `ap_info` | Pointer for storing the information of the found AP | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | A matching result was found. |
| `-1` | No matching result was found. |

#### MAC Address Management

##### netmgmt_wlan_sta_get_mac

**Description**

Obtains the STA MAC address

**Syntax**

```c
int netmgmt_wlan_sta_get_mac(uint8_t mac[RT_WLAN_BSSID_MAX_LENGTH]);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `mac` | Buffer for storing the MAC address | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| `-1` | Failure. |

##### netmgmt_wlan_sta_set_mac

**Description**

Sets the STA MAC address

**Syntax**

```c
int netmgmt_wlan_sta_set_mac(uint8_t mac[RT_WLAN_BSSID_MAX_LENGTH]);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `mac` | MAC address to be set | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| `-1` | Failure. |

### Wi-Fi AP Features

#### AP Management

##### netmgmt_wlan_ap_start_with_ssid

**Description**

Starts the AP using an SSID and password

**Syntax**

```c
int netmgmt_wlan_ap_start_with_ssid(char* ssid, char* password);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `ssid` | AP SSID | Input |
| `password` | AP password | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| `-1` | Failure. |

##### netmgmt_wlan_ap_start_with_info

**Description**

Starts the AP using configuration information

**Syntax**

```c
int netmgmt_wlan_ap_start_with_info(struct rt_wlan_info_t* info, char* password);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `info` | AP configuration | Input |
| `password` | AP password | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| `-1` | Failure. |

##### netmgmt_wlan_ap_stop

**Description**

Stops the AP

**Syntax**

```c
int netmgmt_wlan_ap_stop(void);
```

**Parameters**

None.

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| `-1` | Failure. |

##### netmgmt_wlan_ap_isactived

**Description**

Checks whether the AP is active

**Syntax**

```c
int netmgmt_wlan_ap_isactived(int* status);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `status` | Pointer for storing the status (1=active, 0=inactive) | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| `-1` | Failure. |

#### AP Information Retrieval

##### netmgmt_wlan_ap_get_info

**Description**

Obtains AP configuration information

**Syntax**

```c
int netmgmt_wlan_ap_get_info(struct rt_wlan_info_t* info);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `info` | Pointer for storing AP information | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| `-1` | Failure. |

##### netmgmt_wlan_ap_get_sta_info

**Description**

Obtains connected STA clients

**Syntax**

```c
int netmgmt_wlan_ap_get_sta_info(int* sta_num, struct rt_wlan_info_t sta_infos[RT_WLAN_STA_SCAN_MAX_AP]);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `sta_num` | Pointer for storing the number of STAs | Output |
| `sta_infos` | Array for storing STA information | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| `-1` | Failure. |

##### netmgmt_wlan_ap_disconnect_sta

**Description**

Disconnects an STA client

**Syntax**

```c
int netmgmt_wlan_ap_disconnect_sta(uint8_t mac[RT_WLAN_BSSID_MAX_LENGTH]);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `mac` | MAC address of the STA to disconnect | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| `-1` | Failure. |

#### Country Code Settings

##### netmgmt_wlan_ap_get_country

**Description**

Gets the AP country code

**Syntax**

```c
int netmgmt_wlan_ap_get_country(int* country);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `country` | Pointer for storing the country code | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| `-1` | Failure. |

##### netmgmt_wlan_ap_set_country

**Description**

Sets the AP country code

**Syntax**

```c
int netmgmt_wlan_ap_set_country(int country);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `country` | Country code to be set | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| `-1` | Failure. |

### LAN Features

#### Connection Status

##### netmgmt_lan_get_isconnected

**Description**

Checks whether the LAN is connected

**Syntax**

```c
int netmgmt_lan_get_isconnected(enum rt_netif_t itf, int* status);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `itf` | Use `RT_NET_DEV_LAN` | Input |
| `status` | Pointer for storing the status (1 = the link is connected and has a valid IP address, 0 = not connected) | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| `-1` | Failure. |

##### netmgmt_lan_get_link_status

**Description**

Gets the LAN link status

**Syntax**

```c
int netmgmt_lan_get_link_status(enum rt_netif_t itf, int* status);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `itf` | Use `RT_NET_DEV_LAN` | Input |
| `status` | Pointer for storing the link status | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| `-1` | Failure. |

#### MAC Address Management

##### netmgmt_lan_get_mac

**Description**

Gets the LAN MAC address

**Syntax**

```c
int netmgmt_lan_get_mac(enum rt_netif_t itf, uint8_t mac[RT_WLAN_BSSID_MAX_LENGTH]);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `itf` | Uses `RT_NET_DEV_LAN` | Input |
| `mac` | Buffer for storing the MAC address | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| `-1` | Failure. |

##### netmgmt_lan_set_mac

**Description**

Sets the LAN MAC address

**Syntax**

```c
int netmgmt_lan_set_mac(enum rt_netif_t itf, uint8_t mac[RT_WLAN_BSSID_MAX_LENGTH]);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `itf` | Uses `RT_NET_DEV_LAN` | Input |
| `mac` | MAC address to be set | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| `-1` | Failure. |

### Network Utilities

#### Device Management

##### netmgmt_utils_get_default_dev

**Description**

Gets the default network device that is currently in effect

**Syntax**

```c
int netmgmt_utils_get_default_dev(char name[32]);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `name` | 32-byte buffer for storing the device name; receives an empty string when no default uplink is currently available | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| `-1` | Failure. |

##### netmgmt_utils_set_default_dev

**Description**

Sets the preferred default uplink device

**Syntax**

```c
int netmgmt_utils_set_default_dev(char name[32]);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `name` | Full device name returned by `netmgmt_utils_get_dev_list()`; passing `NULL` clears the preferred device and restores automatic selection | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| `-1` | Failure. |

**Notes**

Only LAN and Wi-Fi STA can be used as the default uplink; Wi-Fi AP and devices of unknown types are rejected.
Setting a preferred device does not disable automatic failover: when the preferred device is not ready, the system selects another available uplink, and automatically switches back when the preferred device recovers.

The old spellings `netmgmt_utils_get_defeault_dev()` and
`netmgmt_utils_set_defeault_dev()` are retained as deprecated aliases; new code should use the correct spellings.

##### netmgmt_utils_get_dev_list

**Description**

Gets the network device list

**Syntax**

```c
int netmgmt_utils_get_dev_list(int* dev_num, char names[NET_DEV_MAX_CNT][32]);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `dev_num` | Pointer for storing the number of devices | Output |
| `names` | Array for storing device names | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| `-1` | Failure. |

**Notes**

Device names are dynamically assigned full names. USB LAN devices are typically `eth0` through `eth9`; WLAN STA/AP devices
are typically `wlanN`/`wlanNap`, where `N` denotes the physical radio number. Do not hard-code these example names
in applications.

##### netmgmt_utils_probe_device

**Description**

Probes the availability of a network interface

**Syntax**

```c
int netmgmt_utils_probe_device(enum rt_netif_t itf, int* status);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `itf` | Interface type | Input |
| `status` | Pointer for storing the probe result | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| `-1` | Failure. |

##### netmgmt_utils_get_netdev_name

**Description**

Resolves a logical interface to the current netdev name.

**Syntax**

```c
int netmgmt_utils_get_netdev_name(enum rt_netif_t itf, char name[32]);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `itf` | `RT_NET_DEV_WLAN_STA`, `RT_NET_DEV_WLAN_AP`, or `RT_NET_DEV_LAN`; | Input |
| `name` | 32-byte buffer for storing the name. | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| `-1` | The interface is currently unavailable. |

**Notes**

For WLAN, this interface returns the device selected by the most recent `netmgmt_wlan_select_device()`;
if no device has been selected, it attempts automatic selection.

#### IP Configuration

##### netmgmt_utils_get_ifconfig

**Description**

Gets the interface IP configuration

**Syntax**

```c
int netmgmt_utils_get_ifconfig(enum rt_netif_t itf, struct ifconfig_t* config);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `itf` | Interface type | Input |
| `config` | Pointer for storing the IP configuration | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| `-1` | Failure. |

##### netmgmt_utils_set_ifconfig_static

**Description**

Sets a static IP configuration

**Syntax**

```c
int netmgmt_utils_set_ifconfig_static(enum rt_netif_t itf, struct ifconfig_t* config);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `itf` | Interface type | Input |
| `config` | IP configuration to be set | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| `-1` | Failure. |

##### netmgmt_utils_set_ifconfig_dhcp

**Description**

Enables DHCP for the interface

**Syntax**

```c
int netmgmt_utils_set_ifconfig_dhcp(enum rt_netif_t itf);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `itf` | Interface type | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| `-1` | Failure. |

## Data Types

### Network Interface Types

**Syntax**

```c
enum rt_netif_t {
    RT_NET_DEV_WLAN_STA = 0,  // Wi-Fi station mode
    RT_NET_DEV_WLAN_AP  = 1,  // Wi-Fi access point mode
    RT_NET_DEV_LAN      = 2,  // General-purpose LAN (RTL8152/ECM/NCM)

    // Compatible with legacy source code; all are equivalent to RT_NET_DEV_LAN
    RT_NET_DEV_USB_RTL8152 = RT_NET_DEV_LAN,
    RT_NET_DEV_USB_ECM     = RT_NET_DEV_LAN,
    RT_NET_DEV_USB_NCM     = RT_NET_DEV_LAN,
};
```

### WLAN Physical Device Types

**Syntax**

```c
enum netmgmt_wlan_device {
    NETMGMT_WLAN_DEVICE_AUTO = 0,
    NETMGMT_WLAN_DEVICE_USB,
    NETMGMT_WLAN_DEVICE_SDIO,
    NETMGMT_WLAN_DEVICE_SPI,
};
```

`AUTO` prioritizes retaining the device selected for the current role; when reselection is needed, devices are searched in the order SDIO, SPI, USB, and unknown transport type. Explicitly specify the type only when the application must fix the physical connection method.

### Maximum Length Limits

**Syntax**

```c
#define RT_WLAN_SSID_MAX_LENGTH 32         // Maximum SSID length
#define RT_WLAN_PASSWORD_MAX_LENGTH 64     // Maximum password length
#define RT_WLAN_BSSID_MAX_LENGTH 6         // MAC address length
#define RT_WLAN_STA_SCAN_MAX_AP 64         // Maximum number of APs in scan results
#define NET_DEV_MAX_CNT 8                  // Maximum number of network devices
```

### struct rt_wlan_info_t

**Description**

Contains Wi-Fi network information, including:

- Security type
- Frequency band (2.4GHz/5GHz)
- Data rate
- Channel
- RSSI (signal strength)
- SSID
- BSSID (MAC address)
- Hidden status

### struct ifconfig_t

**Description**

Contains IP configuration information, including:

- IP address
- Gateway
- Subnet mask
- DNS server

## Notes

1. Unless otherwise specified, all functions return 0 on success and -1 on failure
1. Callers must use the buffer sizes specified in the documentation and check return values
1. The default uplink must simultaneously satisfy interface enablement, link connection, a non-zero IP, and a non-zero gateway; the default LAN
   metric is 100, while the Wi-Fi STA metric is 600, so automatic mode prioritizes LAN
1. `/etc/resolv.conf` aggregates the DNS of all registered devices in the current order of default device priority;
   it is automatically updated when devices are registered, unregistered, or their DNS changes
1. Network devices may be hot-plugged, and the device list and the names corresponding to logical interfaces should be queried again when needed
