## 使用方法
官方文档：[TinyMCE](https://www.tinymce.com/docs/)

### 实列
```javascript
<script type="text/javascript">
$(function(){
    // 加载插件
    $.webmis.inc({files:[
        $webmis_plugin + 'edit/tinymce/tinymce.min.js'
     ]});
    // 编辑器，应用到 <textarea id="tinymce">
    tinymce.init({
        selector:'#tinymce',
        language: "zh_CN",
        convert_urls: false,
        height: 430,
        menubar: false,
        plugins: [
            "advlist autolink lists link image charmap print preview hr anchor pagebreak",
            "searchreplace wordcount visualblocks visualchars code fullscreen",
            "insertdatetime media nonbreaking save table contextmenu directionality emoticons template paste textcolor"
        ],
        toolbar1: "insertfile undo redo | bold italic | alignleft aligncenter alignright alignjustify | bullist numlist outdent indent | forecolor backcolor emoticons | link image media | code preview"
    });
});
</script>
```