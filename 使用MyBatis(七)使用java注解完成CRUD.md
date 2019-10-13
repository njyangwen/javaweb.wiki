## 1.修改UserMapper

注意：

 List<User> selectAllUser();
这个必须写成泛型里面具体的User类型。


```
package com.yw.test05;
 
import java.util.List;
 
import org.apache.ibatis.annotations.Delete;
import org.apache.ibatis.annotations.Insert;
import org.apache.ibatis.annotations.Select;
import org.apache.ibatis.annotations.Update;
 
public interface UserMapper
{
    @Select("SELECT * FROM user WHERE id = #{id}")
    User selectUser(int id);
    
    @Select("select * from user")
    List<User> selectAllUser();
    
    @Insert("insert into user(name,age) values(#{name},#{age})")
    void insertUser(User u);
    
    @Update("update user set name=#{name} ,age=#{age} where id=#{id}")
    void updateUser(User u);
    
    @Delete("delete from user where id=#{id}")
    void deleteUser(int id);
 
}
```


## 2.修改测试类
![](https://img-blog.csdn.net/20160615131827910?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQv/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/Center)

