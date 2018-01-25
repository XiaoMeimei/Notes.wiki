### spring security 认证过程


1. 用户使用用户名和密码进行登录。

2. Spring Security 将获取到的用户名和密码封装成一个实现了 Authentication 接口的 UsernamePasswordAuthenticationToken。

3. 将上述产生的 token 对象传递给 AuthenticationManager 进行登录认证。

4. AuthenticationManager 认证成功后将会返回一个封装了用户权限等信息的 Authentication 对象。

5. 通过调用 SecurityContextHolder.getContext().setAuthentication(...) 将 AuthenticationManager 返回的 Authentication 对象赋予给当前的 SecurityContext。

   ![实现流程](https://github.com/XiaoMeimei/Notes/blob/master/work%20flow.jpg)

### spring security 具体实现

**1. 简单的spring security 配置实现**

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

![](https://github.com/XiaoMeimei/Notes/blob/master/defalut%20login%20page.jpg)

>> 因为设置了 http 的 auto-config="true", 所以 Spring Security 自动为我们生成了login的页面。

>> 上面的配置等同于下面的简写：

```
   <security:http>
      <security:form-login/>
      <security:http-basic/>
      <security:logout/>
   </security:http>
```

**2. 利用spring security默认配置，实现数据库查询验证。**

> 2.1

> 认证是由AuthenticationManager来管理的，由AuthenticationProvider来进行真正的验证的，我可以通过authentication-provider元素来定义一个AuthenticationProvider，如果没有定义，Spring Security 默认会使用 DaoAuthenticationProvider。DaoAuthenticationProvider 在进行认证的时候需要一个 UserDetailsService 来获取用户的信息 UserDetails，其中包括用户名、密码和所拥有的权限等。所以如果我们需要改变认证的方式，我们可以实现自己的 AuthenticationProvider；如果需要改变认证的用户信息来源，我们可以实现 UserDetailsService。

> 实现了自己的 UserDetailsService 之后，我们可以在配置文件中这样配置来使用我们自己的 UserDetailsService。其中的 myUserDetailsService 就是我们自己的 UserDetailsService 实现类对应的 bean。

```
   <security:authentication-manager>
      <security:authentication-provider user-service-ref="myUserDetailsService"/>
   </security:authentication-manager>
```

> 2.2 从数据库获取用户信息

> 要从数据库获取用户信息，我们就需要实现自己的 UserDetailsService。幸运的是像这种常用的方式 Spring Security 已经为我们做了实现了。
```
   <security:authentication-manager>
      <security:authentication-provider>
         <security:jdbc-user-service data-source-ref="dataSource"/>      
      </security:authentication-provider>
   </security:authentication-manager>
```
> 在 Spring Security 的命名空间中在 authentication-provider 下定义了一个 jdbc-user-service 元素，通过该元素我们可以定义一个从数据库获取 UserDetails 的 UserDetailsService。jdbc-user-service 需要接收一个数据源的引用。 dataSource 是对应数据源配置的 bean 引用。使用此种方式需要我们的数据库拥有如下表和表结构。

```
create table users(
      username varchar_ignorecase(50) not null primary key,
      password varchar_ignorecase(50) not null,
      enabled boolean not null);

create table authorities (
      username varchar_ignorecase(50) not null,
      authority varchar_ignorecase(50) not null,
      constraint fk_authorities_users foreign key(username) references users(username));
      create unique index ix_auth_username on authorities (username,authority);
```

> 这是因为默认情况下 jdbc-user-service 将使用 SQL 语句 `“select username, password, enabled from users where username = ?” `来获取用户信息；使用 SQL 语句 `“select username, authority from authorities where username = ?”` 来获取用户对应的权限；需要注意的是 jdbc-user-service 定义是不支持用户组权限的，所以使用 jdbc-user-service 时用户组相关表也是可以不定义的。如果需要使用用户组权限请使用 JdbcDaoImpl，这个在后文后讲到。
> 如果不使用默认的表结构，可以自定义查询语句。可以通过 usersByUsernameQuery、authoritiesByUsernameQuery 和 groupAuthoritiesByUsernameQuery 属性来指定对应的查询 SQL
```
  <security:authentication-manager>
      <security:authentication-provider>
         <security:jdbc-user-service
            data-source-ref="dataSource"
            users-by-username-query="select username, password, enabled from t_user where username = ?" />
      </security:authentication-provider>
   </security:authentication-manager>
```

2.3 直接使用 JdbcDaoImpl

> JdbcDaoImpl 是 UserDetailsService 的一个实现。其用法和 jdbc-user-service 类似.配置如下：

```
   <security:authentication-manager>
      <security:authentication-provider user-service-ref="userDetailsService"/>
   </security:authentication-manager>

   <bean id="userDetailsService" class="org.springframework.security.core.userdetails.jdbc.JdbcDaoImpl">
      <property name="dataSource" ref="dataSource"/>
   </bean>
```
> 用户权限和用户组权限

> JdbcDaoImpl 使用 enableAuthorities 和 enableGroups 两个属性来控制权限的启用。默认启用的是 enableAuthorities，即用户权限，而 enableGroups 默认是不启用的。如果需要启用用户组权限，需要指定 enableGroups 属性值为 true。

` <property name="enableGroups" value="true"/>`

**参考案例**

[Spring Security入门Demo](http://blog.csdn.net/haishu_zheng/article/details/51730568)

[Spring Security 学习文档](http://wiki.jikexueyuan.com/project/spring-security/session-manager.html)
