# WiFi Connection & WiFi Hotspot Experiment <a name="ZH-CN_TOPIC_0000001130176841"></a>


## OpenHarmony STA Mode Raw API Interface

Programming using the OpenHarmony raw WiFi API interface. STA mode requires the use of raw STA interfaces as well as some DHCP client interfaces.

### STA Mode

OpenHarmony WiFi STA mode API interfaces:

| API                                                          | Description                           |
| ------------------------------------------------------------ | --------------------------------------- |
| `WifiErrorCode EnableWifi(void);`                            | Enable STA                                 |
| `WifiErrorCode DisableWifi(void);`                           | Disable STA                                 |
| `int IsWifiActive(void);`                                    | Check if STA is already enabled                       |
| `WifiErrorCode Scan(void);`                                  | Trigger scan                                |
| `WifiErrorCode GetScanInfoList(WifiScanInfo* result, unsigned int* size);` | Get scan results                            |
| `WifiErrorCode AddDeviceConfig(const WifiDeviceConfig* config, int* result);` | Add hotspot configuration, netId is returned via result on success |
| `WifiErrorCode GetDeviceConfigs(WifiDeviceConfig* result, unsigned int* size);` | Get all local hotspot configurations                    |
| `WifiErrorCode RemoveDevice(int networkId);`                 | Delete hotspot configuration                            |
| `WifiErrorCode ConnectTo(int networkId);`                    | Connect to hotspot                              |
| `WifiErrorCode Disconnect(void);`                            | Disconnect hotspot connection                            |
| `WifiErrorCode GetLinkedInfo(WifiLinkedInfo* result);`       | Get current connected hotspot information                    |
| `WifiErrorCode RegisterWifiEvent(WifiEvent* event);`         | Register event listener                            |
| `WifiErrorCode UnRegisterWifiEvent(const WifiEvent* event);` | Unregister event listener                            |
| `WifiErrorCode GetDeviceMacAddress(unsigned char* result);`  | Get MAC address                             |
| `WifiErrorCode AdvanceScan(WifiScanParams *params);`         | Advanced scan                                |



#### DHCP Client Interface

And DHCP client interfaces:

| API                 | Description              |
| ------------------- | ------------------ |
| netifapi_netif_find | Find network interface by name |
| netifapi_dhcp_start | Start DHCP client     |
| netifapi_dhcp_stop  | Stop DHCP client     |



### AP Mode

Programming using the OpenHarmony raw WiFi API interface. AP mode requires the use of raw AP mode interfaces as well as some DHCP server interfaces.

OpenHarmony WiFi AP mode API interfaces:

| API                                                          | Description                 |
| ------------------------------------------------------------ | -------------------- |
| `WifiErrorCode EnableHotspot(void);`                         | Enable AP mode           |
| `WifiErrorCode DisableHotspot(void);`                        | Disable AP mode           |
| `WifiErrorCode SetHotspotConfig(const HotspotConfig* config);` | Set current hotspot configuration parameters |
| `WifiErrorCode GetHotspotConfig(HotspotConfig* result);`     | Get current hotspot configuration parameters |
| `int IsHotspotActive(void);`                                 | Check if AP is already enabled     |
| `WifiErrorCode GetStationList(StationInfo* result, unsigned int* size);` | Get list of connected devices   |



#### DHCP Server Interface

And DHCP server interfaces:

| API                     | Description                          |
| ----------------------- | -------------------------------- |
| netifapi_netif_set_addr | Set current interface IP, gateway, subnet mask |
| netifapi_dhcps_start    | Start DHCP server                   |
| netifapi_dhcps_stop     | Stop DHCP server                   |


## How to Compile

This project contains two sample code sets, located in the `demo` directory;

1. Clone the `easy_wifi_demo` folder to the `applications\sample\wifi-iot\app` directory of the local OpenHarmony source code;

2. Modify the `applications\sample\wifi-iot\app\BUILD.gn` file in OpenHarmony:
   * Change the features to:
    features = [
        "easy_wifi_demo/demo:wifi_demo",
        "easy_wifi_demo/src:easy_wifi",
    ]

3. Modify the `device\soc\hisilicon\YL63v100\sdkv100\libs_url\YL63\cmake\ohos.cmake` file to add `"wifi_demo"` and `"easy_wifi"`;

4. Modify the `device\soc\hisilicon\YL63v100\sdkv100\build\config\target_config\YL63\config.py` file to add `"wifi_demo"` and `"easy_wifi"` to `'ram_component': []'` in `'YL63-liteos-app'`;

5. Set one development board to STA mode by modifying `applications\sample\wifi-iot\app\easy_wifi_demo\demo\BUILD.gn`:
    *  static_library("wifi_demo") {
        sources = [
            "wifi_connect_demo.c",
            #"wifi_hotspot_demo.c",
        ]
    }
   Set another development board to AP mode by modifying `applications\sample\wifi-iot\app\easy_wifi_demo\demo\BUILD.gn`:
    *  static_library("wifi_demo") {
        sources = [
            #"wifi_connect_demo.c",
            "wifi_hotspot_demo.c",
        ]
    }
   
6. Select the product to compile: `hb set -p nearlink_dk_3863`, start compiling: `hb build -f`. The generated firmware is in the `out/nearlink_dk_3863/nearlink_dk_3863/YL63-liteos-app` directory. The two development boards need to be flashed with different firmware;

7. Restart the two YL63 development boards. The two boards will establish a WiFi connection and automatically disconnect after some time.
