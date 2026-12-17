# \FoodApi

All URIs are relative to *https://uapis.cn*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_food_ingredient**](FoodApi.md#get_food_ingredient) | **GET** /food/ingredient | 食材搜索
[**get_food_ingredient_detail**](FoodApi.md#get_food_ingredient_detail) | **GET** /food/ingredient/detail | 食材营养详情
[**get_food_recipe**](FoodApi.md#get_food_recipe) | **GET** /food/recipe | 菜谱搜索
[**get_food_recipe_detail**](FoodApi.md#get_food_recipe_detail) | **GET** /food/recipe/detail | 菜谱详情



## get_food_ingredient

> models::GetFoodIngredient200Response get_food_ingredient(keyword, page)
食材搜索

正在开发减脂打卡 App 或是健康饮食工具？只需输入如“白菜”、“鸡胸肉”等日常食材，立刻返回它的热量和健康评级。  ## 功能概述 调用此接口，你将获得一组按相关度排序的食材列表，通常第一页的第一条就是你要找的最佳匹配项。每条结果包含： - **食材编码 (`code`)**：食材的唯一标识，用于请求其完整的营养详情。 - **热量 (`calory`)**：食材每 100 克的基础热量（大卡）。 - **健康红绿灯 (`health_light`)**：直观的食用建议（1 为绿灯推荐食用，2 为黄灯适量食用，3 为红灯少量食用）。

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**keyword** | **String** | 食材关键词，长度不超过 64 个字符。 | [required] |
**page** | Option<**i32**> | 分页页码。范围 1-100。 |  |[default to 1]

### Return type

[**models::GetFoodIngredient200Response**](get_food_ingredient_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_food_ingredient_detail

> models::GetFoodIngredientDetail200Response get_food_ingredient_detail(name, code)
食材营养详情

想要精确计算一顿健身餐的碳水和蛋白质？或者为用户提供 GI/GL 升糖指数参考？这个接口能为你提供最详尽的食材营养档案。  ## 返回内容涵盖 - **核心营养素**：热量（大卡/千焦）、蛋白质、脂肪、碳水化合物、膳食纤维、钠含量。 - **血糖指标**：升糖指数 (`gi`) 与血糖负荷 (`gl`)，非常适合糖尿病饮食管理或低 GI 饮食场景。 - **饮食评价**：具体的食用健康建议（如“推荐食用”）。 - **度量单位换算 (`units`)**：提供类似“1 颗 ≈ 89 克 ≈ 12 大卡”的日常单位换算，解决用户“没带厨房秤”的痛点。  ## 查询方式二选一 接口支持传入 `name` (食材名称) 或 `code` (食材编码)。如果直接传入 `name`，系统会自动获取搜索匹配度最高的第一条数据；如果想确保 100% 精确，建议先调用「食材搜索」接口拿到 `code` 后再传入。

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**name** | Option<**String**> | 食材名称，如：小白菜。与 code 参数二选一。 |  |
**code** | Option<**String**> | 食材独有编码。与 name 参数二选一。 |  |

### Return type

[**models::GetFoodIngredientDetail200Response**](get_food_ingredient_detail_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_food_recipe

> models::GetFoodRecipe200Response get_food_recipe(keyword)
菜谱搜索

不知道今晚吃什么？或者想做一个“冰箱里剩什么就查什么”的智能助手？只需输入菜名或任意几样食材，接口就能返回海量的匹配菜谱。  ## 功能概述 搜索结果会返回菜谱的标题、精美封面图以及一个十分重要的 `id` 字段。这个 `id` 是一串特殊的标识符，你不需要关心它的组成规则，只需将它原封不动地传给「菜谱详情」接口，就能调出对应菜谱的详细图文教程。

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**keyword** | **String** | 菜名或食材关键词，长度不超过 64 个字符。 | [required] |

### Return type

[**models::GetFoodRecipe200Response**](get_food_recipe_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_food_recipe_detail

> models::GetFoodRecipeDetail200Response get_food_recipe_detail(id)
菜谱详情

拿到菜谱 ID 后，如何展示一份保姆级的做菜教程？这个接口直接为你返回完整的图文步骤。  ## 返回内容涵盖 - **食材用量清单 (`ingredients`)**：精确到具体用量（如“鸡蛋 4个”、“生抽 1勺”），方便用户准备备菜。 - **分步图文教程 (`steps`)**：将每一步的文字说明与配图按操作顺序排好，便于前端做滑动播放或列表渲染。 - **附加属性**：菜谱分类、综合评分（满分10分）等周边信息。  ## 参数说明 务必直接复用「菜谱搜索」接口返回的完整 `id` 字符串。不要对其进行截取或修改，否则可能导致无法识别。

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | 菜谱的唯一标识 ID。 | [required] |

### Return type

[**models::GetFoodRecipeDetail200Response**](get_food_recipe_detail_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

