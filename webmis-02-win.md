## 弹出式窗口
$.webmis.win( 动作, {参数1, 参数2, 参数3, ...});

### 使用说明
|Property|Type|Description|
|--------|----|-----------|
| id | Number | A unique identifier required to _clear_, _cancel_, _update_ or retrieve the local notification in the future<br>- Default: __0__ |
| title | String | First row of the notification<br>- Default: Empty string (__iOS__) or the app name (__Android__) |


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
