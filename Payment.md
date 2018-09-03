## 钱方开放平台2.0 接口文档

### 业务流程
#### 微信刷卡（反扫）
![](https://raw.githubusercontent.com/QFPay/openapi_wiki/master/img/s.jpg)



### 支付API

##### 1.消费

地址: `/trade/v1/payment`  
描述: 发起消费交易


###### 请求参数:

| 参数名 | 是否必须 | 说明 |
| :---- | :---- | :---- |
| txamt | 是 | 支付金额，单位分|
| txcurrcd | 是 | 币种  港币：HKD 人民币：CNY [?](https://en.wikipedia.org/wiki/ISO_4217) |
| pay_type | 是 | 支付类型 支付宝扫码:800101 支付宝反扫:800108 支付宝服务窗:800107 微信扫码:800201 微信刷卡:800208 微信公众号支付:800207  微信APP支付: 800210|
| out_trade_no | 是 | 外部订单号，外部订单唯一标示 |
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


 当busicd为公众号支付时，pay_params参数如下：

| 参数名 | 说明 |
| :---- | :---- |
| appId | 微信appid |
| nonceStr | 随机码 |
| package | 微信参数 |
| prepay_id | 预下单id |
| signType | 签名类型 |
| paySign | 签名 |
| timeStamp | 时间戳 |

把以上参数传给jssdk

 当busicd为app支付时，pay_params参数如下：

| 参数名 | 说明 |
| :---- | :---- |
| appid | 微信appid |
| noncestr | 随机码 |
| package | 微信参数 |
| partnerid | 微信商户号 |
| prepayid | 预下单id |
| sign | 签名 |
| timestamp | 时间戳 |

将以上参数输入到app sdk的参数里即可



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

##### 5. 公众号支付简化版

地址: `/trade/v1/h5pay`  
描述: `发起微信公众号支付` 

注意: `只需要GET方式跳转到此url并带上参数即可，其内部会自动跳转到微信完成openid获取等一系列工作。此接口appcode和sign改为通过参数传递，不需要其他接口的http头部设置的方式。` 


###### 请求参数:

| 参数名 | 是否必须 | 说明 |
| :---- | :---- | :---- |
| app_code | 是 | 同上 |
| txamt | 是 | 支付金额，单位分|
| out_trade_no | 是 | 外部订单号，外部订单唯一标示 |
| txdtm | 是 | 请求方交易时间 格式为YYYY-mm-dd HH:MM:DD |
| goods_name | 否 | 商品名称或标示 |
| redirect_uri | 是 | 支付成功后点击完成跳转页面 |
| mchid | 否 | 如果有子商户，传子商户id |
| sign | 是 | 签名结果 |


例子：

跳转到URL： https://openapi-test.qfpay.com/trade/v1/h5pay?goods_name=%E6%B5%8B%E8%AF%95&redirect_uri=http%3A%2F%2Fwww.baidu.com&app_code=AAAAAAAAAAAAAAAABBBBBBBBBBBBBBBB&txdtm=2018-06-20+13%3A04%3A53&txamt=2&out_trade_no=047093&sign=D05F30AEB06D0C1A3A4529FB499B25E0

完成支付后，页面会跳转到

http://www.baidu.com








