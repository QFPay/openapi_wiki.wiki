
#### 区域信息

地址：`/tool/v1/area`

接口功能：用于查询所有区域信息

请求类型：GET

调用参数
无

返回结果

| 参数名    | 说明   |
| :----     | :----  |
| area_id   | 区域id |
| area_name | 区域名 |


```
{
    "resperr": "请求成功", 
    "respmsg": "", 
    "respcd": "0000", 
    "data": {
        "area_list":[ 
            {
                "area_id": 11,
                "area_name": "北京市"
            },
            {
                "area_id": 12,
                "area_name": "天津市"
            },
        ]
    }
}
```


#### 城市信息

地址：`/tool/v1/city`

接口功能：用于查询某个区域的所有城市信息

请求类型：GET

调用参数

| 参数名  | 是否必须 | 说明   |
| :----   | :----    | :----  |
| area_id | 是       | 区域id |

返回结果

| 参数名    | 说明   |
| :----     | :----  |
| city_id   | 城市id |
| city_name | 城市名 |


```
{
    "resperr": "请求成功", 
    "respmsg": "", 
    "respcd": "0000", 
    "data": {
        "city_list":[ 
            {
                "city_id": 420,
                "city_name": "杭州市"
            },
            {
                "city_id": 421,
                "city_name": "宁波市"
            },
        ]
    }
}
```


#### 总行信息

地址：`/tool/v1/headbank`

接口功能：用于查询所有的总行信息

请求类型：GET

调用参数
无

返回结果

| 参数名        | 说明                                       |
| :----         | :----                                      |
| headbank_no   | 总行编号                                   |
| headbank_name | 总行名                                     |
| iscommon      | 是否为常用银行，1为常用银行，0为不常用银行 |
| csphone       | 客服电话                                   |
| headbank_id   | 总行id                                     |


```
{
    "resperr": "请求成功", 
    "respmsg": "", 
    "respcd": "0000", 
    "data": {
        "headbank_list":[ 
            {
                "headbank_no": 102,
                "headbank_name": "中国工商银行",
                "iscommon": 1,
                "csphone": "95588",
                "headbank_id": 2
            },
            {
                "headbank_no": 103,
                "headbank_name": "中国农业银行",
                "iscommon": 1,
                "csphone": "95599",
                "headbank_id": 3
            },
        ]
    }
}
```


#### 支行信息

地址：`/tool/v1/branchbank`

接口功能：通过不同的条件查询某个城市的支行信息

请求类型：GET

调用参数

| 参数名      | 是否必须 | 说明                      |
| :----       | :----    | :----                     |
| city_id     | 是       | 城市id
| headbank_id | 否       | 总行id                    |
| keyword     | 否       | 查询关键字                |
| page        | 否       | 查询第几页的数据          |
| page_size   | 否       | 查询数据条数，默认为100条 |

返回结果

| 参数名        | 说明   |
| :----         | :----  |
| brchbank_no   | 联行号 |
| brchbank_name | 支行名 |
| headbank_id   | 总行id |


```
{
    "resperr": "请求成功", 
    "respmsg": "", 
    "respcd": "0000", 
    "data": {
        "branchbank_list":[ 
            {
                "brchbank_no": 102651000044,
                "brchbank_name": "中国工商银行股份有限公司成都航空路支行",
                "headbank_id": 2
            },
            {
                "brchbank_no": 102651000052,
                "brchbank_name": "中国工商银行股份有限公司成都同善桥南街支行",
                "headbank_id": 2
            },
        ]
    }
}
```

#### mcc信息

地址：`/tool/v1/mcc`

接口功能：用于查询所有mcc信息

请求类型：GET

调用参数
无

返回结果

| 参数名   | 说明    |
| :----    | :----   |
| mcc_id   | mcc_id  |
| mcc_name | mcc名字 |


```
{
    "resperr": "请求成功",
    "respmsg": "",
    "respcd": "0000",
    "data": {
        "mcc_list":[
            {
                "mcc_name": "女装",
                "mcc_id": 1001
            },
            {
                "mcc_name": "男装",
                "mcc_id": 1002
            },
        ]
    }
}
```
