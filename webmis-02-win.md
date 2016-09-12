## 弹出式窗口
$.webmis.win( 动作, {参数1, 参数2, 参数3, ...});

### 使用说明

|Property|Type|Description|
|--------|----|-----------|
| id | Number | A unique identifier required to _clear_, _cancel_, _update_ or retrieve the local notification in the future<br>- Default: __0__ |
| title | String | First row of the notification<br>- Default: Empty string (__iOS__) or the app name (__Android__) |
| text | String | Second row of the notification<br>- Default: Empty string |
| every | String | The interval at which to reschedule the local notification. That can be a value of `second`, `minute`, `hour`, `day`, `week`, `month` or `year`<br>- Default: __0__ (which means that the system triggers the local notification once) |
| at, firstAt | Date or Number | The date and time when the system should deliver the local notification. If the specified value is nil or is a date in the past, the local notification is delivered immediately.<br>- Default: __now__ ~ _new Date()_
| badge | Number | The number currently set as the badge of the app icon in Springboard (__iOS__) or at the right-hand side of the local notification (__Android__)<br>- Default: __0__ (which means don't show a number) |
| sound | [Uri][uri] | Uri of the file containing the sound to play when an alert is displayed<br>- Default: __res://platform_default__ |
| data | String | Arbitrary data, objects will be encoded to JSON string<br>- Default: __null__ |



```javascript
// 提示框
$.webmis.win('open',{content:'<span class="suc"><em></em>提示信息！</span>',AutoClose:3});

// 窗口
$.webmis.win('open',{title: "窗口标题", width: 800, height: 550});

// 异步加载内容
$.get($base_url+$url,function (data){
$.webmis.win('load',data);
});

// 添加选项卡
$.webmis.win('menu',{change:'#newsBody', menus:['标题1','标题2']});

// 关闭窗口、并跳转到“url”
$.webmis.win('close',url);
```
