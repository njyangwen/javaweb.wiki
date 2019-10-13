insert update delete

## 1.修改UserMapper.xml
```
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
  PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
  "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.yw.test04.UserMapper">
	<select id="selectUser" resultType="com.yw.test01.User">
		select * from user where id =
		#{id}
	</select>
	<select id="selectAllUser" resultType="com.yw.test01.User">
		select * from user
	</select>
 
	<insert id="insertUser" useGeneratedKeys="true" keyProperty="id">
		insert into user (name,age)
		values
		(#{name},#{age})
	</insert>
 
	<update id="updateUser">
		update User set
		name = #{name},
		age = #{age}
		where id = #{id}
	</update>
 
	<delete id="deleteUser">
		delete from user where id = #{id}
	</delete>
 
</mapper>
```

注意添加了：insert,update,delete


## 2.修改测试类

注意默认情况下，事务不是自动提交
![](https://img-blog.csdn.net/20160615110545166?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQv/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/Center)




上面的集合中有数据，但是数据库并没有数据。

查看MyBatis的源代码可以发现openSession()方法有带参数为autoCommit的布尔值，也就是是否自动提交可以手动控制的。

![](https://img-blog.csdn.net/20160615110718949?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQv/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/Center)


![](https://img-blog.csdn.net/20160615110726511?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQv/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/Center)




如果需要手动提交，那么需要在代码中将自动提交设置成false,然后调用commit()方法。



![](https://img-blog.csdn.net/20160615110732543?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQv/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/Center)


```
package com.yw.test04;
 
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
		
		String resource = "com/yw/test04/mybatis-config.xml";
		InputStream inputStream = Resources.getResourceAsStream(resource);
		SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(inputStream);
		
		SqlSession session = sqlSessionFactory.openSession(false);
		try {
//		  User user = (User) session.selectOne("com.yw.test01.UserMapper.selectUser", 1);
//		  System.out.println(user);
			
			User u=new User();
			u.setName("lisi2");
			u.setAge(20);
			session.insert("com.yw.test04.UserMapper.insertUser",u);
			List<?> users=session.selectList("com.yw.test04.UserMapper.selectAllUser");
			System.out.println(users);
			session.commit();
			
		} finally {
		  session.close();
		}
	}
}

```