#### 1. [mybatis 学习文档](http://www.mybatis.org/mybatis-3/zh/index.html)

#### 2. mybatis 模糊查询 mapper.xml的写法

 >a. sql中字符串拼接

       SELECT * FROM tableName WHERE name LIKE CONCAT(CONCAT('%', #{text}), '%');
 
 >b. 使用 ${...} 代替 #{...}

       SELECT * FROM tableName WHERE name LIKE '%${text}%'; 

#### 3. Mybatis中什么时候应该声明jdbcType

  >当你传入空值的时候,Mybatis不能自动识别传入类型

    pid = #{pid,jdbcType=INTEGER}

#### 4. [mybatis parametertype 多个参数](http://blog.csdn.net/lixld/article/details/77980443)

#### 4. [mybatis 大字段Clob读取问题](https://blog.csdn.net/u010670151/article/details/52210333)



 