## 使用方法
官方文档：[AjaxForm](https://github.com/malsup/form)

### 实列
```javascript
<script type="text/javascript">
$(function(){
    // 加载插件
    $.webmis.inc({files:[
        $webmis_plugin + 'form/jquery.form.js'
    ]});
    // <form id="AjaxForm" action="" method="post">
    var lock = false; // 防止多次提交
    if(lock){return;} lock=true;
    $("#AjaxForm").ajaxForm({
        dataType:'json', 
        success:function(data) {
            if(data.status=='y'){
                alert('UserName:'+data.uname+' PassWord:'+data.passwd);
            }
            lock=false;
        }
    });
});
</script>
```

```php
function ajaxform(){
    $uname = trim($this->request->get('uname'));
    $passwd = trim($this->request->get('passwd'));
    echo '{"status":"y","uname":"'.$uname.'","passwd":"'.$passwd.'"}';
}
```