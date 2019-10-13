

本章要点
* 理解Servlet监听器的作用
* 掌握监听器的开发与部署
* 编写在线人数统计程序

在Web应用中，有时候你可能想要在Web应用程序启动和关闭时来执行一些任务（如数据库连接的建立和释放），或者你想要监控Session的创建和销毁，你还希望在ServletContext、HttpSession，以及ServletRequest对象中的属性发生改变时得到通知，那么你可以通过Servlet监听器来实现你的这些目的。

## 监听器接口

Servlet API中定义了8个监听器接口，可以用于监听ServletContext、HttpSession和ServletRequest对象的生命周期事件，以及这些对象的属性改变事件。这8个监听器接口如表15-1所示。

表15-1　Servlet API中的8个监听器接口

监听器接口|方法|说明
:---|:---|:---
javax.servlet.ServletContextListener|contextDestroyed<br>contextInitialized|如果想要在Servlet上下文对象初始化时或者将要被销毁时得<br>到通知，可以实现这个接口。实现该接口的类必须在Web应用<br>程序的部署描述符中进行配置
javax.servlet.ServletContextAttributeListener|attributeAdded<br>attributeRemoved<br>attributeReplaced|如果想要在Servlet上下文中的属性列表发生改变时得到通<br>知,可以实现这个接口。实现该接口的类必须在Web应用程序<br>的部署描述符中进行配置。
javax.servlet.http.HttpSessionListener|sessionCreated<br>sessionDestroyed|如果想要在Session创建后或者在Session无效前得到通知，<br>可以实现这个接口。实现该接口的类必须在Web应用程序的部<br>署描述符中进行配置


   续表



监听器接口|方法|说明
---|---|---
javax.servlet.http.HttpSessionActivationListener|sessionDidActivate<br>sessionWillPassivate|实现这个接口的对象，如果绑定到Session中，当Session被<br>钝化或激活时，那么Servlet容器将通知该对象
javax.servlet.http.HttpSessionAttributeListener|attributeAdded<br>attributeRemoved<br>attributeReplaced|如果想要在Session中的属性列表发生改变时得到通知，则可以实现这个接口
javax.servlet.http.HttpSessionBindingListener|valueBound<br>valueUnbound|如果想让一个对象在绑定到Session中或者从Session中被删<br>除时得到通知，那么可以让这个对象实现该接口
javax.servlet.ServletRequestListener|requestDestroyed<br>requestInitialized|如果想要在请求对象初始化时或者将要被销毁时得到通知，<br>则可以实现这个接口
javax.servlet.ServletRequestAttributeListener|attributeAdded<br>attributeRemoved<br>attributeReplaced|如果想要在Servlet请求对象中的属性发生改变时得到通知，<br>则可以实现这个接口



 HttpSessionAttributeListener和HttpSessionBindingListener接口的主要区别是：前者用于监听Session中何时添加、删除或者替换了某种类型的属性；而后者是由属性自身来实现，以便属性知道它何时添加到一个Session中，或者何时从Session中被删除。

## ServletContextListener接口

有时候我们可能希望Web应用程序在启动时执行一些初始化的任务，那么我们可以编写一个实现了ServletContextListener接口的监听器类。
ServletContextListener接口提供了下面的方法。
* 1）public void contextInitialized（ServletContextEvent sce）

当Web应用程序初始化进程正开始时，Web容器调用这个方法。该方法将在所有的过滤器和Servlet初始化之前被调用。

* 2）public void contextDestroyed（ServletContextEvent sce）

当Servlet上下文将要被关闭时，Web容器调用这个方法。该方法将在所有的Servlet和过滤器销毁之后被调用。

Web容器通过ServletContextEvent对象来通知实现了ServletContextListener接口的监听器，监听器可以利用ServletContextEvent对象来得到ServletContext对象。

javax.servlet.ServletContextEvent类除了构造方法外，只定义了一个方法，如下所示。

public ServletContext getServletContext（）

该方法用于得到ServletContext对象。

我们看一个实现了ServletContextListener接口的监听器例子。我们在Web应用程序启动时初始化DataSource对象，然后将它放到ServletContext中，Servlet从ServletContext中访问DataSource对象，进而得到数据库连接，访问数据库。代码如例15-1所示。

例15-1　MyServletContextListener.java

```java
import javax.naming.Context;
import javax.naming.InitialContext;
import javax.naming.NamingException;
import javax.servlet.ServletContext;
import javax.servlet.ServletContextEvent;
import javax.servlet.ServletContextListener;
import javax.sql.DataSource;

public class MyServletContextListener implements ServletContextListener
{
	public void contextDestroyed(ServletContextEvent sce){}

	public void contextInitialized(ServletContextEvent sce)
	{
		ServletContext sc=sce.getServletContext();
		//得到Servlet上下文参数
		String jndi=sc.getInitParameter("jndi");
		Context ctx;
		try
		{
			ctx=new InitialContext();
			DataSource ds=(DataSource)ctx.lookup(jndi);
			//将DataSource对象保存为ServletContext的属性
			sc.setAttribute("dataSource",ds);
		} 
		catch(NamingException e)
		{
			e.printStackTrace();
		}
	}
}


```


 在Servlet中可以使用如例15-2所示的代码来访问ServletContext中的DataSource对象，进而获取数据库连接，访问数据库。

例15-2　在Servlet中访问ServletContext中的DataSource对象
```java
...
	DataSource ds=(DataSource)getServletContext().getAttribute("dataSource");
	Connection conn=ds.getConnection();
	Statement stmt=conn.createStatement();
	ResultSet rs=stmt.executeQuery("...");
...
```

要让Web容器在Web应用程序启动时通知MyServletContextListener，你需要在web.xml文件中使用<listener>元素来配置监听器类。对于本例，MyServletContextListener的配置如例15-3所示。

例15-3　web.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
	<web-app xmlns="http://xmlns.jcp.org/xml/ns/javaee"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee
					http://xmlns.jcp.org/xml/ns/javaee/web-app_4_0.xsd"
	version="4.0">
	<context-param>
		<param-name>jndi</param-name>
		<parame-value>java:comp/env/jdbc/bookstore</param-value>
	</context-param>
	<listener>
		<listener-class>
			com.banyuan.listener.MyServletContextListener
		</listener-class>
	</listener>
```

 在配置监听器时，不需要告诉容器你实现了什么监听器接口，容器自己会发现。

## HttpSessionBindingListener接口

如果一个对象实现了HttpSessionBindingListener接口，当这个对象被绑定到Session中或者从Session中被删除时，Servlet容器会通知这个对象，而这个对象在接收到通知后，可以做一些初始化或清除状态的操作。

例如，在网络购物应用中，可以让购物车对象实现HttpSessionBindingListener接口，当顾客选购商品时，Web应用程序创建购物车对象，保存在Session中，并在购物车中放入预选的商品。当顾客没有结账就离开了站点，或者顾客在浏览商品介绍的时候Session超时，这个时候，Servlet容器就会通知购物车对象，它要从Session中被删除了。购物车对象在得到通知后，可以把顾客选购的商品信息保存到数据库中。当顾客再次来到网站购物的时候，Web应用程序再将购物车对象保存（绑定）到Session中时，Servlet容器会通知购物车对象，此时，购物车对象可以从数据库中加载先前保存的商品信息。顾客会惊奇地发现，以前预购的商品信息仍然存在。

javax.servlet.http.HttpSessionBindingListener接口提供了下面的方法。

* public void valueBound（HttpSessionBindingEvent event）

当对象正在被绑定到Session中时，Servlet容器调用这个方法来通知该对象。

* public void valueUnbound（HttpSessionBindingEvent event）

当从Session中删除对象时，Servlet容器调用这个方法来通知该对象。

Servlet容器通过HttpSessionBindingEvent对象来通知实现了HttpSessionBindingListener接口的对象，而该对象可以利用HttpSessionBindingEvent对象来访问与它相联系的HttpSession对象。javax.servlet.http.HttpSessionBindingEvent类提供了以下两种方法。

* public HttpSessionBindingEvent（HttpSession session,java.lang.String name）

* public HttpSessionBindingEvent（HttpSession session,java.lang.String name,java.lang.Object value）

上面两个构造方法构造一个事件对象，当一个对象被绑定到Session中或者从Session中被删除时，用这个事件对象来通知它。

* public java.lang.String getName（）

返回绑定到Session中或者从Session中被删除的属性的名字。

* public java.lang.Object getValue（）

返回被添加、删除或替换的属性的值。如果属性被添加或者被删除，这个方法返回属性的值；如果属性被替换，这个方法返回属性先前的值。

* public HttpSession getSession（）

返回HttpSession对象。

## 在线人数统计程序

下面，我们利用HttpSessionBindingListener接口，编写一个统计在线人数的程序。当一个用户登录后，显示欢迎信息，同时显示出当前在线的总人数和用户名单。当一个用户退出登录或者Session超时值发生时，从在线用户名单中删除这个用户，同时将在线的总人数减1。这个功能的完成，主要是利用一个实现了HttpSessionBindingListener接口的对象，当这个对象被绑定到Session中或者从Session中被删除时，更新当前在线的用户名单。实例的开发主要有下列步骤。

开发步骤

* Step1：配置Web应用程序的运行目录

在%CATALINA_HOME%\conf\Catalina\localhost\目录下新建ch15.xml文件，
输入如例15-4所示的内容。

例15-4　ch15.xml
```xml
<Context docBase="F:\JSPLesson" reloadable="true"/>
```

* Step2：编写login.html

将编写好的login.html文件放到F:\JSPLesson\ch15\online目录下。
完整的代码如例15-5所示。

例15-5　login.html
```java
<form action="online" method="post">
	请输入用户名<input type="text" name="user">
	请输入密码<input type="password" name="password">
	<input type="reset" value="重填">
	<input type="submit" value="登录">
</form>
```
* Step3：编写UserList.java、User.java、OnlineUserServlet.java和LogoutServlet.java

编写UserList.java、User.java、OnlineUserServlet.java和LogoutServlet.java源文件，
将编写好的源文件放到F:\JSPLesson\ch15\src\online目录下。

UserList.java的完整代码如例15-6所示。

例15-6　UserList.java

```java
import java.util.Vector;
import java.util.Enumeration;

public class UserList
{
	private static final UserList userList=new UserList();
	private Vector<String> v;

	private UserList()
	{
		v=new Vector<String>();
	}
	public static UserList getInstance()
	{
		return userList;
	}
	public void addUser(String name)
	{
		if(name!=null)
			v.addElement(name);
	}
	public void removeUser(String name)
	{
		if(name!=null)
			v.addElement(name);		
	}
	public Enumberation<String> getUserList()
	{
		return v.elements();
	}
	public int getUserCount()
	{
		return v.size();
	}

}


```

  在UserList这个类的设计上，我们应用了单例（Singleton）设计模式。关于设计模式的知识，读者可以参阅相关的书籍。UserList是一个单例类，所谓单例类，是指一个类只有一个实例，而且自行实例化并向整个系统提供这个实例。单例类的一个最重要的特点是类的构造方法是私有的，从而避免了外部利用该类的构造方法直接创建多个实例。在代码的第8行，定义一个静态的常量userList，它表示了UserList类的一个对象。在UserList类加载的时候，这个对象就产生了。第11～14行，声明UserList类的构造方法为private，这是为了避免在外部使用UserList类的构造方法创建其对象。要注意的是，如果在类中不写构造方法，那么Java编译器就会为这个类提供一个默认的不带参数的公开的构造方法，这样，在外部就可以通过类的构造方法创建对象了，那么UserList也就不再是一个单例类了。既然UserList类的构造方法是私有的，那么在外部就不能用new去构造对象，于是在代码的第16～19行，定义了一个静态的方法getInstance（），在这个方法中，返回在类加载时创建的UserList类的对象。因为getInstance（）方法本身是静态的，所以可以直接通过类名来调用。

那么为什么要将UserList设计成单例类呢？这是因为UserList类的对象用于存储和获取在线用户的列表，而这个用户列表对于所有的页面来说都应该是同一个，所以将UserList类设计成单例类，这样，所有的类访问的就是同一个UserList对象了。

代码的第9行，定义了一个私有的Vector类型的变量，在UserList类的构造方法中，对Vector类型的变量v进行了初始化，用于存放String类型的对象。注意，在这个地方没有使用ArrayList，是考虑到UserList对象可能会被多个线程同时访问，因为ArrayList不是同步的，而Vector是同步的，所以采用Vector来保存用户列表。

User.java的完整代码如例15-7所示。

例15-7　User.java
```java
import javax.servlet.http.HttpSessionBindingListener;
import javax.servlet.http.HttpSessionBindingEvent;

public class User implements HttpSessionBindingListener
{
	private String name;
	private UserList ul=UserList.getInstance();

	public User()
	{

	}
	
	public User(String name)
	{
		this.name=name;
	}
	public void setName(String name)
	{
		this.name=name;
	}
	public String getName()
	{
		return name;
	}
	public void valueBound(HttpSessionBindingEvent event)
	{
		ul.addUser(name);
	}
	public void valueUnbound(HttpSessionBindingEvent event)
	{
		ul.removeUser(name);
	}

}

```

 User类实现了HttpSessionBindingListener接口，表示登录的用户。代码第9行，通过UserList类的静态方法getInstance（）得到UserList类的对象；第26～29行，当User对象加入Session中时，Servlet容器将调用valueBound（）方法，我们将用户的名字保存到用户列表中；第30～33行，当User对象从Session中被删除时，Servlet容器将调用valueUnbound（）方法，我们从用户列表中删除该用户。

OnlineUserServlet.java的完整代码如例15-8所示。

例15-8　OnlineUserServlet.java

```java
import javax.servlet.*;
import java.io.*;
import javax.servlet.http.*;
import java.util.Enumeration;

public class OnlineUserServlet extends HttpServlet
{
	public void doGet(HttpServletRequest req,HttpServletResponse resp) throws ServletException,IOException
	{
		req.setCharacterEncoding("utf-8");
		String name=req.getParameter("user");
		String pwd=req.getParameter("password");
		if(null==name ||null==pwd||name.equals("")||pwd.equals(""))
		{
			resp.sendRedirect("login.html");
		}
		else
		{
			HttpSession session=req.getSession();
			User user=(User)session.getAttribute("user");
			if(null==user||!name.equals(user.getName))
			{
				user=new User(name);
				session.setAttribute("user",user);
			}
			resp.setContentType("text/html;charset=utf-8");
			PrintWriter out=resp.getWriter();

			out.println("欢迎用户<b>"+name+"</b>登录");
			UserList ul=UserList.getInstance();
			out.println("<br>当前在线的用户列表：<br>");
			Enumeration<String> enums=ul.getUserList();
			int i=0;
			while(enums.hasMoreElements())
			{
				out.println(enums.nextElement());
				out.println("&nbsp;&nbsp;&nbsp;&nbsp;");
				if(++i==10)
				{
					out.println("<br>");
				}
			}
			out.println("<br>当前在线的用户数："+i);
			out.println("<p><a href=logout>退出登录</a>");
			out.close();

	  	}

	}

}

```


 OnlineUser类用于向用户显示欢迎信息、当前在线用户列表和在线用户数。代码的第24～29行，首先从Session中获取名为user的属性对象，通过判断它是否为空来判断在此次会话中用户是否已经登录。如果user对象不为null，那么接着判断在同一个会话中，用户是否更换了一个用户名登录。如果user对象为空或者当前登录的用户名和先前登录的用户名不同，则以用户的当前登录名创建一个user对象，将这个对象绑定到Session中，这个时候，Servlet容器就会调用user对象的valueBound（）方法，将这个用户的名字保存在用户列表中。第35行，得到UserList类的对象。第37行，得到用户列表的枚举对象。第39～47行，循环取出在线用户的名字并输出，一旦输出超过10个用户名，就输出一个换行（
）。第48行，输出当前在线的用户数。第49行，输出“退出登录”的链接。

LogoutServlet.java的完整代码如例15-9所示。

例15-9　LogoutServlet.java
```java
import javax.servlet.*;
import java.io.*;
import javax.servlet.http.*;

public class LogoutServlet extends HttpServlet
{
	public void doGet(HttpServletRequest req,HttpServletResponse resp)throws ServletException,IOException
	{
		resp.setContentType("text/html;charset=utf-8");
		HttpSession session=req.getSession();
		User user=(User)session.getAttribute("user");
		session.invalidate();

		PrintWriter out=resp.getWriter();
		out.println("<html><head><title>退出登录</title></head><body>");
		out.println(user.getName()+",你已退出登录<br>");
		out.println("<a href=login.html>重新登录</a>");
		out.println("</body></html>");
		out.close();
	}
}

```

 LogoutServlet类用于退出登录。代码第16行，调用HttpSession对象的invalidate（）方法，使Session失效，从而删除绑定到这个Session中的user对象，Servlet容器就会调用这个user对象的valueUnbound（）方法，从用户列表中删除该用户。

* Step4：编译上述四个Java源文件

打开命令提示符，进入源文件所在的目录F:\JSPLesson\ch15\src\online，然后执行：
```java
javac -d ..\..\WEB-INF\classes *.java
```

 在WEB-INF\classes目录下生成4个源文件对应的包和类文件。

* Step5：部署Servlet

编辑WEB-INF目录下的web.xml文件，添加对本例中的Servlet的配置，内容如例15-10所示。

例15-10　web.xml

注意　实现HttpSessionBindingListener接口的监听器类不需要在web.xml中进行配置。

```xml
...
<servlet>
	<servlet-name>OnlineUserServlet</servlet-name>
	<servlet-class>com.banyuan.online.OnlineUserServlet</servlet-class>
</servlet>
<servlet-mapping>
	<servlet-name>OnlineUserServlet</servlet-name>
	<url-pattern>/OnlineUserServlet</user-pattern>
</servlet-mapping>

<servlet>
	<servlet-name>logout</servlet-name>
	<servlet-class>com.banyuan.online.LogoutServlet</servlet-class>
</servlet>
<servlet-mapping>
	<servlet-name>logout</servlet-name>
	<url-pattern>/LogoutServlet</user-pattern>
</servlet-mapping>
...
```


* Step6：运行在线人数统计程序

启动Tomcat服务器，打开浏览器，首先在地址栏中输入：
```java
http://localhost:8585/ch02/online/login.html
```

 在出现登录页面后，输入用户名和密码，将看到如图15-1所示的页面。

读者可以再打开一个浏览器，输入http://localhost:8585/ch02/login.html，
然后登录，将看到如图15-2所示的页面。

![](http://by-camp.oss-cn-shanghai.aliyuncs.com/jee01/16.png)


![](http://by-camp.oss-cn-shanghai.aliyuncs.com/jee01/17.png)
图15-2　OnlineUserServlet显示有一个用户在线,两个用户在线

读者可以退出其中一个用户的登录，然后刷新另外一个窗口中的页面，可以看到显示的在线用户数为1。读者可以多打开几个浏览器进行测试。

在线人数统计程序存在的问题：在第5.2.4节“Session和Cookie的深入研究”中介绍过，如果用户没有退出登录而直接关闭了浏览器，那么在服务器端的Session中，这个用户仍然是存在的，直到Session的超时值发生。所以在线人数统计只能做到在一个时间段内统计出大致的在线人数，而不能统计出精确的人数。为了提高统计的精确性，可以在客户端设置脚本，当浏览器关闭时，自动向服务器发送一个请求，在服务器收到这个请求后，使Session失效。不过，这也不能做到100%的精确，因为还存在着客户端的浏览器异常终止，或者客户机器崩溃的可能性。

注意　我们说“从Session中删除对象”，并不是说将这个对象从内存中删除。在第5.2.4节“Session和Cookie的深入研究”中介绍过，Tomcat的Session实现采用HashMap来存储属性，从Session中删除对象，也就是删除该对象在散列表中存放的位置，从而断开了该对象与Session的联系（也叫作Unbind）。当然，如果该对象没有任何的引用，那么在随后的时间内，该对象所在的内存将被Java的垃圾收集器所回收。
## 小结

本章主要介绍了Servlet监听器的应用和开发，并通过两个例子程序向读者演示了ServletContextListener和HttpSessionBindingListener接口的应用，其中在线人数统计程序具有实用价值。
