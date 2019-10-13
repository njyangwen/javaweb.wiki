
运行在Java虚拟机中的每一个Web应用程序都有一个与之相关的Servlet上下文。Java 
Servlet 
API提供了一个ServletContext接口用来表示上下文。在这个接口中定义了一组方法，Servlet可以使用这些方法与它的Servlet容器进行通信，例如，得到文件的MIME类型，转发请求，或者向日志文件中写入日志消息。

ServletContext对象是Web服务器中的一个已知路径的根。对于本章的实例，Servlet上下文被定位于http://localhost:8585/ch02。
以/ch02请求路径（称为上下文路径）开始的所有请求被发送到与此ServletContext关联的Web应用程序。

Servlet容器提供商负责提供ServletContext接口的实现。Servlet容器在Web应用程序加载时创建ServletContext对象，在Web应用程序运行时，ServletContext对象可以被Web应用程序中所有的Servlet所访问。

## ServletContext接口

一个ServletContext对象表示一个Web应用程序的上下文。Servlet容器在Servlet初始化期间，向其传递ServletConfig对象，可以通过ServletConfig对象的getServletContext（）方法来得到ServletContext对象。也可以通过GenericServlet类的getServletContext（）方法得到ServletContext对象，不过GenericServlet类的getServletContext（）也是调用ServletConfig对象的getServletContext（）方法来得到这个对象的。

ServletContext接口定义了下面的这些方法，Servlet容器提供了这个接口的实现。

* public java.lang.Object getAttribute（java.lang.String name）

* public java.util.Enumeration getAttributeNames（）

* public voidremoveAttribute（java.lang.String name）

* public void setAttribute（java.lang.String name,java.lang.Object object）

上面4个方法用于读取、移除和设置共享属性，任何一个Servlet都可以设置某个属性，而同一个Web应用程序的另一个Servlet可以读取这个属性，不管这些Servlet是否为同一个客户进行服务。

* public ServletContext getContext（java.lang.String uripath）

该方法返回服务器上与指定的URL相对应的ServletContext对象。给出的uripath参数必须以斜杠（/）开始，被解释为相对于服务器文档根的路径。出于安全方面的考虑，如果调用该方法访问一个受限制的ServletContext对象，那么该方法将返回null。

* public String getContextPath（）

该方法用于返回Web应用程序的上下文路径。上下文路径总是以斜杠（/）开头，但结束没有斜杠（/）。在默认（根）上下文中，这个方法返回空字符串（""）。

* public java.lang.String getInitParameter（java.lang.String name）

* public java.util.Enumeration getInitParameterNames（）

可以为Servlet上下文定义初始化参数，这些参数被整个Web应用程序所使用。可以在部署描述符（web.xml）中使用<context-param>元素来定义上下文的初始化参数，上面两个方法用于访问这些参数。

* public int getMajorVersion（）

* public int getMinorVersion（）

上面两个方法用于返回Servlet容器支持的Java Servlet API的主版本和次版本号。例如，对于遵从Servlet 2.4版本的容器，getMajorVersion（）方法返回2，getMinorVersion（）方法返回4。

* public java.lang.String getMimeType（java.lang.String file）

该方法返回指定文件的MIME类型，如果类型是未知的，这个方法将返回null。MIME类型的检测是根据Servlet容器的配置，也可以在Web应用程序的部署描述符中指定。

* public RequestDispatchergetRequestDispatcher（java.lang.String path）

该方法返回一个RequestDispatcher对象，作为指定路径上的资源的封装。可以使用RequestDispatcher对象将一个请求转发（forward）给其他资源进行处理，或者在响应中包含（include）资源。要注意的是，传入的参数path必须以斜杠（/）开始，被解释为相对于当前上下文根（context
 root）的路径。

* public RequestDispatcher getNamedDispatcher（java.lang.String name）

该方法与getRequestDispatcher（）方法类似。不同之处在于，该方法接受一个在部署描述符中以<servlet-name>元素给出的Servlet（或JSP页面）的名字作为参数。

* public java.lang.String getRealPath（java.lang.String path）

在一个Web应用程序中，资源用相对于上下文路径的路径来引用，这个方法可以返回资源在服务器文件系统上的真实路径（文件的绝对路径）。返回的真实路径的格式应该适合于运行这个Servlet容器的计算机和操作系统（包括正确的路径分隔符）。如果Servlet容器不能够将虚拟路径转换为真实的路径，这个方法将会返回null。

* public java.net.URL getResource（java.lang.String path）throws java.net.Malformed URLException

该方法返回被映射到指定路径上的资源的URL。传入的参数path必须以斜杠（/）开始，被解释为相对于当前上下文根（context
 
root）的路径。这个方法允许Servlet容器从任何来源为Servlet生成一个可用的资源。资源可以是在本地或远程文件系统上，在数据库中，或者在WAR文件中。如果没有资源映射到指定的路径上，该方法将返回null。

* public java.io.InputStream getResourceAsStream（java.lang.String path）

该方法与getResource（）方法类似，不同之处在于，该方法返回资源的输入流对象。另外，使用getResourceAsStream（）方法，元信息（如内容长度和内容类型）将丢失，而使用getResource（）方法，元信息是可用的。

* public java.util.Set getResourcePaths（java.lang.String path）

该方法返回资源的路径列表，参数path必须以斜杠（/）开始，指定用于匹配资源的部分路径。例如，一个Web应用程序包含了下列资源：

* /welcome.html

* /catalog/index.html

* /catalog/products.html

* /catalog/offers/books.html

* /catalog/offers/music.html

* /customer/login.jsp

* /WEB-INF/web.xml

* /WEB-INF/classes/com.acme.OrderServlet.class

如果调用getResourcePaths（"/"），则返回[/welcome.html,/catalog/,/customer/,/WEB-INF/]。如果调用getResourcePaths（"/catalog/"），则返回[/catalog/index.html,/catalog/products.html,/catalog/offers/]。

* public java.lang.String getServerInfo（）

该方法返回运行Servlet容器的名称和版本。

* public java.lang.String getServletContextName（）

该方法返回在部署描述符中使用<display-name>元素指定的对应于当前ServletContext的Web应用程序的名称。

* public void log（java.lang.String msg）

* public void log（java.lang.String message,java.lang.Throwable throwable）

ServletContext接口提供了上面两个记录日志的方法，第一个方法用于记录一般的日志，第二个方法用于记录指定异常的栈跟踪信息。

## 页面访问量统计实例

有时候，我们可能需要统计Web站点上的一个特定页面的访问次数，考虑这样一个场景，你为了宣传一个产品，在某个门户网站花钱做了一个链接，你希望知道产品页面每天的访问量，借此了解广告的效果。要完成上述功能，可以使用ServletContext对象来保存访问的次数。我们知道一个Web应用程序只有一个ServletContext对象，而且该对象可以被Web应用程序中的所有Servlet所访问，因此使用ServletContext对象来保存一些需要在Web应用程序中共享的信息是再合适不过的了。

要在ServletContext对象中保存共享信息，可以调用该对象的setAttribute（）方法，要获取共享信息，可以调用该对象的getAttribute（）方法。针对本例，我们可以调用setAttribute（）方法将访问计数保存到上下文对象中，新增一次访问时，调用getAttribute（）方法从上下文对象中取出访问计数加1，然后再调用setAttribute（）方法保存回上下文对象中。这个实例的开发主要有下列步骤。

Step1：编写CounterServlet类

在%CATALINA_HOME%\webapps\ch02\src目录下新建CounterServlet.java，代码如例2-13所示。

例2-13　CounterServlet.java
```java
package com.yw.ch02.servlet;
import java.io.IOException;
import java.io.PrintWriter;
import javax.servlet.ServletContext;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

//@WebServlet("/product.html")
public class CounterServlet extends HttpServlet {        
    protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        response.setCharacterEncoding("utf-8");
        request.setCharacterEncoding("utf-8");
        response.getWriter().append("Served at: ").append(request.getContextPath());
        ServletContext context=this.getServletContext();
        Integer count =null;
        synchronized(context) {
            count=(Integer)context.getAttribute("counter");
            if(null==count) 
            {
                count=new Integer(1);
            }    
            else 
            {
                count=new Integer(count.intValue()+1);
            }
                
            context.setAttribute("counter", count);
        }
        response.setContentType("text/html;charset=utf-8");
        PrintWriter out=response.getWriter();
        
        out.println("<html><head>");
        out.println("<title>页面访问统计</title>");
        out.println("</head><body>");
        out.println("该页面已被访问了"+"<b>"+count+"</b>"+"次");
        out.println("</body></html>");
        out.close();
        
    }
}
```

在程序代码的第17行，调用getServletContext（）方法（从GenericServlet类间接继承而来）得到Web应用程序的上下文对象。为了避免线程安全的问题，我们在第19行使用synchronized关键字对context对象进行同步。第21行，调用上下文对象的getAttribute（）方法获取counter属性的值。第21～29行，判断count是否为null，如果为null，则将它的初始值设为1。当这个Servlet第一次被访问的时候，在上下文对象中还没有保存counter属性，所以获取该属性的值将返回null。如果count不为null，则将count加1。第30行，将count作为counter属性的值保存到ServletContext对象中。当下一次访问这个Servlet时，调用getAttribute（）方法取出counter属性的值不为null，于是执行第28行的代码，将count加1，此时count为2，表明页面被访问了两次。

第39行，输出count，显示该页面的访问次数。

Step2：编译CounterServlet.java

打开命令提示符，进入%CATALINA_HOME%\webapps\ch02\src目录，然后执行：


在WEB-INF\classes\com\yw\ch02\servlet目录中生成类文件CounterServlet.class。

Step3：部署CounterServlet

编辑WEB-INF目录下的web.xml文件，添加对本例中的Servlet的配置，完整的内容如例2-14所示。

例2-14　web.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- <web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://xmlns.jcp.org/xml/ns/javaee" 
    xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee http://xmlns.jcp.org/xml/ns/javaee/web-app_4_0.xsd" 
    id="WebApp_ID" version="4.0"> -->

<web-app xmlns="http://java.sun.com/xml/ns/javaee"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.oracle.com/webfolder/technetwork/jsc/xml/ns/javaee/index.html http://java.sun.com/xml/ns/javaee/web-app_3_0.xsd"
    version="3.0" metadata-complete="false">

    <display-name>ch02</display-name>
    <welcome-file-list>
        <welcome-file>index.html</welcome-file>
        <welcome-file>index.htm</welcome-file>
        <welcome-file>index.jsp</welcome-file>
        <welcome-file>default.html</welcome-file>
        <welcome-file>default.htm</welcome-file>
        <welcome-file>default.jsp</welcome-file>
    </welcome-file-list>
    <servlet>
        <servlet-class>com.yw.ch02.servlet.CounterServlet</servlet-class>
        <servlet-name>CounterServlet</servlet-name>
    </servlet>
    <servlet-mapping>
        <servlet-name>CounterServlet</servlet-name>
        <url-pattern>/product.html</url-pattern>
    </servlet-mapping>
</web-app>

```

 新增加的内容以粗体显示，请读者注意，在Servlet映射中，我们为本例的Servlet指定的URL是/product.html，对用户来说，以为访问的是一个静态页面，利用部署描述符，可以向客户端屏蔽服务器端的实现细节。

Step4：访问CounterServlet

启动Tomcat服务器，打开浏览器，在地址栏中输入http://localhost:8585/ch02/product.html，你将看到如图2-15所示的页面。

![](http://by-camp.oss-cn-shanghai.aliyuncs.com/jee01/10.png)

 图2-15　产品页面被访问一次

![](http://by-camp.oss-cn-shanghai.aliyuncs.com/jee01/11.png)

单击图2-15中的刷新按钮，你会看到访问的次数变为2。

 再打开一个浏览器，输入：http://localhost:8585/ch02/product.html，

你会看到第二个浏览器中显示的访问次数是3。交替刷新两个浏览器中的页面，可以看到访问次数也在交替增长，说明利用ServletContext保存属性，可以在多个客户端之间共享属性。但要注意的是，不同的Web应用程序具有不同的Servlet上下文，所以在不同的Web应用程序之间不能利用ServletContext来共享属性。另外还需要注意的是，访问次数在重启Tomcat服务器后，将重新从1开始，为了永久保存访问次数，可以将这个值保存到文件或数据库中。
