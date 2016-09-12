## 自动加载CSS和JS文件
$.webmis.inc({files:[File1, File2, File3, ...], doc: 'body'});

### 案例
```javascript
<script type="text/javascript">
$(function(){
    //加载文件
    $.webmis.inc({files:[
        $webmis_plugin + 'edit/codemirror/lib/codemirror.css',
        $webmis_plugin + 'edit/codemirror/lib/codemirror.js',
        $webmis_plugin + 'edit/codemirror/mode/javascript/javascript.js',
    ]});

    // <textarea id="code">
    var myCodeMirror = CodeMirror.fromTextArea($('#code')[0],{
        lineNumbers: true,styleActiveLine: true,matchBrackets: true
    });
});
</script>
```