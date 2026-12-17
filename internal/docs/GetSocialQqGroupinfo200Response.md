# GetSocialQqGroupinfo200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**active_member_num** | Option<**i32**> | 活跃成员数（可选，部分群有此数据） | [optional]
**avatar_url** | Option<**String**> | 群头像URL（标准尺寸100x100） | [optional]
**cert_text** | Option<**String**> | 认证说明文本（可选） | [optional]
**cert_type** | Option<**i32**> | 认证类型（0=未认证，可选） | [optional]
**create_time** | Option<**i32**> | 建群时间戳（Unix时间戳，可选） | [optional]
**create_time_str** | Option<**String**> | 建群时间格式化字符串（可选） | [optional]
**description** | Option<**String**> | 群描述/简介 | [optional]
**group_grade** | Option<**i32**> | 群等级（可选） | [optional]
**group_id** | Option<**String**> | 群号 | [optional]
**group_memo** | Option<**String**> | 群公告/简介（可选） | [optional]
**group_name** | Option<**String**> | 群名称 | [optional]
**join_qrcode** | Option<**String**> | 加群二维码图片 URL（内容同 `join_url`） | [optional]
**join_url** | Option<**String**> | 加群链接 | [optional]
**last_updated** | Option<**String**> | 最后更新时间（ISO 8601格式） | [optional]
**max_member_count** | Option<**i32**> | 最大成员数 | [optional]
**member_count** | Option<**i32**> | 当前成员数 | [optional]
**owner_uid** | Option<**String**> | 群主UID（可选） | [optional]
**owner_uin** | Option<**String**> | 群主QQ号（可选） | [optional]
**tag** | Option<**String**> | 群标签 | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


