## 使用方法
$.webmis.vod({参数1, 参数2, 参数3, ...});

| 动作 | 参数 | 说明 |
|--------|----|-----------|
| __vod__ | title: 'Html5 视频播放器',<br>src: '/upload/docs/vod/test.mp4',<br>poster: '/upload/docs/vod/test.jpg',<br>width: 680,<br>height: 420,<br>controls: 'controls', <br>preload: 'preload',<br>autoplay: '',<br>AlphaBG: 0.5, | // 标题<br>// 视频地址<br>// 视频封面<br>// 宽，默认：“680px”<br>// 高，默认：“420px”<br>// 播放控件，默认：“true”<br>// 预先加载，默认：“true”<br>// 自动播放，默认：“false”<br>// 背景透明度，默认：“0.5” |

### 案例
```javascript
<script type="text/javascript">
$(function(){
    $.webmis.vod({
        title:"WebMIS 测试视频",
        src:"/upload/docs/vod/test.mp4",
        poster:"/upload/docs/vod/test.jpg"
    });
});
</script>
```