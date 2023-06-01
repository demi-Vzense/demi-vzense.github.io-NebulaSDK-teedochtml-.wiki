测试用网址

[顶想云html]( https://demi-vzense.github.io/web-save/)

![](https://preview.qiantucdn.com/58pic/32/78/33/33858PICM1Dcc83CheHcb_PIC2018.jpg)

`/**
* @brief         Set the color Gain with the exposure mode of RGB sensor in VzExposureControlMode_Manual.
* @param[in]     device       The handle of the device.
* @param[in]     params       The value of color Gain.Value range: [1.0 15.5]
* @return        ::VzRetOK    if the function succeeded, or one of the error values defined by ::VzReturnStatus.
*/
VZENSE_C_API_EXPORT VzReturnStatus VZ_SetColorGain(VzDeviceHandle device, float params);
`
>**表格**

| sdkVersion | 1.2.4 |  |
|:--- |:--- |:---  |
| productName | DS86 |  |
| sn | VDS86LDBAD2050006 |  |
| fw | DS86_R_20230531_B08 |  |
| item | result | total count |
| HotStartTest | pass | 5 |
| RGBResolutionTest | pass | 5 |
| FrameRateTest | fail | 5 |
| ParamsTest | pass | 5 |
| SoftwareTriggerTest | fail | 30 |

