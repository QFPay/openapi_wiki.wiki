#### 用户注册

地址：`/mch/v1/signup`

请求类型：POST

调用参数

| 参数名 | 是否必须 | 说明 |
| :---- | :---- | :---- |
|mode|否| mchnt商户正常注册， 如果不传，则默认mchnt |
|username | 否 | 用户名（注册手机号）|如果不传，则注册成功后系统自动返回，格式：8+随机8位数字|
|password | 否| 密码，如果不传，则默认为身份证号后六位|
|banktype| 否 | 账户类型，1为对私，2为对公 ，如果不传默认为1对私，|
|usertype| 否 |  小微 2个体 3企业，不传默认为1| 
|idnumber| 是 |  用户身份证号 格式：18位纯数字或17位纯数字+X/x |
|legalperson|否|法人姓名(不填同bankuser) 若banktype为2，则该项必传。不超过25个字，可填除数字以外的所有字符。|
|name|否|商户姓名(不填同bankuser)不超过25个字。|
|shopname|是|店铺名称 字符必须是中英文或数字或中英文括号，并且不超过20个字。|
|shoptype_id| 否 | 商户类别id 有数据验证是否对应我方后台支持的编号信息。|
|salesman_mobile | 是 | 商户绑定的业务员 验证是否为该渠道对应的业务员手机号 验证该渠道通过传入参数head头信息中app_code对应的渠道编号与该绑定业务员所属渠道是否为同一渠道编号|
|bankuser | 是 | 开户名 不超过25个字。|
|bankaccount|是|开户银行号|
|headbankname | 是 | 所属总行名称(如 工商银行) |
|bankname|是|支行名称 (如 燕北支行) 有验证是否是headbankname值的所属支行。|
|bankcode|是|联行号 有验证是否是bankname值对应的联行号。|
|idstatdate|否|身份证有效开始日期(格式：2016-01-05)|
|idenddate|否|身份证有效截止日期(格式：2017-01-05)|
|bankprovince|是|支行所在省份|
|bankcity|是|支行所属城市 有验证是否是对应bankprovince值所属城市。|
|bankmobile|否|开户银行预留手机号 如果banktype为1 必填|
|jdpay_ratio|否|京东费率|
|tenpay_ratio|是|微信支付费率|
|debit_ratio|否|借记卡费率|
|qqpay_ratio|否|qq钱包费率|
|alipay_ratio|是|支付宝费率|
|credit_ratio|否|信用卡费率|
|province|是|所在省份|
|city|是|所在市 有验证是否属于province|
|address|是|详细地址 (如t3a17) 字符必须是中英文或数字或中英文括号，字数不超过60个字|
|landline|否|座机|
|longitude|否|经度|
|latitude|否|纬度|
|idcardfront|是|身份证正面/法人身份证正面|
|idcardback|是|身份证背面/法人身份证背面|
|idcardinhand|是|手持身份证照|
|shopphoto|是|经营场所/经营场所外景照片|
|goodsphoto|是|所售商品/经营场所内景照片|
|licensephoto|否|营业执照 如果banktype为2 则必填|
|taxphoto|否|税务登记证 | 
|orgphoto|否|组织机构代码证  |
|openlicense|否|开户许可证 如果banktype为2 则必填 |
|bankcardfront|否|收款银行卡正面照片  |
|authcertphoto|否|授权书照片  |
|authidcardfront|否|被授权法人身份证正面  |
|authidcardback|否|被授权法人身份证背面  |


返回结果

| 参数名  | 说明 |
| :---- | :---- |
| mchid | 商户id |
| username | 账号 |

```
{
    "resperr": "请求成功", 
    "respmsg": "", 
    "respcd": "0000", 
    "data": {
        "mchid":"abcde",
        "username": "842836597"
    }
}
```

#### 用户证件补充

地址：`/mch/v1/uploadcert`

接口功能：用户补充证件接口，暂定为只可以补充证件图片

请求类型：POST

调用参数

| 参数名                | 是否必须 | 说明                                                  |
| :----                 | :----    | :----                                                 |
| mchid                 | 是       | 商户id                                                |
| taxphoto              | 否       | 图片，税务登记证                                      |
| orgphoto              | 否       | 图片，组织机构代码证                                  |
| openlicense           | 否       | 图片，开户许可证                                      |
| authcertphoto         | 否       | 图片，授权书照片                                      |
| authidcardfront       | 否       | 图片，被授权人身份证正面                              |
| authidcardback        | 否       | 图片，被授权人身份证背面                              |
| authbankcardfront     | 否       | 图片，被授权人银行卡正面                              |
| authbankcardback      | 否       | 图片，被授权人银行卡背面（手写本人签名）              |
| rentalagreement       | 否       | 图片，租赁协议，产权证明，市场管理方证明/店铺租赁合同 |
| delegateagreement     | 否       | 图片，业务代理合同或者协议                            |
| insurancecert         | 否       | 图片，经营保险代理业务许可证，保险兼业                |
| licensephoto1         | 否       | 图片，营业执照照片                                    |
| foodcirculationpermit | 否       | 图片，食品流通许可证                                  |
| foodhygienelicense    | 否       | 图片，食品卫生许可证                                  |
| foodservicelicense    | 否       | 图片，餐饮服务许可证                                  |

返回结果

| 参数名  | 说明 |
| :---- | :---- |


```
{
    "resperr": "请求成功", 
    "respmsg": "", 
    "respcd": "0000", 
    "data": {}
}
```

#### 用户注册信息查询

地址：`/mch/v1/query`

接口功能：用于查询用户的注册信息

请求类型：GET

调用参数

| 参数名 | 是否必须 | 说明 |
| :---- | :---- | :---- |
| mchid | 否 | 商户id |
| username | 否 | 用户名，即手机号码 |

返回结果

| 参数名  | 说明 |
| :---- | :---- |
|  bankprovince| 银行所属省 |
|  telephone| 座机号码 |
|  legalperson| 法人姓名 |
|  bankaccount| 开户银行账号 |
|  city| 城市 |
|  state| 审核状态，(0, 等待基本信息),(1, 等待上传凭证),(3, 审核中),(4, 等待审核),(5, 审核通过),(6, 自动审核失败，待人工审核),(7, 审核拒绝),(8, 审核失败),(9, 等待复审),(10, 自动审核成功), |
|  shopname| 商店名 |
|  latitude| 纬度 |
|  province| 省份 |
|  bankcity| 银行所属市 |
|  bankuser| 开户名 |
|  brchbank_code| 联行号 |
|  address| 地址 |
|  provision| 提供哪些商品 |
|  name| 用户的中文名字 |
|  headbankname| 总行名 |
|  longitude| 经度 |
|  idnumber| 身份证号 |
|  banktype| 银行类型 |


```
{
    "resperr": "", 
    "respcd": "0000", 
    "respmsg": "", 
    "data": {
                "bankprovince": "北京市", 
                "telephone": "010-12345678", 
                "legalperson": "张三", 
                "bankaccount": "6000224002244123123", 
                "city": "北京市", 
                "bankname": "中国工商银行三门峡分行渑池县支行", 
                "shopname": "武大炊饼", 
                "state": 9, 
                "latitude": 12.34567, 
                "province": "北京市", 
                "bankcity": "北京市", 
                "bankuser": "lihongyan", 
                "brchbank_code": "2", 
                "user": 21009722, 
                "address": "北京市北京市望京soho", 
                "provision": "炊饼", 
                "name": "武大郎", 
                "headbankname": "中国工商银行", 
                "longitude": 67.12345, 
                "idnumber": "230123453576935", 
                "banktype": 1
    }
}
```
