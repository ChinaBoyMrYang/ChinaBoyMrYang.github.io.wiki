#  ajax技术
                              ajax是一种异步请求技术：
                                       什么叫同步，什么叫异步呢？
                                  同步请求：同步请求指的就是一次只能是发送一次请求，等待响应完成之后，才能继续发送第二个请求，这样效率就很低
                                  异步请求：异步就是，在响应之前，可以进行多个请求的发送。
                                  那么ajax就是采用的异步的方式，来进行请求的。
                               
                                学习ajax我们就要从原生的开始学习
   ## 原生ajax：
                                    操作步骤：
                                        1.判断使用的是谷歌的ajax还是其他浏览器的ajax，主要是为了兼容性
                                         function createajax(){
                                              var ajax = null;
                                         try{   
                                                var ajax = new  XMLHttpRequest();
                                                catch(e)
                                                var ajax = new ActiveXObject("microsoft.xmlhttp");
                                                }
                                          document.getElemetnById("标签").onclick = 
                                                    function () {
                                                                //1.创建ajax对象
                                                                      var ajax = ajaxcreate();
                                                                //2.打开ajax
                                                                     var method = "GET";
                                                                     var  url = "http://localhost:8080/name/ajaxServlet"
                                                                     ajax.open(method,url);
                                                                //3.发送ajax
                                                                    var  ajaxData = null;
                                                                    ajax.send(ajaxData);
                                                              ---------------------请求发送完毕后交由服务端进行响应，此时我们要对其状态进行监控
                                                                   ajax.onreadystatechange = function () {
                                                               //4.当ajax对象的状态变为4的时候，表示响应返回，我们需要读取服务端返回的数据了
                                                                        if (ajax.readyState == 4){
                                                                        if (ajax.status == 200){
                                                                         var  backData = ajax.responseText;
                                                                       document.getElementById("time").innerText = backData;
                                                                     }
                                                                  }
                                                                }
   ## jQuery来写ajax


                                              $(function () {
                                                      $.get("http://localhost:8080/demo/getByUserId", "id=0", function (user) {
                                                      $("#uname").val(user.name);
                                                      $("#uage").val(user.age);
                                                 if (user.gender == 0) {
                                                        $(":radio:last").attr("checked", "checked");
                                                        }
                                                 if (user.gender == 1) {
                                                        $(":radio:first").attr("checked", "checked");
                                                        }
                                                          $("#address").val(user.address);
                                                    }, 'JSON');
                                                 });
                               
            在jQuery中Get请求和POST请求基本没有什么区别了，都是ajax在操作数据，页面根本看不见，所以一般都用的是Get,一般开发中都使用get和post。$.ajax{}这种写法很 
            少见，但是功能很强大，了解即可。

