# PostWatermarkLabel200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**applied** | Option<**Vec<String>**> | 本次实际注入成功的标识层级，可能包含 'watermark'、'explicit'、'metadata'。 | [optional]
**capacity_chars** | Option<**i32**> | 当前配置下的隐形水印最大容量（若开启）。 | [optional]
**content_producer** | Option<**String**> | 成功写入的服务提供者编码。 | [optional]
**format** | Option<**String**> | 实际输出的图片格式。 | [optional]
**image_base64** | Option<**String**> | 处理完成后的图片 Base64 编码。 | [optional]
**image_name** | Option<**String**> | 原始图片文件名（若请求中包含则返回）。 | [optional]
**watermark_payload** | Option<**String**> | 成功嵌入的隐形水印内容（若开启）。 | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


