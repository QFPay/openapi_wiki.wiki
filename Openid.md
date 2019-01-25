#### 1. 公众号支付之前获取openid

请参考微信公众平台oauth接口流程使用本接口

第一步： 获取微信oauth的code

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

第二步：获取openid

使用上一步获取到的code换取openid`/tool/v1/get_weixin_openid`
本接口签名方式同之前，放在HTTP头中

| 参数名  | 说明 |
| :---- | :---- |
| code | 之前获取到的code |

应答

| 参数名  | 说明 |
| :---- | :---- |
| openid |  微信openid |


第三步： 跳转到支付页面

获取支付参数后  到指定页面完成支付  后并跳转`https://o2.qfpay.com/q/direct`  并带上以下参数

| 参数名       | 说明           |
| :----        | :----          |
| mchntnm      | 商户名         |
| txamt        | 金额           |
| goods_name   | 商品名称       |
| redirect_url | 完成后跳转地址 |
| package      | 微信返回参数   |
| timeStamp    | 微信返回参数   |
| signType     | 微信返回参数   |
| paySign      | 微信返回参数   |
| appId        | 微信返回参数   |
| nonceStr     | 微信返回参数   |


#### 2. 反扫之前获取openid

地址: `/tool/v1/get_openid_by_authcode`  
描述: 发起消费交易


###### 请求参数:

| 参数名 | 是否必须 | 说明 |
| :---- | :---- | :---- |
| auth_code | 是 | 反扫时的码 |
| mchid | 否 | 如果有子商户，传子商户id |

###### 应答参数: 

| 参数名 | 说明 |
| :---- | :---- |
| mchid| 子商户号 |
| appid | 微信appid |
| openid | 微信openid |

