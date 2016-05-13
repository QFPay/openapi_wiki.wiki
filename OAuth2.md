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
  "userid": 1000
}
```

### 可用access_token调用的接口

#### 用户基本信息baseinfo

地址：`/user/v1/baseinfo`

请求类型：POST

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
    "userid": 10000
  },
  "respcd": "0000",
  "resperr": "",
  "respmsg": ""
}
```
