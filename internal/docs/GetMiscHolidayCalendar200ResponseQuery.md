# GetMiscHolidayCalendar200ResponseQuery

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date** | Option<**String**> | 日视图查询参数。date 模式下为 YYYY-MM-DD，其余模式下为空字符串。 | [optional]
**exclude_past** | Option<**bool**> | 是否过滤今天之前已经过去的节日。 | [optional]
**holiday_type** | Option<**String**> | 节日筛选类型。 | [optional]
**include_nearby** | Option<**bool**> | 是否开启前后最近节日查询。 | [optional]
**month** | Option<**String**> | 月视图查询参数。month 模式下为 YYYY-MM，其余模式下为空字符串。 | [optional]
**nearby_limit** | Option<**i32**> | 前后最近节日返回数量上限。 | [optional]
**region** | Option<**String**> | 节假日地区：CN（中国大陆）或 HK（香港）。 | [optional]
**timezone** | Option<**String**> | 实际生效的时区。 | [optional]
**year** | Option<**String**> | 年视图查询参数。year 模式下为 YYYY，其余模式下为空字符串。 | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


