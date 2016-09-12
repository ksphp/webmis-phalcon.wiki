## 使用方法
官方文档：[CodeMirror](http://codemirror.net//doc/manual.html)

### 实列
```javascript
<script type="text/javascript">
$(function(){
    // 加载插件
    $.webmis.inc({files:[
        $webmis_plugin + 'edit/codemirror/lib/codemirror.css',
        $webmis_plugin + 'edit/codemirror/lib/codemirror.js',
        $webmis_plugin + 'edit/codemirror/mode/javascript/javascript.js',
    ]});
    //应用到 <textarea id="Code">
    var CM = CodeMirror.fromTextArea($('body #Code')[0],{
        lineNumbers: true
    });
    CM.setSize(null,360); // 设置宽、高
});
</script>
```