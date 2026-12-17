# GetMiscWeather200ResponseMinutelyPrecip

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | Option<[**Vec<models::GetMiscWeather200ResponseMinutelyPrecipDataInner>**](get_misc_weather_200_response_minutely_precip_data_inner.md)> | 分钟级降水数据点，相邻点间隔见 granularity_minutes | [optional]
**granularity_minutes** | Option<**f64**> | 相邻数据点的时间间隔（分钟）。国内城市为1-2分钟，国际城市通常为15分钟，部分欧洲城市为5分钟 | [optional]
**summary** | Option<**String**> | 降水描述 | [optional]
**update_time** | Option<**String**> | 更新时间 | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


