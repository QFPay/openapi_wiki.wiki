#OAUTH2 授权认证

##OAuth2.0概述

OAuth2.0较1.0相比，整个授权验证流程更简单更安全，也是未来最主要的用户身份验证和授权方式。

关于OAuth2.0协议的授权流程可以参考下面的流程图，其中Client指第三方应用，Resource Owner指用户，
Authorization Server是我们的授权服务器，Resource Server是API服务器。

![image](http://www.sinaimg.cn/blog/developer/wiki/oAuth2_01.gif)

开发者可以先浏览OAuth2.0的接口文档，熟悉OAuth2.0的接口及参数的含义，然后我们根据应用场景各自说明如何使用OAuth2.0。




## 接口说明

### 请求用户授权code

地址：`/oauth/v2/authorize`

请求类型：GET

在用户客户端上打开该接口页面，会提示用户授权，如果授权成功，会回调到redirest_uri上

| 参数名 | 是否必须 | 说明 |
| :---- | :---- | :---- |
| client_id | 是 | 钱方分配的APPCODE |
| redirect_uri | 是 | 授权回调地址 |
| scope | 是 | 申请scope权限，如user_baseinfo |
| response_type | 是 | 固定值code |
| state | 否 | 自定义数据，会在回调的时候返回到回调地址 |

用户授权跳转后，带上参数

| 参数名  | 说明 |
| :---- | :---- |
| code | 用于获取access_token的code |
| state | 如果传递此参数，就会返回此参数 |

### 获取access_token

地址：`/oauth/v2/access_token`

请求类型：POST

为了数据安全，请确保在服务端调用此接口，获取的access_token用于后面的接口调用

调用参数

| 参数名 | 是否必须 | 说明 |
| :---- | :---- | :---- |
| client_id | 是 | 钱方分配的APPCODE |
| client_secret | 是 | 钱方分配的KEY |
| grant_type | 是 | 请求的类型，填写authorization_code |
| code | 是 | 调用authorize获得的code值。 |

返回结果

| 参数名  | 说明 |
| :---- | :---- |
| access_token | 用于后面接口条用的access_token|
| expires_in | 过期时间 |
| refresh_token | 用于刷新access_token过期时间的刷新token| 
| userid | 钱方用户id |


```
{
  "access_token": "dda83e2e-951d-4983-b03f-0d82008d2044",
  "expires_in": 7200,
  "refresh_token": "13dbd85f-1f85-48a6-9394-2371a09a3fa2",
  "token_type": "Bearer",
  "userid": "Ack"
}
```

### 可用access_token调用的接口

#### 用户基本信息baseinfo

地址：`/user/v1/baseinfo`

请求类型：GET

SCOPE: `user_baseinfo`

调用参数

| 参数名 | 是否必须 | 说明 |
| :---- | :---- | :---- |
| access_token | 是 | 之前授权获取的access_token |

返回结果

| 参数名  | 说明 |
| :---- | :---- |
| nickname | 商户名称 |
| userid | 用户id |

```
{
  "data": {
    "nickname": "钱方小店",
    "userid": "Ack"
  },
  "respcd": "0000",
  "resperr": "",
  "respmsg": ""
}
```

#### 用户信息info

地址：`/user/v1/info`

请求类型：GET

SCOPE: `user_info`

调用参数

| 参数名 | 是否必须 | 说明 |
| :---- | :---- | :---- |
| access_token | 是 | 之前授权获取的access_token |

返回结果

| 参数名  | 说明 |
| :---- | :---- |
| nickname | 商户名称 |
| userid | 用户id |
| longitude | 经度 |
| latitude | 纬度 |
| category | 商户行业分类 |
| region | 商户所属商圈|

```
{
  "data": {
    "nickname": "钱方小店",
    "userid": "Ack",
    "longitude": 1.111111,
    "latitude": 1.1111111,
    "category": ["餐饮", "快餐"],
    "region": "望京SOHO"
  },
  "respcd": "0000",
  "resperr": "",
  "respmsg": ""
}
```

#### 用户交易信息

地址：`/user/v1/tradelist`

请求类型：GET

SCOPE: `user_tradelist`

调用参数

| 参数名 | 是否必须 | 说明 |
| :---- | :---- | :---- |
| access_token | 是 | 之前授权获取的access_token |
| start_time | 是 | 查询起始时间，距现在不能超过三个月,格式为：2016-01-01 00:00:00|
| end_time | 是 | 查询截止时间，截止时间与起始时间必须是同一个月 |
| page | 是 | 查询第几页的数据 |
| page_size | 是 | 查询数据条数，最多不超过100条 |

返回结果

| 参数名  | 说明 |
| :---- | :---- |
| page | 查询第几页 |
| page_size | 查询当前条目数 |
| pay_type | 支付类型 |
| sysdtm | 系统时间 |
| txcurrcd | 交易币种 |
| txdtm | 交易时间 |
| txamt | 交易金额，以分为单位 |
| syssn | 系统流水号 |
| customer_id | 消费者id |

```
{
    "resperr": "请求成功", 
    "respmsg": "", 
    "respcd": "0000", 
    "data": {
        "page": 1,
        "page_size": 10, 
        "trade_list":[ 
            {
            "customer_id": 12345,
            "pay_type": "800201", 
            "sysdtm": "2015-12-15 14:09:38", 
            "txcurrcd": "CNY", 
            "txdtm": "2015-12-15 14:09:38", 
            "txamt": "1", 
            "syssn": "20151215016247", 
            }
        ]
    }
}
```
