# LED Experiment <a name="ZH-CN_TOPIC_0000001130176841"></a>

## 1. GPIO API

| API Name                                                     | Description                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| unsigned int GpioInit(void);                                 | Initialize GPIO module                                       |
| unsigned int GpioSetDir(WifiIotGpioIdx id, WifiIotGpioDir dir); | Set GPIO pin direction, id parameter specifies the pin, dir specifies input or output |
| unsigned int GpioSetOutputVal(WifiIotGpioIdx id, WifiIotGpioValue val); | Set GPIO pin output state, id parameter specifies the pin, val specifies high or low level |
| unsigned int IoSetFunc(WifiIotIoName id, unsigned char val); | Set pin function, id parameter specifies the pin, val specifies the pin function |
| unsigned int GpioDeinit(void);                               | Deinitialize GPIO module           

## 2. How to Compile

1. Copy the `button_example` directory to the `applications\sample\wifi-iot\app` directory of the local OpenHarmony source code

2. Modify the `applications\sample\wifi-iot\app\BUILD.gn` file in OpenHarmony:
   * Change the features to:
    features = [
        "button_example:buttonExample",
    ]

3. Modify the `device\soc\hisilicon\YL63v100\sdkv100\libs_url\YL63\cmake\ohos.cmake` file to add `"buttonExample"`, as follows:

    ```
    elseif(${TARGET_COMMAND} MATCHES "YL63-liteos-app")
    set(COMPONENT_LIST "begetutil"   "hilog_lite_static" "samgr_adapter" "bootstrap" "fsmanager_static" "hal_update_static" "hilog_static" "inithook"   "samgr_source"
            "broadcast" "hal_file_static"   "init_log"  "native_file" "udidcomm"
            "cjson_static" "hal_sys_param" "hichainsdk" "hota" "init_utils"  "param_client_lite"
            "hiview_lite_static" "hal_sysparam" "hievent_lite_static" "huks_3.0_sdk"   "samgr" "blackbox_lite" "hal_iothardware" "wifiservice"
            "hidumper_mini" "buttonExample")
    endif()
    ```

4. Modify the `device\soc\hisilicon\YL63v100\sdkv100\build\config\target_config\YL63\config.py` file to add `"buttonExample"` to `'ram_component': []'` in `'YL63-liteos-app'`, as follows:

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
            "buttonExample"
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

## 3. Result

After flashing the firmware, press the reset button. Press the button on the traffic light board to toggle the green LED between always-on, blinking, and off states.
