#### 用户注册

地址：`/mch/v1/signup`

请求类型：POST

调用参数

| 参数名                | 是否必须 | 说明                                                  |
| :----                 | :----    | :----                                                 |
| username              | 是       | 用户名, 即手机号                                      |
| idnumber              | 是       | 身份证号                                              |
| name                  | 是       | 用户的中文名字                                        |
| province              | 是       | 省份                                                  |
| city                  | 是       | 城市                                                  |
| address               | 是       | 地址                                                  |
| shopname              | 是       | 商店名                                                |
| headbankname          | 是       | 总行名                                                |
| bankuser              | 是       | 开户名                                                |
| bankaccount           | 是       | 开户银行账号                                          |
| bankprovince          | 是       | 银行所属省                                            |
| bankcity              | 是       | 银行所属市                                            |
| bankname              | 是       | 银行名                                                |
| bankcode              | 是       | 联行号                                                |
| banktype              | 是       | 银行类型，1为对私， 2为对公                           |
| mcc_id                | 是       | mcc_id                                                |
| legalperson           | 否       | 法人姓名                                              |
| latitude              | 否       | 纬度                                                  |
| longitude             | 否       | 经度                                                  |
| post                  | 否       | 邮编                                                  |
| telephone             | 否       | 座机号码                                              |
| provision             | 否       | 提供哪些商品                                          |
| areaid                | 否       | 省份id                                                |
| cityid                | 否       | 城市id                                                |
| bankareaid            | 否       | 银行省份id                                            |
| bankcityid            | 否       | 银行城市id                                            |
| headbankid            | 否       | 总行id                                                |
| idcardfront           | 是       | 图片，身份证正面                                      |
| idcardback            | 是       | 图片，身份证反面                                      |
| licensephoto          | 是       | 图片，营业执照                                        |
| livingphoto           | 是       | 图片，法人或申请人近期生活照                          |
| goodsphoto            | 是       | 图片，所售商品/经营场所内景照片（公司内办公区）       |
| shopphoto             | 是       | 图片，经营场所，商户店面正门照（前台门头）            |
| taxphoto              | 否       | 图片，税务登记证（对公必选项，对私可选项）            |
| orgphoto              | 否       | 图片，组织机构代码证（对公必选项，对私可选项）        |
| openlicense           | 否       | 图片，开户许可证（对公必选项，对私可选项）            |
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
| mchid | 商户id |


```
{
    "resperr": "请求成功", 
    "respmsg": "", 
    "respcd": "0000", 
    "data": {
        "mchid":"abcde"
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
