#### 添加分类

地址：`/goods/v1/add_cate`

接口功能：添加商品分类

请求类型：POST

调用参数

| 参数名 | 是否必须 | 说明     |
| :----  | :----    | :----    |
| name   | 是       | 分类名称 |
| descr  | 否       | 分类描述 |
| weight | 否       | 分类权重 |

返回结果

| 参数名  | 说明   |
| :----   | :----  |
| cate_id | 分类id |

#### 修改分类

地址：`/goods/v1/modify_cate`

接口功能：修改分类信息

请求类型：POST

调用参数

| 参数名    | 是否必须 | 说明            |
| :----     | :----    | :----           |
| cate_id   | 是       | 分类id          |
| name      | 否       | 分类名称        |
| descr     | 否       | 分类描述        |
| weight    | 否       | 分类权重默认100 |
| available | 否       | 1启用  0禁用    |

#### 查询分类

地址：`/goods/v1/query_cate`

接口功能：查询分类信息

请求类型：POST GET

调用参数

| 参数名    | 是否必须 | 说明         |
| :----     | :----    | :----        |
| cate_id   | 否       | 分类id       |
| limit | 否       | 查询每页个数   |
| offset | 否       | 查询偏移数 |

返回参数

| 参数名  | 说明     |
| :----   | :----    |
| cate_id | 分类id   |
| name    | 分类名称 |
| descr   | 分类描述 |
| weight       | 分类权重 |

```
{
    "data": {
        "cate_list": [
            {
                "cate_id": "6171949838561785683",
                "descr": "\u4fee\u6539\u4e86\u7684\u63cf\u8ff0",
                "name": "\u4fee\u6539\u7684\u6d4b\u8bd5\u5206\u7c7b",
                "weight": 100
            }
        ]
    },
    "respcd": "0000",
    "resperr": "",
    "respmsg": ""
}
```


#### 添加商品

地址：`/goods/v1/add_goods`

接口功能：添加商品信息

请求类型：POST

调用参数

| 参数名  | 是否必须 | 说明           |
| :----   | :----    | :----          |
| name    | 是       | 商品名称       |
| cate_id | 是       | 商品id         |
| descr   | 否       | 商品描述       |
| info    | 否       | 商品描述       |
| spec    | 否       | 商品规格       |
| txamt   | 否       | 商品金额单位分 |
| unionid   | 否       | 商品关联id |
| origamt   | 否       | 商品原金额单位分 |
| img     | 否       | 商品主图片     |
| weight    | 否       | 商品权重 |

返回结果

| 参数名  | 说明   |
| :----   | :----  |
| goods_id | 商品id |
| unionid | 商品联系id |

>  同一unionid的商品，是相互关联了

#### 修改商品

地址：`/goods/v1/modify_goods`

接口功能：修改商品信息

请求类型：POST

调用参数

| 参数名    | 是否必须 | 说明            |
| :----     | :----    | :----           |
| goods_id  | 是       | 商品id          |
| cate_id   | 否       | 分类id          |
| name      | 否       | 商品名称        |
| descr     | 否       | 商品描述        |
| info      | 否       | 商品详情        |
| spec      | 否       | 商品规格        |
| txamt     | 否       | 商品金额单位分  |
| origamt     | 否       | 商品原金额单位分  |
| img       | 否       | 商品主图片      |
| weight    | 否       | 商品权重默认100 |
| available | 否       | 1启用  0禁用    |

#### 查询商品

地址：`/goods/v1/query_goods`

接口功能：查询商品信息

请求类型：POST GET

调用参数

| 参数名   | 是否必须 | 说明   |
| :----    | :----    | :----  |
| cate_id  | 否       | 分类id |
| goods_id | 否       | 商品id |
| unionid  | 否       | 关联id |
| limit | 否       | 查询每页个数   |
| offset | 否       | 查询偏移数 |

返回参数

| 参数名   | 说明           |
| :----    | :----          |
| goods_id | 商品id         |
| cate_id  | 分类id         |
| unionid  | 关联id         |
| name     | 商品名称       |
| descr    | 商品描述       |
| info     | 商品详情       |
| spec     | 商品规格       |
| txamt    | 商品金额单位分 |
| origamt    | 商品原金额单位分 |
| img      | 商品主图片     |
| weight      | 商品权重 |

```
{
    "data": {
        "goods_list": [
            {
                "cate_id": "6171949838561785683",
                "descr": "\u6d4b\u8bd5\u5546\u54c1\u63cf\u8ff0",
                "goods_id": "6175327539751837011",
                "img": "http://xxxxx.com/1.jpg",
                "info": "\u6d4b\u8bd5\u5546\u54c1\u8be6\u60c5",
                "name": "\u6d4b\u8bd5\u5546\u54c1",
                "spec": "\u4e2a",
                "txamt": "1",
                "origamt": "1",
                "txcurrcd": "CNY",
                "unionid": "6175608464989510995",
                "weight": 100
            }
        ]
    },
    "respcd": "0000",
    "resperr": "",
    "respmsg": ""
}
```
