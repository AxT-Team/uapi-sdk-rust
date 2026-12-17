# \PoemApi

All URIs are relative to *https://uapis.cn*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_saying**](PoemApi.md#get_saying) | **GET** /saying | 一言
[**get_saying_daily**](PoemApi.md#get_saying_daily) | **GET** /saying/daily | 每日一言
[**get_saying_list**](PoemApi.md#get_saying_list) | **GET** /saying/list | 一言语料库目录
[**get_saying_moment**](PoemApi.md#get_saying_moment) | **GET** /saying/moment | 按当前时段推荐一言
[**get_saying_random**](PoemApi.md#get_saying_random) | **GET** /saying/random | 一言（随机/每日/场景/此刻）
[**get_saying_recommend**](PoemApi.md#get_saying_recommend) | **GET** /saying/recommend | 按场景推荐一言
[**post_saying_match**](PoemApi.md#post_saying_match) | **POST** /saying/match | 按文本关键词匹配一言



## get_saying

> models::GetSaying200Response get_saying()
一言

想在你的应用里每天展示一句不一样的话，给用户一点小小的惊喜吗？这个“一言”接口就是为此而生。  ## 功能概述 每次调用，它都会从我们精心收集的、包含数千条诗词、动漫台词、名人名言的语料库中，随机返回一条。你可以用它来做网站首页的Slogan、应用的启动语，或者任何需要灵感点缀的地方。

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::GetSaying200Response**](get_saying_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_saying_daily

> models::GetSayingDaily200Response get_saying_daily(source, category, tag)
每日一言

返回与当前日期及调用凭证绑定的确定性每日语料。

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**source** | Option<**String**> | 语料库来源过滤，支持逗号分隔多个值。 |  |
**category** | Option<**String**> | 语料分类过滤，支持逗号分隔多个值。 |  |
**tag** | Option<**String**> | 语料标签过滤，支持逗号分隔多个值。 |  |

### Return type

[**models::GetSayingDaily200Response**](get_saying_daily_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_saying_list

> models::GetSayingList200Response get_saying_list(source)
一言语料库目录

返回可用的语料库、分类与标签目录。

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**source** | Option<**String**> | 按语料库来源过滤，支持逗号分隔多个值。 |  |

### Return type

[**models::GetSayingList200Response**](get_saying_list_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_saying_moment

> models::GetSayingMoment200Response get_saying_moment(source, category, tag)
按当前时段推荐一言

根据当前时间段自动推荐贴合心境的语料。

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**source** | Option<**String**> | 语料库来源过滤，支持逗号分隔多个值。 |  |
**category** | Option<**String**> | 语料分类过滤，支持逗号分隔多个值。 |  |
**tag** | Option<**String**> | 语料标签过滤，支持逗号分隔多个值。 |  |

### Return type

[**models::GetSayingMoment200Response**](get_saying_moment_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_saying_random

> models::GetSayingRandom200Response get_saying_random(mode, scene, source, category, tag)
一言（随机/每日/场景/此刻）

一言接口，返回一条随机语录。通过 `mode` 参数切换四种返回方式，并支持按来源、分类、标签过滤。  ## 四种模式（`mode`） - **`random`（默认）**：每次调用随机返回一条语录。 - **`daily`**：同一天内返回固定的同一条，适合每日打卡、签到等场景。 - **`recommend`**：配合 `scene` 参数，返回指定场景（如 `night`、`morning`）的语录。 - **`moment`**：根据请求时所处时段，自动返回应景语录。  ## 语言控制 语料分中英文两类，可通过 `source` 或 `category` 控制： - 需要中文：`source` 选「综合句子语料库 / 曹星宇句子集」，或 `category` 选中文分类（如 影视、文学、诗词）。 - 需要英文：`source` 选「Quotable / 英文历史名言」。  ## 使用须知 > [!NOTE] > - `source`、`category`、`tag` 支持多值，用英文逗号 `,` 或分号 `;` 分隔。 > - `scene` 仅在 `mode=recommend` 时生效且必填，其他模式下会被忽略。 > - 请求示例： >   - 随机：`GET /api/v1/saying/random` >   - 每日：`GET /api/v1/saying/random?mode=daily` >   - 场景：`GET /api/v1/saying/random?mode=recommend&scene=night` >   - 此刻：`GET /api/v1/saying/random?mode=moment`

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**mode** | Option<**String**> | 运行模式。不传或 random 为随机一言；可选 daily、recommend、moment。 |  |[default to random]
**scene** | Option<**String**> | 推荐场景。当 mode=recommend 时必填，例如 night、morning、work 等。请从[支持的场景列表](#enum-list)中选择。 |  |
**source** | Option<**String**> | 语料来源过滤。支持重复传参，或使用逗号/分号分隔多个值。请从[支持的来源列表](#enum-list)中选择。 |  |
**category** | Option<**String**> | 分类过滤。支持重复传参，或使用逗号/分号分隔多个值。请从[支持的分类列表](#enum-list)中选择。 |  |
**tag** | Option<**String**> | 标签过滤。支持重复传参，或使用逗号/分号分隔多个值。请从[支持的标签列表](#enum-list)中选择。 |  |

### Return type

[**models::GetSayingRandom200Response**](get_saying_random_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_saying_recommend

> models::GetSayingRecommend200Response get_saying_recommend(scene, source, category, tag)
按场景推荐一言

根据传入的场景参数（scene）推荐匹配的语料。

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**scene** | Option<**String**> | 推荐场景标识。 |  |
**source** | Option<**String**> | 语料库来源过滤，支持逗号分隔多个值。 |  |
**category** | Option<**String**> | 语料分类过滤，支持逗号分隔多个值。 |  |
**tag** | Option<**String**> | 语料标签过滤，支持逗号分隔多个值。 |  |

### Return type

[**models::GetSayingRecommend200Response**](get_saying_recommend_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## post_saying_match

> models::PostSayingMatch200Response post_saying_match(post_saying_match_request)
按文本关键词匹配一言

按输入文本对语料库进行关键词匹配评分并返回最相关的语料列表。

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**post_saying_match_request** | [**PostSayingMatchRequest**](PostSayingMatchRequest.md) |  | [required] |

### Return type

[**models::PostSayingMatch200Response**](post_saying_match_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

