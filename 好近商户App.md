### Web调用好近商户App功能

* Web项目集成 [WebViewJavascriptBridge](https://github.com/QFPay/openapi_wiki/blob/master/jsbridge/WebViewJavascriptBridge.js)

* Web调用格式：

QFPAY.call(func, params, callback)

这里
func: 一个字符串标识功能
params: jsonObject 调用参数
callback: 回调函数 参数为jsonObject 

callback 在一些函数下可以不用但是必须填写 callback中ret代表处理结果

如无特殊说明，说有参数都是String类型

例：
```
// Native
import JSBridge from './WebViewJavascriptBridge'

/**
 * openUri 打开某功能
 * param: uri	打开的地址 http:// 或者nearmcht://
 * 返回值: ret	OK代表成功
 */
let openUri = (data, cb) => {
  JSBridge.H5CallNative({
    name: 'openUri',
    data: data || {},
    callback: (res) => {
      cb(res)
    }
  })
}
exports.openUri = openUri
```
* 支持的Uri

**nearmcht:// 开头为调用native页面**

**hjsh://  开头为调用native功能**

**http:// 开头为调用在线网页**

**/ 开头的为调用离线网页**

### 标准接口

#### alert

功能： 弹出调试，并显示确认按钮

| 参数      | 功能                 |
| ------- | ------------------ |
| title   | 弹出框的标题             |
| msg     | 需要显示的消息            |
| btnName | （可选）右边按钮的标题，左边默认取消 |

| 返回值    | 功能                   |
| ------ | -------------------- |
| ret    | OK代表成功               |
| status | cancel取消/success右边按钮 |
> 如果设置btnName，会显示两个选择按钮回调新增status字段，左边为取消返回，右边为btnName的值。如果不设置，只有一个按钮。

```js
QFPAY.call('alert', {
    title: '测试标题',
    msg: '测试 alert'
}, function(cb){
    console.log(cb.ret)
})
```

#### toast 

功能： 浮层显示消息

| 参数   | 功能      |
| ---- | ------- |
| msg  | 需要显示的消息 |

| 返回值  | 功能     |
| ---- | ------ |
| ret  | OK代表成功 |

```js
QFPAY.call('toast', {
    msg: '测试 提示'
}, function(cb){
    console.log(cb.ret)
})
```

#### close

功能： 关闭窗口

| 参数   | 功能                                       |
| ---- | ---------------------------------------- |
| type | 1 关闭当前窗口(不传该参数默认指关闭当前窗口)   2 关闭当前打开的所有web窗口 |

| 返回值  | 功能     |
| ---- | ------ |
| ret  | OK代表成功 |

```js
QFPAY.call('close', {
	type:"1"
}, function(cb){
    console.log(cb.ret)
})
```

#### navToUri

功能： 关闭当前打开的所有web窗口 并跳转到指定的uri 

| 返回值  | 功能     |
| ---- | ------ |
| ret  | OK代表成功 |

```js
QFPAY.call('navToUri', {
  	uri: 'hjsh://'
}, function(cb){
    console.log(cb.ret)
})
```

#### openUri

功能： 打开某功能

| 参数   | 功能                                    |
| ---- | ------------------------------------- |
| uri  | 打开的地址 http:// 或者hjsh:// 或者nearmcht:// |

| 返回值  | 功能            |
| ---- | ------------- |
| ret  | OK代表成功        |
| data | 打开原生页面需要返回的数据 |

```js
QFPAY.call('openUri', {
    uri: 'hjsh://'
}, function(cb){
    console.log(cb.ret)
})
```

#### getDeviceInfo

功能获取设备各种信息

| 返回值        | 功能                                       |
| ---------- | ---------------------------------------- |
| ret        | OK代表成功                                   |
| os         | iOS android ..                           |
| phonemodel | 手机型号 iPhone 6                            |
| network    | 网络状况 WIFI 4G 3G 2G NO 安卓上无法判断可返回接入点cmwap |
| appname    | hjsh                                     |
| appver     | 1.3.6                                    |
| udid       | 设备唯一编号                                   |

```js
QFPAY.call('getDeviceInfo', {}, function(cb){
    console.log(cb.ret)
    console.log(cb.os)
})
```
#### getLocation 
功能： 获取当前经纬度

| 参数   | 功能                         |
| ---- | -------------------------- |
| type | （可选） 经纬度标准WGS84，GCJ02，BD09 |


| 返回值       | 功能             |
| --------- | -------------- |
| ret       | OK代表成功         |
| longitude | 经度180~-180 字符串 |
| latitude  | 纬度 90~-90 字符串  |
| type      | 同上             |
```js
QFPAY.call('getLocation', {}, function(cb){
    console.log(cb.ret)
    console.log(cb.longitude)
    console.log(cb.latitude)
})
```


#### setNavTitle

功能：设置标题显示,以及标题栏颜色

| 参数         | 功能                              |
| ---------- | ------------------------------- |
| title      | 需要显示的消息                         |
| color      | (可选)字体颜色6位标准RGB如#FFFFFF         |
| bgcolor    | (可选)背景颜色6位标准RGB如#FFFFFF         |
| titleClick | true/false (可选)是否可以点击标题,并显示可选箭头 |



| 返回值  | 功能     |
| ---- | ------ |
| ret  | OK代表成功 |

> 如果参数titleClick为true，则在title点击事件触发回调

```js
QFPAY.call('setNavTitle', {
    msg: '标题',
    color: ‘#000000',
    bgcolor: ‘#FFFFFF'
}, function(cb){
    console.log(cb.ret)
})
```

#### setNavMenu

功能： 设置右上角菜单

| 参数      | 功能         |
| ------- | ---------- |
| menus   | 所有菜单的集合    |
| buttons | 所有导航栏按钮的集合 |

| menu参数 | 功能                    |
| ------ | --------------------- |
| type   | 类型uri                 |
| uri    | (type=uri)URL或者原生界面代码 |
| icon   | (可选）icon地址            |
| title  | 菜单标题                  |

| button参数 | 功能                    |
| -------- | --------------------- |
| type     | 类型uri                 |
| uri      | (type=uri)URL或者原生界面代码 |
| icon     | (可选）icon地址            |
| title    | (可选）菜单标题              |

| 返回值  | 功能     |
| ---- | ------ |
| ret  | OK代表成功 |

```js
QFPAY.call('setNavMenu', {
    menus: [
        {
            type: 'uri',
            uri: 'hjsh://xx',
            icon: 'https://1.png',
            title: '测试菜单',
        }
    ],
    buttons: [
        {
            type: 'uri',
            uri: 'hjsh://xxx',
            icon: 'https://1.png',
            title: '',
        }
    ]
}, function(cb){
    console.log(cb.ret)
})
```


#### scanQrcode

功能： 扫描二维码获取内容

| 返回值    | 功能     |
| ------ | ------ |
| ret    | OK代表成功 |
| qrcode | 二维码内容  |

```js
QFPAY.call('scanQrcode', {}, function(cb){
    console.log(cb.qrcode)
})
```

#### share

功能： 打开分享界面，主要是网页分享

| 参数    | 功能             |
| ----- | -------------- |
| title | 分享标题           |
| desc  | 分享描述           |
| url   | 网页地址           |
| icon  | (可选）分享描述，可用默认值 |

| 返回值  | 功能     |
| ---- | ------ |
| ret  | OK代表成功 |

```js
QFPAY.call('share', {
    title: '分享标题',
    desc: '分享描述',
    url: 'https://xxx',
    icon: 'https://xxx.png'
}, function(cb){
    console.log(cb.ret)
})
```
#### copy

功能： 调用拷贝功能，把内容拷贝到粘贴板

| 参数      | 功能                 |
| ------- | ------------------ |
| content   | 拷贝的内容             |

| 返回值    | 功能                   |
| ------ | -------------------- |
| ret    | OK代表成功               |


```js
QFPAY.call('copy', {
    content: '粘贴的文本',
}, function(cb){
    console.log(cb.ret)
})
```

#### telephone

功能： 调用系统 打电话功能

| 参数      | 功能                 |
| ------- | ------------------ |
| phone   | 拨打的电话号码             |

| 返回值    | 功能                   |
| ------ | -------------------- |
| ret    | OK代表成功               |


```js
QFPAY.call('telephone', {
    phone: '1314115xxxx',
}, function(cb){
    console.log(cb.ret)
})
```
#### pageRefresh

功能： 控制h5页面是否支持刷新

| 参数      | 功能                 |
| ------- | ------------------ |
| close   | 是否关闭（1：关闭，0：开启）             |

| 返回值    | 功能                   |
| ------ | -------------------- |
| ret    | OK代表成功               |


```js
QFPAY.call('pageRefresh', {
    close:'1'
}, function(cb){
    console.log(cb.ret)             
})
```