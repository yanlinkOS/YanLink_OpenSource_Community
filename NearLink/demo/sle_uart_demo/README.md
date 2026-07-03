# Client and Server Forwarding Serial Data Using NearLink (SparkLink) <a name="ZH-CN_TOPIC_0000001130176841"></a>
### Device Discovery OH Interface

| API                                                          | Description                           |
| ------------------------------------------------------------ | --------------------------------------- |
| `EnableSle`                                                  | Enable SLE |
| `SleSetLocalAddr`                                            | Set local device address |
| `SleSetAnnounceData`                                         | Set device announcement data |
| `SleSetAnnounceParam`                                        | Set device announcement parameters |
| `SleStartAnnounce`                                           | Start broadcasting |
| `SleSetSeekParam`                                            | Set scan parameters |
| `SleStartSeek`                                               | Start scanning |
| `SleStopSeek`                                                | Stop scanning |
| `SleAnnounceSeekRegisterCallbacks`                           | Register device announcement and discovery callbacks |

### Connection Manager OH Interface

| API                                                          | Description               |
| ------------------------------------------------------------ | -----------------------|
| `SleConnectRemoteDevice`                                     | Initiate connection request to peer device |
| `SleConnectionRegisterCallbacks`                             | Register connection management callbacks |

### SSAP Server OH Interface

| API                                                          | Description             |
| ------------------------------------------------------------ | -------------------- |
| `ssapsRegisterServer`                                        | Register SSAP server |
| `SsapsAddDescriptorSync`                                     | Add characteristic descriptor sync interface |
| `SsapsAddPropertySync`                                       | Add characteristic sync interface |
| `SsapsAddServiceSync`                                        | Add service sync interface |
| `SsapsStartService`                                          | Start service |
| `SsapsNotifyIndicate`                                        | Send notification or indication to peer |
| `SsapsRegisterCallbacks`                                     | Register server callbacks |

### SSAP Client OH Interface

| API                                                          | Description             |
| ------------------------------------------------------------ | -------------------- |
| `SsapcRegisterClient`                                              | Register SSAP client |
| `SsapWriteReq`                                               | Initiate write request |

### SSAP Client Native SDK Interface
| API                                                          | Description             |
| ------------------------------------------------------------ | -------------------- |
| `ssapc_register_callbacks`                                   | Register client callbacks |


### UART Native SDK Interface
| API                                                          | Description             |
| ------------------------------------------------------------ | -------------------- |
| `uapi_uart_register_rx_callback`                             | Register UART receive callback |





## How to Compile

This project contains two sample code sets that need to run on two YL63 development boards - one as the server and one as the client. For the SLE server, comment out the `"sle_uart_client.c"` line and uncomment the `"sle_uart_server_adv.c", "sle_uart_server.c"` lines. For the SLE client, comment out the `"sle_uart_server_adv.c", "sle_uart_server.c"` lines and uncomment the `"sle_uart_client.c"` line. The previously generated `libsle_uart_demo.a` static library file needs to be deleted.

1. Clone the `sle_uart_demo` folder to the `applications\sample\wifi-iot\app` directory of the local OpenHarmony source code;
2. Modify the `applications\sample\wifi-iot\app\BUILD.gn` file in OpenHarmony:
   * Change the features to:
    features = [
        "sle_uart_demo:sle_uart_demo",
    ]
3. Add `"sle_uart_demo"` to `'ram_component': []` in the file `device/soc/hisilicon/YL63v100/sdkv100/build/config/target_config/YL63/config.py`, and add `"sle_uart_demo"` to `set(COMPONENT_LIST)` in the file `device/soc/hisilicon/YL63v100/sdkv100/libs_url/YL63cmake/ohos.cmake`;
4. Execute the build command: `hb build -f`
5. Result: The two YL63 development boards can forward serial data via NearLink (SparkLink). The default baud rate is 115200. After the server receives data `"123"` sent by the client, it will print `"client_send_data: 123"`.
