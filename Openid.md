# 用于获取openid的接口

请参考微信公众平台oauth接口流程使用本接口


1 获取微信oauth的code

页面跳转到`/tool/v1/get_weixin_oauth_code`
注意这里的签名放在get参数里而不是http头中

并带上get参数如下

| 参数名 | 是否必须 | 说明 |
| :---- | :---- | :---- |
| app_code | 是 | 开发者识别码|
| redirect_uri | 是 | 回调地址 |
| sign  | 否 | 根据统一签名方式得到的签名 |

URL 如
```
https://openapi-test.qfpay.com/tool/v1/get_weixin_oauth_code?app_code=4A7D18AF8496425193E510DEC8E9526F&redirect_uri=http://test.qfpay.com/get_code&sign=7053a00d838748f4401be12a835d3087
```

2 获取openid

使用上一步获取到的code换取openid`/tool/v1/get_weixin_openid`
本接口签名方式同之前，放在HTTP头中

| 参数名  | 说明 |
| :---- | :---- |
| code | 之前获取到的code |

应答

| 参数名  | 说明 |
| :---- | :---- |
| openid |  微信openid |
