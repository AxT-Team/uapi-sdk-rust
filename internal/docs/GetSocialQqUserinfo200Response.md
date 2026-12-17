# GetSocialQqUserinfo200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**age** | Option<**i32**> | 年龄 | [optional]
**avatar_url** | Option<**String**> | 头像URL | [optional]
**big_club_level** | Option<**i32**> | QQ大会员等级 | [optional]
**email** | Option<**String**> | QQ邮箱 | [optional]
**green_diamond_level** | Option<**i32**> | 绿钻等级（可选） | [optional]
**is_big_club** | Option<**bool**> | 是否为QQ大会员用户 | [optional]
**is_svip** | Option<**bool**> | 是否为SVIP用户 | [optional]
**is_vip** | Option<**bool**> | 是否为VIP用户 | [optional]
**is_years_vip** | Option<**bool**> | 是否为年费VIP用户 | [optional]
**last_updated** | Option<**String**> | 最后更新时间（ISO 8601格式） | [optional]
**location** | Option<**String**> | 地理位置（省市） | [optional]
**long_nick** | Option<**String**> | 个性签名 | [optional]
**lover_vip_level** | Option<**i32**> | 情侣/恋人类会员等级（可选） | [optional]
**nickname** | Option<**String**> | 用户昵称 | [optional]
**privilege_icons** | Option<[**models::GetSocialQqUserinfo200ResponsePrivilegeIcons**](get_social_qq_userinfo_200_response_privilege_icons.md)> |  | [optional]
**qid** | Option<**String**> | QQ个性域名 | [optional]
**qq** | Option<**String**> | QQ号 | [optional]
**qq_level** | Option<[**serde_json::Value**](.md)> | QQ等级。用户隐藏时返回 null | [optional]
**reg_time** | Option<**String**> | QQ 注册时间（ISO 8601 格式） | [optional]
**sex** | Option<**String**> | 性别 | [optional]
**video_vip_level** | Option<**i32**> | 腾讯影视会员等级（可选）。不需要额外传参；当上游未返回或等级为 0 时，该字段会省略 | [optional]
**vip_level** | Option<**i32**> | VIP等级 | [optional]
**vip_status** | Option<**i32**> | 会员开通状态 | [optional]
**vip_type** | Option<**i32**> | 会员类型 | [optional]
**yellow_diamond_level** | Option<**i32**> | 黄钻等级（可选） | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


