## 使用方法
官方文档：[Validate](https://jqueryvalidation.org/documentation/)

### 实列
```javascript
<script type="text/javascript">
$(function(){
    // 加载插件
    $.webmis.inc({files:[
        $webmis_plugin + 'form/jquery.validate.min.js',
        $webmis_plugin + 'form/jquery.validate.zh.js',
        $webmis_plugin + 'form/jquery.form.js'
    ]});

    // 用户名校验
    $.validator.addMethod("uname", function(value, element){
        var tel = /^(((13[0-9]{1})|(15[0-9]{1})|(18[0-9]{1}))+\d{8})$/;
        var email =  /^([a-zA-Z0-9_\.\-])+\@(([a-zA-Z0-9\-])+\.)+([a-zA-Z0-9]{2,4})+$/;
        return this.optional(element) || tel.test(value) || email.test(value);
    }, "<em></em>请输入手机号码或邮箱");

    // 密码校验
    $.validator.addMethod("passwd", function(value, element){
        var passwd = /^[a-zA-Z][a-zA-Z0-9\_\@\-\*\&]{5,15}$/;
        return this.optional(element) || passwd.test(value);
    }, "<em></em>英文开头6~16位字符");

    $("#Validform").validate({
        rules:{
            uname:{
                required: true,
                uname: true
            },
            passwd:{
                required: true,
                passwd: true
            },
            passwd2:{
                required: true,
                minlength: 6,
                equalTo: "#passwd"
            }
        },
        // errorLabelContainer:"#errMsg",
        messages:{
            uname:{
                required: '<em></em>请输入手机号码或邮箱',
                uname:"<em></em>请输入手机号码或邮箱"
            },
            passwd:{
                required: '<em></em>英文开头6~16位字符',
                minlength: '<em></em>英文开头6~16位字符'
            }
        },
        success: function(label) {
            label.html('<em class="suc"></em>').addClass("checked");
        },
        submitHandler: function(form){
            $(form).ajaxSubmit({
                dataType:'json', 
                success:function(data) {
                    if(data.status=='y'){
                        alert('UserName:'+data.uname+' PassWord:'+data.passwd);
                    }
                }
            });
        }
    });
});
</script>
```