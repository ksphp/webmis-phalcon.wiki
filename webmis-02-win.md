## 弹出式窗口
$.webmis.win( 动作, {参数1, 参数2, 参数3, ...});

### 使用说明
|动作|参数|说明|
|--------|----|-----------|
| open | title: '信息提示',<br>width: 240, <br>height: 150, <br>content: '正在加载...',<br>target: false,<br>overflow: false, <br>AutoClose: false,<br>AlphaBG: 0.5, | // 窗口标题，默认：“信息提示”<br>// 宽，默认：“240px”<br>// 高，默认：“150px”<br>// 内容，默认：“正在加载”<br>// 是否跳转到URL，默认：“不跳转”<br>// 是否有滚动条，默认：“无”<br>// 自动关闭时间，默认：“无”<br>// 背景透明度，默认：“0.5” |
| load | $.webmis.win('load',data); | // 加载内容 ‘data’ |
| close | $.webmis.win('close',url); | // 关闭窗口并跳转到 ‘url’，无URL不跳转 |
|--------|----|-----------|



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
