# OLED Display Hello World Experiment <a name="ZH-CN_TOPIC_0000001130176841"></a>


## 1. I2C API

| API Name                                                     | Description                       |
| ------------------------------------------------------------ | ------------------------------- |
| I2cInit (WifiIotI2cIdx id, unsigned int baudrate)            | Initialize I2C device with specified baud rate   |
| I2cDeinit (WifiIotI2cIdx id)                                 | Deinitialize I2C device               |
| I2cWrite (WifiIotI2cIdx id, unsigned short deviceAddr, const WifiIotI2cData *i2cData) | Write data to I2C device               |
| I2cRead (WifiIotI2cIdx id, unsigned short deviceAddr, const WifiIotI2cData *i2cData) | Read data from I2C device             |
| I2cWriteread (WifiIotI2cIdx id, unsigned short deviceAddr, const WifiIotI2cData *i2cData) | Send data to I2C device and receive response |
| I2cRegisterResetBusFunc (WifiIotI2cIdx id, WifiIotI2cFunc pfn) | Register I2C device callback                 |
| I2cSetBaudrate (WifiIotI2cIdx id, unsigned int baudrate)     | Set I2C device baud rate             |

## 2. ssd1306 API

| API Name                                                     | Description                  |
| ------------------------------------------------------------ | -------------------------- |
| void ssd1306_Init(void)                                      | Initialize                     |
| void ssd1306_Fill(SSD1306_COLOR color)                       | Fill screen with specified color       |
| void ssd1306_SetCursor(uint8_t x, uint8_t y)                 | Set cursor position                   |
| void ssd1306_UpdateScreen(void)                              | Update screen content               |
| char ssd1306_DrawChar(char ch, FontDef Font, SSD1306_COLOR color) | Draw a single character in screen buffer    |
| char ssd1306_DrawString(char* str, FontDef Font, SSD1306_COLOR color) | Write a full string to screen buffer |
| void ssd1306_DrawPixel(uint8_t x, uint8_t y, SSD1306_COLOR color) | Draw a pixel in screen buffer |
| void ssd1306_DrawLine(uint8_t x1, uint8_t y1, uint8_t x2, uint8_t y2, SSD1306_COLOR color) | Draw a line using Bresenham algorithm      |
| void ssd1306_DrawPolyline(const SSD1306_VERTEX *par_vertex, uint16_t par_size, SSD1306_COLOR color) | Draw a polyline                 |
| void ssd1306_DrawRectangle(uint8_t x1, uint8_t y1, uint8_t x2, uint8_t y2, SSD1306_COLOR color) | Draw a rectangle                   |
| void ssd1306_DrawArc(uint8_t x, uint8_t y, uint8_t radius, uint16_t start_angle, uint16_t sweep, SSD1306_COLOR color) | Draw an arc                   |
| void ssd1306_DrawCircle(uint8_t par_x, uint8_t par_y, uint8_t par_r, SSD1306_COLOR color) | Draw a circle using Bresenham algorithm        |
| void ssd1306_DrawBitmap(const uint8_t* bitmap, uint32_t size) | Draw a bitmap                   |
| void ssd1306_DrawRegion(uint8_t x, uint8_t y, uint8_t w, uint8_t h, const uint8_t* data, uint32_t size, uint32_t stride) | Draw a region                   |

## 3. How to Compile

1. Copy the `hello_world_demo` directory to the `applications\sample\wifi-iot\app` directory of the local OpenHarmony source code

2. Modify the `applications\sample\wifi-iot\app\BUILD.gn` file in OpenHarmony:
   * Change the features to:
   ```
    features = [
        "hello_world_demo:helloWorld",
    ]
   ```

3. Modify the `device\soc\hisilicon\YL63v100\sdkv100\libs_url\YL63\cmake\ohos.cmake` file to add `"helloWorld"`, as follows:
    ```
    elseif(${TARGET_COMMAND} MATCHES "YL63-liteos-app")
    set(COMPONENT_LIST "begetutil"   "hilog_lite_static" "samgr_adapter" "bootstrap" "fsmanager_static" "hal_update_static" "hilog_static" "inithook"   "samgr_source"
            "broadcast" "hal_file_static"   "init_log"  "native_file" "udidcomm"
            "cjson_static" "hal_sys_param" "hichainsdk" "hota" "init_utils"  "param_client_lite"
            "hiview_lite_static" "hal_sysparam" "hievent_lite_static" "huks_3.0_sdk"   "samgr" "blackbox_lite" "hal_iothardware" "wifiservice"
            "hidumper_mini" "helloWorld")
    endif()
    ```

4. Modify the `device\soc\hisilicon\YL63v100\sdkv100\build\config\target_config\YL63\config.py` file to add `"helloWorld"` to `'ram_component': []'` in `'YL63-liteos-app'`, as follows:
   ```
       'YL63-liteos-app': {
        'base_target_name': 'target_YL63_app_rom_template',
        'os': 'liteos',
        'defines': [
            ......
        ],
        'ram_component': [
            .......
            'xo_trim_port',
            "mqtt",
            "helloWorld"
        ],
        'ccflags': [
            "-DBOARD_ASIC", '-DPRE_ASIC',
        ],
        'application': 'application',
        'bin_name': 'YL63-liteos-app',
        'smaller': True,
        'hso_enable_bt': True,
        'hso_enable': True,
        'codesize_statistic': True,
        'nv_update':True,
        'generate_efuse_bin': True,
        'copy_files_to_interim': True
    },
   ```
5. Execute in the OpenHarmony source code root directory: `hb build -f`


## 4. Build Error Resolution
```
This project code uses the I2C API interface of the HarmonyOS IoT hardware subsystem and needs to connect to the I2C-related interfaces of the HI3863. By default, the HI3863 I2C compilation configuration is not enabled. In the `~/device/soc/hisilicon/YL63v100/sdkv100` directory, run the script `"python3 build.py -c YL63-liteos-app menuconfig"`. After the Menuconfig program starts, you can configure compilation and system functions through Menuconfig:
Navigate to Drivers ---> Drivers ---> I2C I2C Configuration, select I2C SUPPORT MASTER and Using I2C V150, then exit and save.
```

## 5. Result

After flashing the firmware, press the reset button. The OLED will display "helloworld".
