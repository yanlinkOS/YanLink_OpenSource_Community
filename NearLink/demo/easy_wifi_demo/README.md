# WIFI连接&WIFI热点实验<a name="ZH-CN_TOPIC_0000001130176841"></a>


## OpenharmonySTA模式原始API接口

使用Openharmony原始WiFI API接口进行编程，STA模式需要使用原始STA接口以及一些DHCP客户端接口。

### STA模式

OpenharmonyWiFi STA模式的API接口有：

| API                                                          | 功能说明                                |
| ------------------------------------------------------------ | --------------------------------------- |
| `WifiErrorCode EnableWifi(void);`                            | 开启STA                                 |
| `WifiErrorCode DisableWifi(void);`                           | 关闭STA                                 |
| `int IsWifiActive(void);`                                    | 查询STA是否已开启                       |
| `WifiErrorCode Scan(void);`                                  | 触发扫描                                |
| `WifiErrorCode GetScanInfoList(WifiScanInfo* result, unsigned int* size);` | 获取扫描结果                            |
| `WifiErrorCode AddDeviceConfig(const WifiDeviceConfig* config, int* result);` | 添加热点配置，成功会通过result传出netId |
| `WifiErrorCode GetDeviceConfigs(WifiDeviceConfig* result, unsigned int* size);` | 获取本机所有热点配置                    |
| `WifiErrorCode RemoveDevice(int networkId);`                 | 删除热点配置                            |
| `WifiErrorCode ConnectTo(int networkId);`                    | 连接到热点                              |
| `WifiErrorCode Disconnect(void);`                            | 断开热点连接                            |
| `WifiErrorCode GetLinkedInfo(WifiLinkedInfo* result);`       | 获取当前连接热点信息                    |
| `WifiErrorCode RegisterWifiEvent(WifiEvent* event);`         | 注册事件监听                            |
| `WifiErrorCode UnRegisterWifiEvent(const WifiEvent* event);` | 解除事件监听                            |
| `WifiErrorCode GetDeviceMacAddress(unsigned char* result);`  | 获取Mac地址                             |
| `WifiErrorCode AdvanceScan(WifiScanParams *params);`         | 高级搜索                                |



#### DHCP 客户端接口

以及DHCP客户端接口：

| API                 | 描述               |
| ------------------- | ------------------ |
| netifapi_netif_find | 按名称查找网络接口 |
| netifapi_dhcp_start | 启动DHCP客户端     |
| netifapi_dhcp_stop  | 停止DHCP客户端     |



### AP模式

使用Openharmony原始WiFI API接口进行编程，AP模式需要使用原始AP模式接口以及一些DHCP服务端接口。

OpenharmonyWiFi STA模式的API接口有：

| API                                                          | 说明                 |
| ------------------------------------------------------------ | -------------------- |
| `WifiErrorCode EnableHotspot(void);`                         | 打开AP模式           |
| `WifiErrorCode DisableHotspot(void);`                        | 关闭AP模式           |
| `WifiErrorCode SetHotspotConfig(const HotspotConfig* config);` | 设置当前热点配置参数 |
| `WifiErrorCode GetHotspotConfig(HotspotConfig* result);`     | 获取当前热点配置参数 |
| `int IsHotspotActive(void);`                                 | 查询AP是否已开启     |
| `WifiErrorCode GetStationList(StationInfo* result, unsigned int* size);` | 获取接入的设备列表   |



#### DHCP服务端接口

以及一些DHCP服务端接口：

| API                     | 描述                             |
| ----------------------- | -------------------------------- |
| netifapi_netif_set_addr | 设置当前接口的IP、网关、子网掩码 |
| netifapi_dhcps_start    | 启动DHCP服务端                   |
| netifapi_dhcps_stop     | 停止DHCP服务端                   |


## 如何编译

本项目下有两个示例代码，源码位于`demo`目录下；

1. 将easy_wifi_demo文件夹克隆到本地openharmony源码的applications\sample\wifi-iot\app目录下；

2. 修改openharmony的`applications\sample\wifi-iot\app\BUILD.gn`文件：
   * 将其中的 features 改为：
    features = [
        "easy_wifi_demo/demo:wifi_demo",
        "easy_wifi_demo/src:easy_wifi",
    ]

3. 修改`device\soc\hisilicon\ws63v100\sdkv100\libs_url\ws63\cmake\ohos.cmake`文件添加`"wifi_demo"和"easy_wifi"`;

4. 修改`device\soc\hisilicon\ws63v100\sdkv100\build\config\target_config\ws63\config.py`文件在`'ws63-liteos-app'`中`'ram_component': []'`添加 `"wifi_demo"和"easy_wifi"`;

5. 设置一块开发板为sta模式，修改`applications\sample\wifi-iot\app\easy_wifi_demo\demo\BUILD.gn`，
    *  static_library("wifi_demo") {
        sources = [
            "wifi_connect_demo.c",
            #"wifi_hotspot_demo.c",
        ]
    }
   设置另一块开发板为ap模式，修改`applications\sample\wifi-iot\app\easy_wifi_demo\demo\BUILD.gn`，
    *  static_library("wifi_demo") {
        sources = [
            #"wifi_connect_demo.c",
            "wifi_hotspot_demo.c",
        ]
    }
   
6. 选择要编译的产品：hb set -p  nearlink_dk_3863，开始编译：hb build -f，生成的固件在`out/nearlink_dk_3863/nearlink_dk_3863/ws63-liteos-app`目录下，两块开发板需要烧录不同固件；

7. 重启两块ws63开发板，两块开发板会建立wifi连接，一段时间后会自动断开连接。
