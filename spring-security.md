### spring security 认证过程


1. 用户使用用户名和密码进行登录。

2. Spring Security 将获取到的用户名和密码封装成一个实现了 Authentication 接口的 UsernamePasswordAuthenticationToken。

3. 将上述产生的 token 对象传递给 AuthenticationManager 进行登录认证。

4. AuthenticationManager 认证成功后将会返回一个封装了用户权限等信息的 Authentication 对象。

5. 通过调用 SecurityContextHolder.getContext().setAuthentication(...) 将 AuthenticationManager 返回的 Authentication 对象赋予给当前的 SecurityContext。


   ![实现流程](https://github.com/XiaoMeimei/Notes/blob/master/work%20flow.jpg)

### spring security 具体实现

1. 简单的spring security 配置实现

> 1.1 配置spring-security.xml

 ```
    <security:http auto-config="true">
     <security:intercept-url pattern="/**" access="ROLE_USER"/>
    </security:http>
 ```
 ```
   <security:authentication-manager>
      <security:authentication-provider>
         <security:user-service>
            <security:user name="user" password="user" authorities="ROLE_USER"/>
            <security:user name="admin" password="admin" authorities="ROLE_USER, ROLE_ADMIN"/>
         </security:user-service>
      </security:authentication-provider>
   </security:authentication-manager>
 ```
> 1.2 配置web.xml

>> 告诉 Spring 加载这个配置文件。通常，我们可以在 web.xml 文件中通过 context-param 把它指定为 Spring 的初始配置文件，也可以在对应 Spring 的初始配置文件中引入它。这里我们采用前者。

```
   <context-param>
    <param-name>contextConfigLocation</param-name>
    <param-value>/WEB-INF/config/spring-security.xml</param-value>
   </context-param>

   <listener>
    <listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
   </listener>
```

>> Spring 的配置文件是通过对应的 ContextLoaderListener 来加载和初始化的。接下来我们还需要在 web.xml 中定义一个 filter 用来拦截需要交给 Spring Security 处理的请求，需要注意的是该 filter 一定要定义在其它如 SpringMVC 等拦截请求之前。(filter拦截的优先级大于servlet映射的优先级) 这里我们将拦截所有的请求，具体做法如下所示：

```
   <filter>
      <filter-name>springSecurityFilterChain</filter-name>
     <filter-class>org.springframework.web.filter.DelegatingFilterProxy</filter-class>
   </filter>
   <filter-mapping>
      <filter-name>springSecurityFilterChain</filter-name>
      <url-pattern>/*</url-pattern>
   </filter-mapping>
```

> 1.3 启动应用，访问主页。如下：



example: (http://blog.csdn.net/haishu_zheng/article/details/51730568)

git:(http://www.ruanyifeng.com/blog/2015/12/git-workflow.html)

maven工程在eclipse中使用tomcat启动时找不到ContextLoaderListener的原因: (http://blog.csdn.net/zyf_balance/article/details/44785017)

文档：(http://wiki.jikexueyuan.com/project/spring-security/session-manager.html)
