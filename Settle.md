
#### 资金结算信息

地址：`/fund/v1/settle`

接口功能：用于查询最近30次结算信息

请求类型：GET

调用参数
无

返回结果

| 参数名    | 说明   |
| :----     | :----  |
| date   | 结算日期 |
| status | 结算状态，havepay 表示已正常结算 |
| payamt | 结算金额，单位分 |


```
{
    'data': [{'date': '2016-04-12', 'payamt': 10, 'status': 'havepay'},
           {'date': '2016-04-13', 'payamt': 2, 'status': 'havepay'},
           {'date': '2016-04-13', 'payamt': 7, 'status': 'havepay'},
           {'date': '2016-04-14', 'payamt': 2, 'status': 'havepay'},
           {'date': '2016-04-14', 'payamt': 6, 'status': 'havepay'},
           {'date': '2016-04-18', 'payamt': 4, 'status': 'havepay'},
           {'date': '2016-04-18', 'payamt': 12, 'status': 'havepay'},
           {'date': '2016-04-19', 'payamt': 2, 'status': 'havepay'},
           {'date': '2016-04-19', 'payamt': 2, 'status': 'havepay'},
           {'date': '2016-04-26', 'payamt': 182, 'status': 'havepay'},
           {'date': '2016-04-28', 'payamt': 27, 'status': 'havepay'},
           {'date': '2016-04-29', 'payamt': 61, 'status': 'havepay'},
           {'date': '2016-05-03', 'payamt': 5, 'status': 'havepay'},
           {'date': '2016-05-04', 'payamt': 12, 'status': 'havepay'},
           {'date': '2016-05-06', 'payamt': 5, 'status': 'havepay'},
           {'date': '2016-05-13', 'payamt': 1, 'status': 'havepay'},
           {'date': '2016-05-16', 'payamt': 2, 'status': 'havepay'},
           {'date': '2016-05-17', 'payamt': 10436, 'status': 'havepay'},
           {'date': '2016-05-18', 'payamt': 1, 'status': 'havepay'},
           {'date': '2016-05-26', 'payamt': 1, 'status': 'havepay'},
           {'date': '2016-05-27', 'payamt': 6, 'status': 'havepay'},
           {'date': '2016-06-03', 'payamt': 103, 'status': 'havepay'},
           {'date': '2016-06-06', 'payamt': 31, 'status': 'havepay'},
           {'date': '2016-06-08', 'payamt': 28, 'status': 'havepay'},
           {'date': '2016-06-13', 'payamt': 1, 'status': 'havepay'},
           {'date': '2016-06-23', 'payamt': 20081, 'status': 'havepay'},
           {'date': '2016-06-24', 'payamt': 1, 'status': 'havepay'},
           {'date': '2016-06-28', 'payamt': 2286, 'status': 'havepay'},
           {'date': '2016-06-28', 'payamt': 8, 'status': 'havepay'},
           {'date': '2016-06-30', 'payamt': 10, 'status': 'havepay'},
           {'date': '2016-07-07', 'payamt': 1, 'status': 'havepay'},
           {'date': '2016-07-09', 'payamt': 5, 'status': 'havepay'},
           {'date': '2016-07-12', 'payamt': 48721, 'status': 'havepay'},
           {'date': '2016-07-14', 'payamt': 2, 'status': 'havepay'},
           {'date': '2016-07-15', 'payamt': 1, 'status': 'havepay'}],
    'respcd': '0000',
    'resperr': '',
    'respmsg': ''
}
```

