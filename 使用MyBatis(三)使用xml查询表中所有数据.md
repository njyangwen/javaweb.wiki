读取表中所有数据

## 1.修改第一篇MyBatis使用的 UserMapper.xml
```
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
  PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
  "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.yw.test03.UserMapper">
	<select id="selectUser" resultType="com.yw.test01.User">
		select * from user where id = #{id}
	</select>
	<select id="selectAllUser" resultType="com.yw.test01.User">
		select * from user
	</select>
</mapper>
```
添加了
selectAllUser
将where条件去掉


## 2.修改测试类
```
package com.yw.test03;
 
import java.io.IOException;
import java.io.InputStream;
import java.util.List;
 
import org.apache.ibatis.io.Resources;
import org.apache.ibatis.session.SqlSession;
import org.apache.ibatis.session.SqlSessionFactory;
import org.apache.ibatis.session.SqlSessionFactoryBuilder;
 
public class Test01
{
	public static void main(String[] args) throws IOException
	{
		
		String resource = "com/yw/test03/mybatis-config.xml";
		InputStream inputStream = Resources.getResourceAsStream(resource);
		SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(inputStream);
		
		SqlSession session = sqlSessionFactory.openSession();
		try {
//		  User user = (User) session.selectOne("com.yw.test01.UserMapper.selectUser", 1);
//		  System.out.println(user);
		  
			List users=session.selectList("com.yw.test03.UserMapper.selectAllUser");
			System.out.println(users);
			
		} finally {
		  session.close();
		}
	}
}
```
修改查询为如下内容：
```
List users=session.selectList("com.yw.test03.UserMapper.selectAllUser");
System.out.println(users);
```

## 3.效果如下：

<img src="https://img-blog.csdn.net/20160615101316343?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQv/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/Center"/>