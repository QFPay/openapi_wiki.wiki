## 钱方开放平台2.0 接口文档

### 业务流程
#### 微信刷卡（反扫）
![](https://raw.githubusercontent.com/QFPay/openapi_wiki/master/img/s.jpg)


### 编码
如无特别说明，以下所有接口参数返回使用UTF-8编码

### 公共参数
#### 请求地址：
正式： `https://openapi.qfpay.com`
测试： `https://openapi-test.qfpay.com`

推介使用测试环境接入


#### 请求：

http头部需要设置以下两项：

`X-QF-APPCODE`: 分配给开发者的appcode

`X-QF-SIGN`: 按照签名算法生成的签名

请求为http表单形式，或URL上带参数形式。
如：https://openapi.qfpay.com/trade/v1/payment?txamt=1&out_trade_no=1231231231231231

#### 应答：

HTTP头部会设置以下项：

`X-QF-SIGN`: 签名

应答返回数据是一个json字符串

公共返回参数：

| 参数名  | 说明 |
| :---- | :---- |
| respcd | 错误代码，成功返回0000, 其他结果（1143，1145除外）为失败。其中返回1143,1145表示交易中，需要继续查询交易结果 |
| resperr | 错误描述 |
| respmsg | 调试信息 |

#### 子商户模式
如果需要完成子商户模式的交易，在原有接口的post参数中添加`mchid`用于标识子商户身份
关于子商户模式，可以联系技术支持了解

### 签名算法

#### 请求：

1. 将所有非空参数按照参数名升序排列。  
参数列表为 ：  
 `abc=value1  bcd=value2  bad=value3`   
排序结果为 ：   
 `abc=value1  bad=value3  bcd=value2`
2. 将所有参数用&连接得到待签名字符串。  
    `abc=value&bad=value&bcd=value`
3. 将字符串和分配给开发者的`KEY`拼起来。  
    `abc=value&bad=value&bcd=valueMyKey`
4. 将拼接起来的字符串做MD5运算，`MD5(abc=value&bad=value&bcd=valueMyKey)`
    将此签名结果存到http头部X-QF-SIGN字段

#### 应答：
1. 从http头部X-QF-SIGN字段取到签名
2. 将http应答所有内容body部分和`KEY`拼接起来，再整个做MD5，得到的签名值和X-QF-SIGN中的签名对比一样则验证成功


签名python示例代码：

```
import hashlib

unicode_to_utf8 = lambda s: s.encode('utf-8') if isinstance(s, unicode) else s
# 请求签名 data为数据字典
def make_req_sign(data, key):
    keys = data.keys()
    keys.sort()

    p = []
    for k in keys:
        k = unicode_to_utf8(k)
        v = unicode_to_utf8(data[k])
        p.append('%s=%s'%(k,v))

    unsign_str = '&'.join(p) + unicode_to_utf8(key)
    s = hashlib.md5(unsign_str).hexdigest()
    return s.upper()

# 应答签名 data为返回的整个内容数据字符串
def make_resp_sign(data, key):
    unsign_str = unicode_to_utf8(data) + unicode_to_utf8(key)
    s = hashlib.md5(unsign_str).hexdigest()
    return s.upper()


```

### 异步消息通知

注意：异步消息通知有可能由于外部因素造成延迟，所以对实时要求高的场景请查询

异步消息通知地址在系统后台设定好后，交易成功会以json格式POST到设定好的异步通知地址上。字段如下：

| 参数名  | 说明 |
| :---- | :---- |
| notify_type | 通知类型 payment | 
| syssn | 交易唯一号 |
| orig_syssn | 原交易流水号 |
| out_trade_no | 外部订单号 |
| pay_type | 支付方式 |
| txdtm | 发起交易时间 |
| txamt | 总金额, 单位分 |
| respcd | 交易结果码。成功为0000 |
| sysdtm | 系统交易时间 |
| cancel | 撤销／退款标记 0.未退款 2.已退款|
| goods_name | 商品名称 |
| goods_info | 商品描述 |
| ext | 扩展信息 |

收到通知后，接收方输出 SUCCESS 表示已处理，否则会24小时内多次尝试发送通知。

### 支付API

##### 1.消费

地址: `/trade/v1/payment`  
描述: 发起消费交易


###### 请求参数:

| 参数名 | 是否必须 | 说明 |
| :---- | :---- | :---- |
| txamt | 是 | 支付金额，单位分|
| txcurrcd | 是 | 币种  港币：HKD 人民币：CNY [?](https://en.wikipedia.org/wiki/ISO_4217) |
| pay_type | 是 | 支付类型 支付宝扫码:800101 支付宝反扫:800108 微信扫码:800201 微信刷卡:800208 微信公众号支付:800207  微信APP支付: 800210|
| out_trade_no | 是 | 外部订单号 |
| txdtm | 是 | 请求方交易时间 格式为YYYY-mm-dd HH:MM:DD |
| goods_name | 是 | 商品名称或标示 |
| sub_openid | 否 | 微信公众号支付时的openid |
| limit_pay | 否 | 微信扫码或微信反扫的时候该参数值指定为`no_credit`禁止使用信用卡支付|
| auth_code | 否 | 反扫时的码 | 
| udid | 否 | 设备唯一id |

###### 应答参数: 

| 参数名 | 说明 |
| :---- | :---- |
| syssn | 钱台流水号 |
| txamt |  支付金额，单位分|
| txcurrcd | 币种 |
| pay_type | 支付类型 |
| out_trade_no | 外部订单号 |
| txdtm | 请求方交易时间 |
| sysdtm |  系统时间|
| qrcode | 扫码时返回，二维码内容 |
| pay_params | 微信公众号支付返回，唤起微信支付的参数 |


应答：

```
 {
    "pay_type": "800201", 
    "out_trade_no": "111111", 
    "resperr": "交易成功", 
    "txdtm": "2015-12-15 14:09:38", 
    "respmsg": "", 
    "txamt": "1", 
    "syssn": "20151215016247", 
    "txcurrcd": "CNY", 
    "qrcode": "weixin://wxpay/bizpayurl?pr=xxxxxxx", 
    "respcd": "0000", 
    "sysdtm": "2015-12-15 14:09:38"
}
```

   
##### 2. 订单查询
地址: `/trade/v1/query`  
描述: 查询交易信息  
备注: 此接口单次查询最多查询一个月，如有需要，请多次请求
   
###### 请求参数:
   
| 参数名 | 是否必须 | 说明 |
| :---- | :---- | :---- |
| syssn | 否 | 钱台订单号, 多个以英文逗号区分开 |
| out_trade_no | 否 | 外部订单号, 多个以英文逗号区分开 |
| pay_type | 否 | 支付方式, 多个以英文逗号区分开|
| respcd | 否 | 交易返回码 , 默认全部返回码 |
| start_time | 否 | 开始时间 YYYY-MM-DD HH:mm:ss 默认本月开始|
| end_time | 否 | 结束时间 YYYY-MM-DD HH:mm:ss 默认本月结束时间|
| page | 否 | 页数 默认1|
| page_size | 否 | 每页显示数量 默认10|


##### 应答参数: 

| 参数名  | 说明 |
| :---- | :---- |
| page | 页数 |
| page_size | 每页数 |
| data | 交易数据，为list。里面的字段在下面描述 |


| 参数名  | 说明 |
| :---- | :---- |
| syssn | 交易唯一号 |
| out_trade_sn | 外部订单号 |
| pay_type | 支付方式 |
| order_type | 订单类型: payment 或refund |
| txdtm | 发起交易时间 |
| txamt | 总金额 |
| sysdtm | 系统交易时间 |
| cancel | 撤销／退款标记 0正常交易 2已撤销 3已退货 |
| respcd | 交易结果码。成功为0000 |
| goods_name | 商品名称 |
| goods_info | 商品描述 |
| ext | 扩展信息 |


应答：

```
{
    "page": 1,
    "resperr": "请求成功", 
    "page_size": 10, 
    "respmsg": "", 
    "respcd": "0000", 
    "data": [
        {
            "pay_type": "800201", 
            "sysdtm": "2015-12-15 14:09:38", 
            "txcurrcd": "CNY", 
            "txdtm": "2015-12-15 14:09:38", 
            "txamt": "1", 
            "out_trade_no": "111111", 
            "syssn": "20151215016247", 
            "cancel": "0", 
            "respcd": "0000", 
            "errmsg": "交易成功"
        }
    ]

}
```


   
##### 3. 关闭
地址: /trade/v1/close  
描述: 关闭交易。如果之前交易未完成，关闭后将不能再支付。如果已经支付完成，部分支付方式会退回款项。
   
##### 请求参数:
   
| 参数名 | 是否必须 | 说明 |
| :---- | :---- | :---- |
| syssn | 否 | 原交易唯一号 |
| out_trade_no | 否 | 原交易外部订单号 |
| txamt | 是 | 金额 |
| txdtm | 是 | 请求方时间 |
| udid | 否 | 设备唯一id |

其中syssn和out_trade_no必须传递一个


##### 应答参数: 

| 参数名  | 说明 |
| :---- | :---- |
| syssn |  关闭交易唯一号 |
| orig_syssn|  原订单号 |
| txdtm | 请求方时间 |
| txamt | 金额 |
| sysdtm | 系统交易时间 |

   
   
##### 4. 退款
地址: /trade/v1/refund  
描述: 用于对已支付订单进行退款操作
   
##### 请求参数:

| 参数名 | 是否必须 | 说明 |
| :---- | :---- | :---- |
| syssn | 是 | 原交易唯一号 |
| out_trade_no | 是 | 退款号，并非原交易订单号 |
| txamt | 是 | 金额 |
| txdtm | 是 | 请求方时间 |
| udid  | 否 | 设备唯一id |

##### 应答参数: 

| 参数名  | 说明 |
| :---- | :---- |
| syssn |  退款交易唯一号 |
| orig_syssn|  原订单号 |
| txamt | 金额 |
| txdtm | 请求方时间 |
| sysdtm | 系统交易时间 |


应答：

```
{
    "txdtm": "2015-12-15 14:26:19", 
    "resperr": "交易成功", 
    "respmsg": "", 
    "txamt": "1", 
    "syssn": "20151215016248", 
    "orig_syssn": "20151215016249",
    "respcd": "0000", 
    "sysdtm": "2015-12-15 14:26:19"
}
```
