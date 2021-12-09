# JavaEE四大域
    ## 按域的作用大小排：ServletContext 、HttpSession、HttpServletRequest、PageContext

                    ServletContext     范围为整个项目，这个域只有一个，同一个项目中的所用组件都可以访问；    
                    HttpSession        范围在项目和单个Servlet之间
                    HttpServletRequest 范围在当前Servlet之内，只能在当前Servlet中去进行访问
                    PageContext

   **特点:**        ServletContext     能够进行数据的共享，但是不能区分不同的用户
                    HttpSession        能够进行数据共享，也能区分用户，也不用通过转发和重定向去从别处拿资源
                    HttpServletRequest 能够进行数据共享，也能区分用户，但是需要通过转发来获取用户信息
                    PageContext

  **域相关API:**    setAttribute(String  key , Object value)     添加/设置域值（域中的值通常都是以Map集合的类型存在的-键值对）
                    getAttribute(String key)                     获取
                    removeAttribute(String key)                  删除（在java中对于集合的删除都是使用的remove）
         --------------------------------*************************--------------------------------------------------
   ##着重讲一讲会话： 
                    **会话，是属于HttpSession中的特有属性，它的强大之处，就是基于这两个属性来进行实现的，那么这两个属性是什么呢?**

        ### Cookie：
                    **概述:**         Cookie,就是一个保存客户端数据的技术，Session的实现，要基于Cookie技术

                 **保存数据的格式:**   Cookie使用文本进行保存，保存在浏览器的缓存文件夹之中，数据是以键值对的形式进行保存的

                  **技术实现原理:**
                                      1.我们在服务程序中创建cookie对象，然后使用响应头set-cookie将数据发送给浏览器（客户端）    respose  （响应）
                                      2.当浏览器访问服务端的时候，会自动将本地保存的对应路径的cookie信息使用请求头cookie，发送到服务端  resquest  （请求）

                ** cookie的存活时间:**
                                      默认cookie不是使用文本进行保存的，而是在浏览器的缓存空间中，所以浏览器一关闭，cookie的数据就被销毁了。
                                      因此我们就要对cookie的存活时间进行手动的设置。

                 **cookie的格式:**
                                     在浏览器中cookie请求服务端响应的时候，会将自动筛选符合格式的数据发送给服务端，然后请求服务端进行响应
                                     那么这个格式是什么呢？
                                     1.删选的原则是：根据domain和path属性进行过滤，类似于文件夹，只用在相同目录下你才能看见相同目录下的文档，否则，你就看不见；
                                     2.如果资源于path不匹配，我们可以使用cookie的API进行设置。

                 **cookie相关API:**
                                     1.  创建cookie对象            new 就行了；并设置数据
                                     2.  resp.addCookie(cookie)   将cookie   将对象放入响应头中进行发送
                                     3.  req.getCookies();        请求行形式将数据进行返回，是以数组的形式返回的
                                     4.  setMaxAge(int age)       设置cookie在浏览器的存活时间，单位为秒   
                                                                  负整数：cookie临时保存在内存中
                                                                  正整数：cookie保存在文本中，存活设定的时间 
                                                                  零：如果需要删除一个cookie，我们只需重新创建一个新的cookie与其同名
                                                                  存活时间设置为0，即可完成删除操作
                                     5.  setPath()                修改cookie的path属性

                **cookie的不足之处:**
                                     1.cookie数据使用明码保存在浏览器，安全性不高；
                                     2.cookie不能直接保存中文，也不能直接保存对象，我们在使用的时候很多数据都不能有效的进行保存；
                                     3.cookie每个站点一般保存20个，每个浏览器最多300个cookie，但是这是之前的标准了，现代浏览器已经没有数量的要求了
                                     4.每个cookie的大小有要求的，每个不能超过4k
                         
        ### Session：
                   **概述:**         基于以上cookie的不足，Session则满足了cookie安全性不高，等特点，session是一项将数据保存在服务端的数据；
                        
                   **特点:**         不同的浏览器都能进行访问；而且时单独访问，不能串访，所以足够安全

                 **实现原理:**       当浏览器向服务端发起请求的时候，服务端会给浏览器分配一个ID 而这个ID类似于我们每个人洗澡时候物品柜的号码牌，都是唯一的，所 
                                     以凭这个ID号，实现了不同浏览器可以单独进行访问的特点，保证了安全性。如果浏览器请求的时候如果没有ID，那么服务器会自动给浏 
                                     览器发一个新的ID号，如果有的话，那么ID就不会发生变化。

               **Session相关API:**
                                      req.getSession()                 获取session对象，如果当前线程有绑定的session对象，tomcat直接返回这个session对象   
                                                                       如果当前线程没有绑定session对象，tomcat会创建一个新的返回
                                      req.getSession(boolean b)        a:false：如果当前线程没有绑定session对象，tomcat返回null，如果当前线程绑定了session对 
                                                                       象，tomcat返回这个绑定的session对象
                                                                       b:true:等效于getSession()
                                                                       C：一般没有特殊情况一般使用无参的get方法
                                       void setMaxInactiveInterval(int num)
                                                                       session默认的存活时间是半小时，30分钟该方法的单位是秒，这个方法的作用是设置某个session 
                                                                       对象的存活时间，其他的session的默认存活时间是30分钟

                 **session的失效:**     我们都知道，保存在域中的数据都是临时存在的数据，所以不可能长时间的保存的，也会失效的，以下就是session失效的几种情况
                                        1.客户端原因：客户端保存的cookie丢失
                                        2.服务器原因：a：服务器重启
                                                     b：设置session的失效时间
                                                              1）在tomcat的web.xml中有一个默认的设置，失效时间是30分钟
                                                              2）在项目的web.xml中也设置这么一段代码，只针对该项目生效
                                                              3）可以针对某个session对象，使用session.setMaxInactiveInterval()单独设置失效时间,单位是秒
                                                              4) 使用session.invalidate();可以销毁session对象
                




                    