### form表单提交的两种方式：

#### 1.表单submit方式提交：
```
    <form id='addForm' action='UserAdd.action' type='post'>

     <label for='uname'>用户名</label>：<input type='text' name='uname' id='uname'><br>

     <label for='mobileIpt'>手机号：</label><input type='text' name='mobileIpt' id='mobileIpt'><br>

     <label for='birthday'>生日：</label><input type='text' name='birthday'><br>

     <input type="submit" class="button" value="submit" />

    </form>
```
		
> 点击submit按钮，即可以post方式提交到action所指的路径，（type="submit"！！！）

> 数据格式："uname=alice&mobileIpt=110&birthday=1983-05-12"

#### 2.Ajax方式提交：

    <form id='addForm' action='UserAdd.action' type='post'>

        <label for='uname'>用户名</label>：<input type='text' name='uname' id='uname'><br>

        <label for='mobileIpt'>手机号：</label><input type='text' name='mobileIpt' id='mobileIpt'><br>

        <label for='birthday'>生日：</label><input type='text' name='birthday'><br>

        <input type='button' value='提交' onclick='addUser()'>

    </form>

##### 2.1获取表单元素的值实在是太麻烦

    function addUser(){

        var user = {

            uname:$("#uname").val(),

            mobileIpt:$("#mobileIpt").val(),

            birthday:$("#birthday").val()

        };

        $.ajax({

            url:'UserAdd.action',

            data:user,

            type:'post',

            dataType:'text',

            success:function(msg){

                if(msg=='1'){

                    console.log('添加成功');

                }else{

                    console.log('添加失败')

                }

            }
        })
    }

##### 2.2 jquery的serializeArray方法

> 注意，此方法返回的是JSON对象而非JSON字符串。需要使用插件或者第三方库进行字符串化操作。

> 返回的JSON对象是由一个对象数组组成的，其中每个对象包含一个或两个名值对——name参数和value参数（如果value不为空的话）。

`$('#addForm').serializeArray();`

//返回数据结构，是json数组，每个对像分别name和value为key，代表这个表单元素的name和value

    [
       {"name":"uname","value":""},
       {"name":"mobileIpt","value":""},   
       {"name":"birthday","value":""}
    ]

> 我们使用**JQuery.param()**方法处理一下：

`var arr = $('#addForm').serializeArray();`

`$.param(arr);`

`"uname=alice&mobileIpt=110&birthday=1983-05-12"`

### form表单enctype属性

>普通表单提交

>文件提交

[Multipart/form-data POST文件上传](https://www.cnblogs.com/chengdabelief/p/6684612.html)

[File Upload with Spring MVC](http://www.baeldung.com/spring-file-upload)

[Spring MVC 上传文件(upload files)](http://blog.csdn.net/suifeng3051/article/details/51659731)

### 总结：

所以，本文要说的是，在jquery的ajax函数中，可以传入3种类型的数据

1.文本："uname=alice&mobileIpt=110&birthday=1983-05-12"

2.json对象：{'uanme':'vic','mobileIpt':'110','birthday':'2013-11-11'}

3.json数组：

    [
      {"name":"uname","value":"alice"},
      {"name":"mobileIpt","value":"110"},   
      {"name":"birthday","value":"2012-11-11"}
    ]

所以，我们可以一键获取表单并提交，非常方便。

补充：

> **其实提取表单数据的话只需要serialize()方法直接获取"uname=alice&mobileIpt=110&birthday=1983-05-12"这样的就可以了。**

### jquery.Form插件！！！

有些功能需要我们利用Ajax技术进行POST提交表单，这时候就需要用到jquery.Form ,它有两种方式进行提交， AjaxForm和AjaxSubmit方式。

> AjaxForm 方式必须先绑定表单，它一般在$(document).ready(function () {}里定义，它能让表单不刷新页面的情况下POST到目标。如：

    $(document).ready(function () {

          $("#UpdateForm").ajaxForm(function(){

                    Alert(“AjaxForm提交完成”)

           }); 

      }

> AjaxSubmit方式是以相应事件来通过Ajax方式提交表单，比如单击某个按钮触发该表单的提交。如：

    $("#btnTest").click(function(){

          $("#UpdateForm").AjaxSubmit (function(){

                 Alert(“AjaxForm提交完成”)

         }); 

    })