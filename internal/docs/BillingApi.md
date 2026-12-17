# \BillingApi

All URIs are relative to *https://uapis.cn*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_billing_balance**](BillingApi.md#get_billing_balance) | **GET** /billing/balance | 查询账户余额与配额快照



## get_billing_balance

> models::GetBillingBalance200Response get_billing_balance()
查询账户余额与配额快照

使用 API Key 查询当前账户余额、积分与配额桶快照；匿名请求时返回当前访客 IP 的免费月度配额快照。

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::GetBillingBalance200Response**](get_billing_balance_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

