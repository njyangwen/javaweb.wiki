

## 过滤器概述

 过滤器，顾名思义，就是在源数据和目的数据之间起过滤作用的中间组件。例如，污水净化设备可以看作现实中的一个过滤器，它负责将污水中的杂质过滤，从而使进入的污水变成净水。而对于Web应用程序来说，过滤器是一个驻留在服务器端的Web组件，它可以截取客户端和资源之间的请求与响应信息，并对这些信息进行过滤，如图16-1所示。

<img src="http://by-camp.oss-cn-shanghai.aliyuncs.com/jee01/12.jpeg" width="50%"/>

  图16-1　过滤器在Web应用程序中的位置

 当Web容器接收到一个对资源的请求时，它将判断是否有过滤器与这个资源相关联。如果有，那么容器将把请求交给过滤器进行处理。在过滤器中，你可以改变请求的内容，或者重新设置请求的报头信息，然后再将请求发送给目标资源。当目标资源对请求做出响应时，容器同样会将响应先转发给过滤器，在过滤器中，你可以对响应的内容进行转换，然后再将响应发送到客户端。从上述过程可以看出，客户端和目标资源并不需要知道过滤器的存在，也就是说，在Web应用程序中部署过滤器，对客户端和目标资源来说是透明的。
在一个Web应用程序中，可以部署多个过滤器，这些过滤器组成了一个过滤器链。过滤器链中的每个过滤器负责特定的操作和任务，客户端的请求在这些过滤器之间传递，直到目标资源，如图16-2所示。


<img src="http://by-camp.oss-cn-shanghai.aliyuncs.com/jee01/13.jpeg" width="50%"/>

   图16-2　多个过滤器组成过滤器链

 
在请求资源时，过滤器链中的过滤器将依次对请求进行处理，并将请求传递给下一个过滤器，直到目标资源；在发送响应时，则按照相反的顺序对响应进行处理，直到客户端。
过滤器并不是必须要将请求传送到下一个过滤器（或目标资源），它也可以自行对请求进行处理，然后发送响应给客户端，或者将请求转发给另一个目标资源。
下面是过滤器在Web开发中的一些主要应用：

* 对用户请求进行统一认证。
* 对用户的访问请求进行记录和审核。
* 对用户发送的数据进行过滤或替换。
* 转换图像格式。
* 对响应内容进行压缩，减少传输量。
* 对请求和响应进行加密与解密处理。
* 触发资源访问事件。
* 对XML的输出应用XSLT。

## Filter API

 与过滤器开发相关的接口和类都包含在javax.servlet和javax.servlet.http包中，主要有下面的接口和类。

* javax.servlet.Filter接口
* javax.servlet.FilterConfig接口
* javax.servlet.FilterChain接口
* javax.servlet.ServletRequestWrapper类
* javax.servlet.ServletResponseWrapper类
* javax.servlet.http.HttpServletRequestWrapper类
* javax.servlet.http.HttpServletResponseWrapper类

 下面我们先对三个主要的接口做详细介绍。

### Filter接口

 与开发Servlet要实现javax.servlet.Servlet接口类似，开发过滤器要实现javax.servlet.Filter接口，并提供一个公开的不带参数的构造方法。在Filter接口中，定义了下面的3个方法。

* 1）public void init（FilterConfig filterConfig）throws ServletException

 Web容器调用该方法来初始化过滤器。容器在调用该方法时，向过滤器传递FilterConfig对象，FilterConfig的用法和ServletConfig类似。利用FilterConfig对象可以得到ServletContext对象，以及在部署描述符中配置的过滤器的初始化参数。在这个方法中，可以抛出ServletException异常，通知容器该过滤器不能正常工作。

* 2）public void doFilter（ServletRequest request,ServletResponse response,FilterChain chain）throws java.io.IOException,ServletException

doFilter（）方法类似于Servlet接口的Service（）方法。当客户端请求目标资源的时候，容器就会调用与这个目标资源相关联的过滤器的doFilter（）方法。在这个方法中，可以对请求和响应进行处理，实现过滤器的特定功能。在特定的操作完成后，可以调用chain.doFilter（request,response）将请求传给下一个过滤器（或目标资源），也可以直接向客户端返回响应信息，或者利用RequestDispatcher的forward（）和include（）方法，以及HttpServletResponse的sendRedirect（）方法将请求转向到其他资源。需要注意的是，这个方法的请求和响应参数的类型是ServletRequest和ServletResponse，也就是说，过滤器的使用并不依赖于具体的协议。

* 3）public void destroy（）

Web容器调用该方法指示过滤器的生命周期结束。在这个方法中，可以释放过滤器使用的资源。
与开发Servlet不同的是，Filter接口并没有相应的实现类可供继承，要开发过滤器，只能直接实现Filter接口。

### FilterConfig接口

 javax.servlet.FilterConfig接口类似于javax.servlet.ServletConfig接口，用于在过滤器初始化时向其传递信息。FilterConfig接口由容器实现，容器将其实例作为参数传入过滤器对象的init（）方法中。在FilterConfig接口中，定义了以下4个方法。
* 1）public java.lang.String getFilterName（）
得到在部署描述符中指定的过滤器的名字。
* 2）public java.lang.String getInitParameter（java.lang.String name）
返回在部署描述中指定的名字为name的初始化参数的值。如果这个参数不存在，那么该方法将返回null。
* 3）public java.util.Enumeration getInitParameterNames（）
返回过滤器的所有初始化参数的名字的枚举集合。如果过滤器没有初始化参数，那么这个方法将返回一个空的枚举集合。
* 4）public ServletContext getServletContext（）
返回Servlet上下文对象的引用。

### FilterChain接口

 javax.servlet.FilterChain接口由容器实现，容器将其实例作为参数传入过滤器对象的doFilter（）方法中。过滤器对象使用FilterChain对象调用过滤器链中的下一个过滤器，如果该过滤器是链中最后一个过滤器，那么将调用目标资源。FilterChain接口只有如下一个方法：

* public void doFilter（ServletRequest request,ServletResponse response）throws java.io.IOException,ServletException

调用该方法将使过滤器链中的下一个过滤器被调用。如果调用该方法的过滤器是链中最后一个过滤器，那么目标资源被调用。

## 过滤器的部署

 在实现一个过滤器后，需要在部署描述符中对过滤器进行配置，这是通过<filter>和<filter-mapping>元素来完成的。
<filter>元素用于在Web应用程序中声明一个过滤器。<filter>元素的结构如图16-3所示。

<img src="http://by-camp.oss-cn-shanghai.aliyuncs.com/jee01/14.jpeg" width="50%"/>

 图16-3　<filter>元素的结构

 其中\<description\>、\<display-name\>、\<icon\>元素在第3.3.1节中已经介绍过了，其作用是相同的。<filter-name>元素用于为过滤器指定一个名字，该元素的内容不能为空。<filter-class>元素用于指定过滤器的完整的限定类名。<init-param>元素用于为过滤器指定初始化参数，它的子元素<param-name>指定参数的名字，<param-value>指定参数的值。在过滤器中，可以使用FilterConfig接口对象来访问初始化参数。
下面是使用<filter>元素的一个例子：

```xml
<filter>
	<filter-name>GuestbookFilter</filter-name>
	<filter-class>com.banyuan.Filter.GuestbookFilter</filter-class>
	<init-param>
		<param-name>word_file</param-name>
		<param-value>/WEB-INF/word.txt</param-value>
	</init-param>
</filter>
```

  Servlet容器对部署描述符中声明的每一个过滤器只创建一个实例。与Servlet类似，容器将在同一个过滤器实例上运行多个线程来同时为多个请求服务，因此，在开发过滤器时，也要注意线程安全的问题。如果在部署时，对同一个过滤器类声明了两次，那么容器将会创建两个相同的过滤器类的实例。

 <filter-mapping>元素用于指定与过滤器关联的URL样式或者Servlet。<filter-mapping>元素的结构如图16-4所示。

 <img src="http://by-camp.oss-cn-shanghai.aliyuncs.com/jee01/15.jpeg" width="50%"/>

  图16-4　<filter-mapping>元素的结构

 其中<filter-name>子元素的值必须是在<filter>元素中声明过的过滤器的名字。<url-pattern>元素和<servlet-name>元素可以选择一个；<url-pattern>元素指定与过滤器关联的URL样式；<servlet-name>元素指定与过滤器对应的Servlet。用户在访问<url-pattern>元素指定的URL上的资源或<servlet-name>元素指定的Servlet时，该过滤器才会被容器调用。<filter-mapping>元素还可以包含0到4个<dispatcher>元素，<dispatcher>元素指定过滤器对应的请求方式，可以是REQUEST、INCLUDE、FORWARD或者ERROR，默认为REQUEST。下面分别介绍这四种方式所起的作用。

> 提示　
>Servlet 3.0及之后的规范允许<url-pattern>和<servlet-name>元素出现多次，之前的规范只允许一个<filter-mapping>元素包含一个<url-pattern>或者一个<servlet-name>子元素。我们看下面的例子：
```xml
<filter-mapping>
	<filter-name>Demo Filter</filter-name>
	<url-pattern>/foo/*</url-pattern>
	<servlet-name>Servlet1</servlet-name>
	<servlet-name>Servlet2</servlet-name>
	<url-pattern>/bar/*</url-pattern>
</filter-mapping>


```


此外，Servlet 3.0及之后的规范还允许为<servlet-name>元素指定*号，来匹配所有的Servlet。我们看下面的例子：

```xml
<filter-mapping>
	<filter-name>All Dispatch Filter</filter-name>
	<servlet-name>*</servlet-name>
	<dispatcher>FORWARD</dispatcher>
</filter-mapping>

```

* REQUEST
当用户直接访问页面时，Web容器将会调用过滤器。如果目标资源是通过RequestDispatcher的include（）或forward（）方法访问，那么该过滤器将不会被调用。
* INCLUDE
如果目标资源是通过RequestDispatcher的include（）方法访问，那么该过滤器将被调用。除此之外，过滤器不会被调用。
* FORWARD
如果目标资源是通过RequestDispatcher的forward（）方法访问，那么该过滤器将被调用。除此之外，过滤器不会被调用。
* ERROR
如果目标资源是通过声明式异常处理机制调用，那么该过滤器将被调用。除此之外，过滤器不会被调用。
下面是使用<filter-mapping>元素的例子：

```xml
<filter-mapping>
	<filter-name>GuestbookFilter</filter-name>
	<url-pattern>/process.jsp</url-pattern>
</filter-mapping>

```


当用户访问process.jsp页面时，容器就会调用GuestbookFilter过滤器。
```xml
<filter-mapping>
	<filter-name>GuestbookFilter</filter-name>
	<url-pattern>/index.jsp</url-pattern>
	<dispatcher>REQUEST</dispatcher>
	<dispatcher>FORWARD</dispatcher>
</filter-mapping>

```


当用户直接访问index.jsp页面，或者通过RequestDispatcher的forward（）方法访问时，容器就会调用GuestbookFilter过滤器。

## 过滤器的开发

这一节我们将编写一个简单的过滤器，来体验一下过滤器的开发、部署和运行情况。实例的开发有下列步骤。
开发步骤

* Step1：编写过滤器类
我们编写的过滤器类的名字为SimpleFilter，它实现了Filter接口，完整的代码如例16-1所示。
```java
package com.yw.ch02.filter;

import java.io.IOException;
import java.io.PrintWriter;

import javax.servlet.Filter;
import javax.servlet.FilterChain;
import javax.servlet.FilterConfig;
import javax.servlet.ServletException;
import javax.servlet.ServletRequest;
import javax.servlet.ServletResponse;
import javax.servlet.annotation.WebFilter;

/**
 * Servlet Filter implementation class SimpleFilter
 */
@WebFilter("/SimpleFilter")
public class SimpleFilter implements Filter {
    
    /**
     * @see Filter#doFilter(ServletRequest, ServletResponse, FilterChain)
     */
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) throws IOException, ServletException {
        response.setCharacterEncoding("utf-8");
        request.setCharacterEncoding("utf-8");
        PrintWriter out=response.getWriter();

```

&emsp;&emsp;&emsp;&emsp;&emsp;**out.println("before doFilter()");**

&emsp;&emsp;&emsp;&emsp;&emsp;**chain.doFilter(request, response);**

&emsp;&emsp;&emsp;&emsp;&emsp;**out.println("after doFilter()");**

```java        
        
        out.close();
    }

    /**
     * @see Filter#destroy()
     */
    public void destroy() {
        // TODO Auto-generated method stub
    }


    /**
     * @see Filter#init(FilterConfig)
     */
    public void init(FilterConfig fConfig) throws ServletException {
        // TODO Auto-generated method stub
    }
}

```
 例16-1　SimpleFilter.java
注意代码中以粗体显示的部分，我们在“chain.doFilter（request,response）;”语句之前和之后分别向客户端输出“before doFilter（）”和“after doFilter（）”，这主要是为了让读者了解过滤器运行时的工作情况。

* Step2：编写测试页面

编写了过滤器类，还需要提供一个测试页面，我们将它命名为test.jsp，内容如例16-2所示。

例16-2　test.jsp

```java
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>
这是测试页面！
</body>
</html>
```

* Step3：编译和部署过滤器
请读者按照Web应用程序的目录层次结构建立WEB-INF和WEB-INF\classes目录，本章的例子程序存放于F:\JSPLesson\ch16目录下。编译SimpleFilter.java，将SimpleFilter类和与包结构对应的目录一起复制到WEB-INF\classes目录下。
编写WEB-INF\web.xml文件，对过滤器进行配置。web.xml文件的完整内容如例16-3所示。

```xml
<?xml version="1.0" encoding="UTF-8"?>

<web-app xmlns="http://java.sun.com/xml/ns/javaee"  
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"  
  xsi:schemaLocation="http://java.sun.com/xml/ns/javaee  
                      http://java.sun.com/xml/ns/javaee/web-app_3_0.xsd"  
  version="3.0"  
  metadata-complete="false">  

    <display-name>ch02</display-name>
       
    <welcome-file-list>
        <welcome-file>index.html</welcome-file>
        <welcome-file>index.htm</welcome-file>
        <welcome-file>index.jsp</welcome-file>
        <welcome-file>default.html</welcome-file>
        <welcome-file>default.htm</welcome-file>
        <welcome-file>default.jsp</welcome-file>
    </welcome-file-list>
      
    <filter>
        <filter-name>SimpleFilter</filter-name>
        <filter-class>com.yw.ch02.filter.SimpleFilter</filter-class>
    </filter>
    <filter-mapping>
        <filter-name>SimpleFilter</filter-name>
        <url-pattern>/test.jsp</url-pattern>
    </filter-mapping>
        
</web-app>
```


 例16-3　web.xml

当用户访问test.jsp页面时，容器就会调用SimpleFilter。

* Step4：配置本章例子程序的运行目录

在%CATALINA_HOME%\conf\Catalina\localhost目录下，新建ch16.xml文件，编辑此文件，内容如例16-4所示。

例16-4　ch16.xml

```xml
<Context docBase="F:\JSPLesson\ch02" reloadable="true" />
```


* Step5：运行Web应用程序，测试过滤器

<img src="http://by-camp.oss-cn-shanghai.aliyuncs.com/jee01/19.png" width="70%">

 启动Tomcat服务器，打开浏览器，在地址栏中输入http://localhost:8080/ch16/test.jsp，你将会看到输出的内容为：“before doFilter（）这是测试页面！after doFilter（）”。
从结果中可以看到，当我们在过滤器的doFilter（）方法中调用chain.doFilter（request,response）方法后，目标资源被调用，在响应中输出“这是测试页面！”，之后又回到过滤器的doFilter（）方法中，继续执行chain.doFilter（request,response）后面的代码，输出“after doFilter（）”。

图16-5演示了过滤器链的工作流程。

<img src="http://by-camp.oss-cn-shanghai.aliyuncs.com/jee01/18.jpeg" width="70%"/>

  图16-5　过滤器链的工作流程

 了解了过滤器链的工作流程，我们就可以开始开发一些实用的过滤器了。

## 对用户进行统一验证的过滤器

 对用户请求进行认证，这是Web应用程序中常见的功能。通常的做法是，当用户访问受保护的资源时，要求用户输入用户名和密码进行验证，在验证通过后，将某个标记（flag）保存到Session对象中；当用户再次访问受保护的资源时，则取出Session中的标记进行判断，如果用户已验证，则允许用户访问受保护的资源，如果用户还没有验证，则向客户端发送登录表单或错误信息。在这种实现方式中，所有的被保护资源（JSP页面或Servlet）都需要添加“从Session中取出标记进行判断”的代码。如果一个系统的所有资源原先是开放的，而后来又要求一部分资源只有授权用户才能访问，那么为每一个受保护页面添加这样的代码将是非常烦琐的，而且还容易出错。由于过滤器在请求到达目标资源之前，会先被容器调用，而且过滤器的配置对于客户端和目标资源来说是透明的，因此采用过滤器来实现对用户的统一验证是一个非常好的办法。

 在对用户进行验证后的通常处理方式为：当用户验证成功后，向用户发送成功登录信息，并给出一个首页链接，让用户可以进入首页；当用户验证失败后，向用户发送错误信息，并给出一个返回到登录页面的链接，让用户可以重新登录。在实际操作中，有这样一种情况，当用户访问一个受保护的页面时，服务器端发送登录页面，用户在输入了正确的用户名和密码后，希望能自动进入先前访问的页面，而不是进入首页。在论坛程序中经常会遇到这种情况，现在大多数的论坛都允许未登录用户浏览帖子，而发布和回复帖子则需要登录。我们在未登录的情况下浏览帖子，看到一个帖子想回复，而论坛程序要求我们登录，当成功登录后，如果论坛程序只给出了进入首页的链接，这对我们来说是不方便的。

 为了让用户在登录后直接进入先前的页面（用户直接访问登录页面除外），我们需要在将登录页面发送给客户端之前保存用户先前访问页面的URL。下面的代码获取用户的请求URI和查询字符串，并保存到请求对象中，然后将请求转发（forward）给登录页面。

```java
String request_uri=request.getRequestURI();

String strQuery=request.getQueryString();
if(null!=strQuery)
{
	request_uri=request_uri+"?"+strQuery;
}
request.setAttribute("origin_uri",request_uri);

RequestDispatcher rd=request.getRequestDispatcher("logon.jsp");
rd.forward(request,response);

```


  在登录页面中，只需要包含一个隐藏输入域，它的值为用户先前的请求URL，代码如下：

```java
<input type="hidden" name="origin_uri" value="${requestScope.origin_uri}">
```


  当用户提交登录表单时，我们就得到了用户先前的请求URL，在验证通过后，可以将客户端重定向到先前访问的页面。
对用户进行统一验证的过滤器实例的开发有下列步骤。

 开发步骤

* Step1：编写登录页面
登录页面的名字为logon.jsp，代码如例16-5所示。
例16-5　logon.jsp
```java
<form  method="post" action="logon.jsp?action=logon">
	<input type="text" name="name">
	<input type="password" name="password">
	<input type="hidden" name="orign_uri" value="${requestScope.origin_uri}">
	<input type="reset" value="重填">
	<input type="submit" value="提交">
</form>

```

* Step2：编写过滤器类
过滤器类的名字为LogonFilter，代码如例16-6所示。

 例16-6　LogonFilter.java
```java
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;
public class LogonFilter implements Filter
{
	private static final String LOGON_URI="logon_uri";
	private static final String HOME_URI="home_uri";
	private String logon_page;
	private String home_page;

	public void init(FilterConfig filterConfig) throws ServletException
	{
		//从部署描述符中获取登录页面和首页的URI
		logon_page=filterConfig.getInitParameter(LOGON_URI);
		home_page=filterConfig.getInitParameter(HOME_URI);
		if(null==logon_page||null==home_page)
			throw new ServletException("没有指定登录页面或主页！");

	}

	public void doFilter(ServletRequest request,ServletResponse response,FilterChain chain)throws IOException,ServletException
	{
		//将请求对象和响应对象的类型转换为HttpServletRequest和HttpServletResponse
		HttpServletRequest httpReq=(HttpServletRequest)request;
		HttpServletResponse httpResp=(HttpServletResponse)response;
		HttpSession session=httpReq.getSession();

		//得到用户的请求URI
		String request_uri=httpReq.getRequestURI();
		//得到Web应用程序的上下文路径
		String ctxPath=httpReq.getContextPath();
		//去除上下文路径，得到剩余部分的路径
		String uri=request_uri.substring(ctxPath.length());

		//判断用户访问的是否是登录页面
		if(logon_page.equals(uri))
		{
			//如果是登录页面，则通过查看是否有附加的查询参数，来判断用户
			//是访问登录页面，还是提交登录信息
			String strLogon=httpReq.getParameter("action");
			if("logon".equals(strLogon))
			{
				//如果是提交登录信息，则对用户进行验证
				String name=httpReq.getParameter("name");
				String password=httpReq.getParameter("password");
				if("zhangsan".equals(name)&&"1234".equals(password))
				{
					//验证通过后，在Session对象中设置isLogon属性为true
					session.setAttribute("isLogon","true");
					//在Session对象中保存用户名
					session.setAttribute("user",name);

					//从请求对象中取出用户先前访问页面的URI
					String origin_uri=httpReq.getParameter("origin_uri");
					//如果origin_uri不为空，则将客户端重定向到用户先前访问的页面，
					//否则将客户端重定向到首页
					if(null!=origin_uri && !"".equals(origin_uri))
						httpResp.sendRedirect(origin_uri);
					else
						httpResp.sendRedirect(ctxPath+home_page);
					return;
				}
				else
				{
					//如果验证失败，则从请求对象中获取用户先前访问页面的URI
					//如果该URI存在，则再次将它作为origin_uri属性的值保存
					//到请求对象中
					String origin_uri=httpReq.getParameter("origin_uri");
					if(null!=origin_uri && !"".equals(origin_uri))
					{
						httpReq.setAttribute("origin_uri",origin_uri);
					}
					httpResp.setContentType("text/html;charset=GB2312");
					PrintWriter out=httpResp.getWriter();
					out.println("<h2>用户名或密码错误，请重新输入</h2>");
					RequestDispatcher rd=httpReq.getRequestDispatcher(logon_page);
					rd.include(httpReq,httpResp);
					return;
				}

			} 
			else
			{
				//如果用户不是提交登录信息，则调用chain.doFilter()方法，
				//调用登录页面
				chain.doFilter(request,response);
				return;
			}

		}
		else
		{
			//如果访问的不是登录页面，则判断用户是否已经登录
			String isLogon=(String)session.getAttribute("isLogon");
			if("true".equals(isLogon))
			{
				chain.doFilter(request,response);
				return;
			}
			else
			{
				//如果用户没有登录，则将用户的请求URI作为origin_uri属性的值
				//保存到请求对象中
				String strQuery=httpReq.getQueryString();
				if(null!=strQuery)
				{
					request_uri=request_uri+"?"+strQuery;
				}
				httpReq.setAttribute("origin_uri",request_uri);

				//将用户请求转发给登录页面
				RequestDispatcher rd=httpReq.getRequestDispatcher(logon_page);
				rd.forward(httpReq,httpResp);

				return;
			}

		}
	}
	public void destroy(){}

 }

```
  在doFilter（）方法的代码中，有一处需要注意，那就是当用户验证失败后的处理，这部分代码如下所示：

```java
				...
				else
				{
					//如果验证失败，则从请求对象中获取用户先前访问页面的URI
					//如果该URI存在，则再次将它作为origin_uri属性的值保存
					//到请求对象中
					String origin_uri=httpReq.getParameter("origin_uri");
					if(null!=origin_uri && !"".equals(origin_uri))
					{
						httpReq.setAttribute("origin_uri",origin_uri);
					}
					httpResp.setContentType("text/html;charset=GB2312");
					PrintWriter out=httpResp.getWriter();
					out.println("<h2>用户名或密码错误，请重新输入</h2>");
					RequestDispatcher rd=httpReq.getRequestDispatcher(logon_page);
					rd.include(httpReq,httpResp);
					return;
				}
				...
```

这段代码有两个地方需要注意：一个是将用户先前的请求URI保存到请求对象中，另一个是使用RequestDispatcher.include（）方法来包含登录页面。这样做的原因是为了在验证失败后，让登录页面中的隐藏输入域的值仍然保持为用户先前的请求URI。要提醒读者的是，隐藏输入域的值是通过${request Scope.origin_uri}来获取的，对于用户的每一次请求，容器创建的请求对象都是不同的，因此必须在同一个请求中完成保存原始URI和向用户发送登录页面的操作。

* Step3：编写首页页面
我们将首页取名为home.jsp，内容如例16-7所示。
例16-7　home.jsp

```
<%@ page contentType="text/html;charset=utf-8"  %>
${sessionScope.user}，欢迎你
```

* Step4：编译和部署过滤器
编译LogonFilter.java，将LogonFilter类以及与包结构对应的目录一起复制到WEB-INF\classes目录下。
编辑web.xml文件，将SimpleFilter的配置注释起来，添加对本例的过滤器的配置。修改后的内容如例16-8所示。

 例16-8　web.xml

```
<filter>
	<filter-name>LogonFilter</filter-name>
	<filter-class>com.banyuan.LogonFilter</filter-class>

	<init-param>
		<param-name>logon_uri</param-name>
		<param-value>/logon.jsp</param-value>
	</init-param>

	<init-param>
		<param-name>home_uri</param-name>
		<param-value>/home.jsp</param-value>
	</init-param>

</filter>
<filter-mapping>
	<filter-name>LogonFilter</filter-name>
	<url-pattern>/*</url-pattern>
</filter-mapping>
```

  当用户访问该Web应用程序下的任何内容时，容器都会调用LogonFilter对用户进行验证。

* Step5：运行Web应用程序，测试LogonFilter

 启动Tomcat服务器，打开浏览器，在地址栏中输入http://localhost:8585/ch02/test.jsp，
将会出现登录页面，输入正确的用户名（zhangsan）和密码（1234）并提交，你将会看到test.jsp页面的内容“这是测试页面！”（这是用户先前访问的页面）。

 下面直接访问logon.jsp，在地址栏中输入http://localhost:8585/ch02/logon.jsp，
在输入正确的用户名和密码后，将会看到home.jsp的内容“zhangsan，欢迎你。”

<img src="http://by-camp.oss-cn-shanghai.aliyuncs.com/jee01/21.png" width="70%">


 读者可以试着输入错误的用户名和密码，然后再输入正确的，你仍将会看到先前要访问的页面的内容。

<img src="http://by-camp.oss-cn-shanghai.aliyuncs.com/jee01/20.png" width="70%">

 本节给读者提供了一种对用户进行统一验证的实现方式，并向读者介绍了如何在用户登录后，将客户端重定向到用户先前要访问的页面（并考虑到验证失败后再次登录的情况）。在实际应用中，读者可以根据需要来调整验证处理的方式。

## 对请求和响应数据进行替换的过滤器

 考虑这样的一个情景，一个项目组开发了一个留言板程序，在运行过程中发现了两个问题：问题一是用户在留言时经常输入HTML代码，破坏了留言板的正常显示，并带来了一些安全隐患；问题二是一些用户在留言时输入了不雅的字句，这些字句的显示给网站带来了不好的影响。现在请你来解决这两个问题，你可能立即就会想到解决方法。对于问题一，只要把用户输入的一些特殊字符转换为对应的实体引用或字符引用就可以解决；对于问题二，可以在不雅的字句显示前进行过滤，用字符串“xxx”对不雅的字句进行替换。

 到了真正解决问题的时候了，你不想对现有代码进行修改，毕竟读懂别人的代码也要花费一段时间。于是你想到了过滤器，因为它可以在请求到达目标资源之前和响应到达客户端之前截取请求和响应数据，而且过滤器的部署对客户端和目标资源都是透明的，不需要修改现有的代码。

 不过在查看API文档后我们发现，HtttpServletRequest类并没有提供对请求信息进行修改的setXXX（）方法，而HttpServletResponse类也没有提供得到响应数据的方法。也就是说，虽然过滤器可以截取到请求和响应对象，但是却无法直接使用这两个对象对它们的数据进行替换。

 虽然不能直接改变请求和响应对象的状态，但是我们可以利用请求和响应的包装（wrapper）类来间接改变请求和响应的信息。在Servlet规范中，共定义了4个包装类：ServletRequestWrapper、ServletResponseWrapper、HttpServletRequestWrapper和HttpServlet ResponseWrapper，这4个包装类分别实现了请求或响应的接口，如下所示：

* public class ServletRequestWrapper implements ServletRequest
* public class ServletResponseWrapper implements ServletResponse
* public class HttpServletRequestWrapper implements HttpServletRequest
* public class HttpServletResponseWrapper implements HttpServletResponse

 从表面上看，这4个类就好像是真正的请求和响应类，不过实质上是：它们在构造方法中接受真正的请求或响应对象，然后利用该对象的方法来完成自己需要实现的方法。包装类是装饰（Decorator）设计模式的运用，装饰模式给我们提供了一种不使用继承而修改或增加现有对象功能的方法。

  有了包装类，要改变请求和响应信息就变得非常简单了，我们只需要编写一个包装类的子类，然后覆盖想要修改的方法就可以了。例如，我们想要为所有的请求添加一个查询字符串，可以编写一个类，从HttpServletRequestWrapper类继承，并重写getQueryString（）方法。代码如下：

```java
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletRequestWrapper;

public class MyRequestWrapper extends HttpServletRequestWrapper
{
	public MyRequestWrapper(HttpServletRequest request)
	{
		//利用super变量调用父类的构造方法，传递请求对象
		super(request);
	}
	public java.lang.String getQueryString()
	{
		String str="abc=123";
		//利用super变量调用父类的同名方法，得到原有的查询字符串
		String strQuery=super.getQueryString();
		if(null!=strQuery)
		{
			strQuery=strQuery+"&"+str;
			return strQuery;
		}
		else
		{
			return str;
		}
    }
}


```


  然后在过滤器类的doFilter（）方法中，构造MyRequestWrapper类的对象，将其作为参数传给chain.doFilter（）方法，代码如下：

```java
	...
	public void doFilter(ServletRequest request,
							ServletResponse response,
							FilterChain chain)
					throws IOException,ServletException
	{
		HttpServletRequest httpReq=(HttpServletRequest) request;
		chain.doFilter(new MyRequestWrapper(httpReq),response);
	}
	...

```


  在目标资源的代码中，如果调用request.getQueryString（）就会得到附加了字符串“abc=123”的查询字符串。

 利用包装类和过滤器就可以解决留言板程序中存在的两个问题。对于第一个问题，可以编写一个HttpServletRequestWrapper类的子类，然后重写getParameter（）方法，在这个方法中，对请求参数的值进行过滤，将特殊字符转换为对应的实体引用或字符引用。对于第二个问题，当然也是编写一个HttpServletResponseWrapper类的子类，但如何才能得到响应的内容呢？需要注意的是，响应的内容是通过字符（PrintWriter）或字节（ServletOutputStream）输出流对象向客户端输出的，而字符和字节输出流对象则是通过HttpServletResponse.getWriter（）和HttpServletResponse.getOutputStream（）方法得到的。在正常情况下，响应的内容将被容器直接发送到客户端，要想得到响应的内容，就要替换默认的输出流对象，并且新的输出流对象应该是内存输出流对象，也就是当我们调用该输出流对象的write（）方法时，数据被写到内存的缓冲区中。我们可以使用java.io包中的ByteArrayOutputStream类，让数据写到字节数组中，同时重写HttpServletResponse类的getWriter（）和getOutputStream（）方法，返回构建在ByteArrayOutputStream之上的PringWriter对象和ServletOutputStream对象。

 下面我们看具体的实现。实例的开发有下列步骤。

 开发步骤

* Step1：编写MyRequestWrapper.java
MyRequestWrapper类从HttpServletRequestWrapper类继承，并重写了getParameter（）方法，对请求参数的值进行过滤，将特殊字符转换为对应的实体引用或字符引用。完整的代码如例16-9所示。
例16-9　MyRequestWrapper.java
```java
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletRequestWrapper;

pulib final class MyRequestWrapper extends HttpServletRequestWrapper
{
	public MyRequestWrapper(HttpServletRequest request)
	{
		super(request);
	}
	/**
	 * 覆盖基类的getParameter()方法，对请求参数的值进行过滤
	 */
	public java.lang.String getParameter(java.lang.String name)
	{
		String value=super.getParameter(name);
		if(null!=value)
			return toHtml(value.trim());
		else
			return null;
	}

	/**
	 * 将特殊字符转换为对应的实体引用或字符引用
	 */
	private String toHtml(String str)
	{
		if(str==null)
			return null;
		StringBuffer sb=new StringBuffer();
		int len=str.length();
		for(int i=0;i<len;i++)
		{
			char c=str.charAt(i);
			switch(c)
			{
				case ' ':
					sb.append("&nbsp;");
					break;
				case '\n':
					sb.append("<br>");
					break;
				case '\r':
					break;
				case '\'':
					sb.append("&#39;");
					break;
				case '<':
					sb.append("&lt;");
					break;
				case '>':
					sb.append("&gt;");
					break;
				case '&':
					sb.append("&amp;");
					break;
				case '"':
					sb.append("&#34;");
					break;
				case '\\':
					sb.append("&#92;");
					break;
				default:
					sb.append(c);

				
			}	
			
		}
		return sb.toString();	

	}

}

```

* Step2：编写ByteArrayServletOutputStream.java
ByteArrayServletOutputStream类从ServletOuputStream类继承，该类的对象用于替换HttpServletResponse.getOutputStream（）方法返回的ServletOuputStream对象，其内部使用java.io.ByteArrayOutputStream的write（int b）方法实现ServletOuputStream类的write（int b）方法。完整的代码如例16-10所示。

 例16-10　ByteArrayServletOutputStream.java
```java
import java.io.ByteArrayOutputStream
import java.io.IOException;
import javax.servlet.ServletOutputStream;
import javax.servlet.WriteListener;

public class ByteArrayServletOutputStream extends ServletOutputStream
{
	ByteArrayOutputStream baos;

	ByteArrayServletOutputStream(ByteArrayOutputStream baos)
	{
		this.baos=baos;
	} 

	public void write(int data) throws IOException
	{
		baos.write(data);
	}

	public boolean isReady()
	{
		return true;
	}

	public void setWriteListener(WriteListener listener){}

}


```

 isReady（）和setWriteListener（）方法是Servlet 3.1规范中新增的抽象方法，用于实现非阻塞式IO的写入操作，在本例中我们用不上。

* Step3：编写MyResponseWrapper.java
MyResponseWrapper类从HttpServletResponseWrapper类继承，并重写了getWriter（）和getOutputStream（）方法，用构建在ByteArrayOutputStream之上的PrintWriter对象和ServletOuputStream对象替换Web容器创建的PrintWriter和ServletOuputStream对象。完整的代码如例16-11所示。

 例16-11　MyResponseWrapper.java

```java
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;

public class MyResponseWrapper extends HttpServletResponse
{
	private ByteArrayOutputStream baos;
	private ByteArrayServletOutputStream basos;
	private PrintWriter pw;

	public MyResponseWrapper(HttpServletResponse response)
	{
		super(response);
		//创建ByteArrayOutputStream对象
		baos=new ByteArrayOutputStream();

		//用ByteArrayOutputStream对象作为参数，
		//构造ByteArrayServletOutputStream对象
		basos=new ByteArrayServletOutputStream(baos);

		//用ByteArrayOutputStream 对象作为参数，
		//构造PrintWriter对象
		pw=new PrintWriter(baos);
	}

	public PrintWriter getWriter()
	{
		return pw;
	}

	public ServletOutputStream getOutputStream()
	{
		return basos;
	}

	/**
	 * 以字节数组的形式返回输出流缓冲区中的内容
	 */
	public byte[] toByteArray()
	{
		return baos.toByteArray();
	}

}

```

* Step4：编写GuestbookFilter.java
GuestbookFilter是过滤器类，它利用MyRequestWrapper和MyResponseWrapper类来替换请求中的特殊字符和响应中的不雅字句。不雅字句与替换的内容以Java属性文件的格式保存到一个文件中，文件的路径名作为过滤器类的初始化参数在web.xml文件中进行配置。完整的代码如例16-12所示。

 例16-12　GuestbookFilter.java
```java
import java.io.*;
import java.util.*;
import javax.servlet.*;
import javax.servlet.http.*;

public class GuestbookFilter implements Filter
{
	private static final String WORD_FILE="word_file";

	HashMap<String,String> hm=new HashMap<String,String>();

	/**
	 * 在init()方法中，读取保存了不雅字句和替换内容的文件，
	 * 并以不雅字句作为key，替换内容作为value，保存到Hashmap对象中
	 */
	public void init(FilterConfig filterConfig) throws ServletException
	{
		String configPath=filterConfig.getInitParameter(WORD_FILE);
		
		ServletContext sc=filterConfig.getServletContext();
		String filePath=sc.getRealPath(configPath);

		try
		{
			FileReader fr=new FileReader(filePath);
			BufferedReader br=new BufferedReader(fr);

			String line;
			while(null!=(line=br.readLine()))
			{
				String[] strTemp=line.split("=");
				hm.put(strTemp[0],strTemp[1]);
			}
		}
		catch(IOException ie)
		{
			throw new ServletException("du过滤文件信息出错！");
		}

	}
	public void doFilter(ServletRequest request,ServletResponse response,FilterChain)
			throws IOException,ServletException
	{
		HttpServletRequest httpReq=(HttpServletRequest)request;
		HttpServletResponse httpResp=(HttpServletResponse)response;
		//得到请求和响应对象的封装类对象
		MyRequestWrapper reqWrapper=new MyRequestWrapper(httpReq);
		MyResponseWrapper respWrapper=new MyResponseWrapper(httpResp);

		chain.doFilter(reqWrapper,respWrapper);

		String content=new String(respWrapper.toByteArray());
		String result=replaceText(content);
		httpResp.setContentType("text/html;charset=utf-8");

		PrintWriter out=httpResp.getWriter();
		out.println(result);
		out.close();

	}
	/**
	 * 对内容中的不雅字句进行过滤
	 */
	public String replaceText(String content) throws IOException
	{
		StringBuffer sb=new StringBuffer(content);
		Set keys=hm.keySet();
		Iterator it=keys.iterator();
		while(it.hasNext())
		{
			String key=(String)it.next();
			int index=sb.indexOf(key);
			while(-1!=index)
			{
				sb.replace(index,index+key.length(),(String)hm.get(key));
				index=sb.indexOf(key);
			}
			
		}
		return sb.toString();
	}
	public void destroy(){}

}

```
* Step5：准备留言板程序
读者可以将第8章的留言板程序中的部分文件复制到本章Web应用程序的目录下，需要复制的文件包括say.html、process.jsp和index.jsp文件。修改process.jsp，删除第3行的<%@ include file="util.jsp" %>，删除第18、19、25行的对toHtml（）方法的调用（可参见第8.6节的Step5）。修改index.jsp，在下面两段代码处添加out.flush（）语句（可参见第8.6节的Step6）。

```java
//原第26～30行
if(rowCount==0)
{
	out.println("当前没有任何留言！");
	out.flush();
	return;
}

//原最后一行
</html><%out.flush();%>

```

 注意　out.flush（）的调用非常重要，否则MyResponseWrapper类的toByteArray（）方法将得不到缓冲区中的内容。

* Step6：配置JDBC数据源
编辑%CATALINA_HOME%\conf\Catalina\localhost\ch16.xml文件，配置JDBC数据源，内容如例16-13所示。
例16-13　ch16.xml

```
<Context docBase="\user\yw\filter" reloadable="true">
	<Resource name="jdbc/bookstore" auth="Container" 
		type="javax.sql.DataSource"
		maxTotal="100" maxIdle="30" maxWaitMillis="10000"
		username="root" password="12345678"
		driverClassName="com.mysql.cj.jdbc.Driver"
		url="jdbc:mysql://localhost:3306/bookstore?useSSL=false&amp;
		serverTimezone=UTC&amp;autoReconnect=true"/>

</Context>
```

 注意　运行本节例子程序的前提条件是用于保存留言数据的数据库表已经存在，如果读者还没有创建，可参见第8.6节的Step1。

* Step7：创建不雅字句与替换内容的文件
笔者将保存不雅字句和替换内容的文件word.txt存放到WEB-INF目录下。不雅字句的内容读者可以自己来定，笔者给出了下面三个不雅词汇与替换内容，如例16-14所示。
例16-14　word.txt

```
我靠=我*
fuck=****
他妈的=他**
```

* Step8：编译源文件，部署过滤器
打开命令提示符，进入F:\JSPLesson\ch16\src目录，执行下面的命令：

```java
javac -d ..\WEB-INF\classes *.java
```

编辑web.xml文件，将前面两节的过滤器配置注释起来，添加对本例的过滤器的配置。修改后的内容如例16-15所示。
例16-15　web.xml
```
...
<filter>
	<filter-name>GuestbookFilter</filter-name>
	<filter-class>com.banyuan.filter.GuestbookFilter</filter-class>
	<init-param>
		<param-name>word_file</param-name>
		<param-value>/WEB-INF/word.txt</param-value>
	</init-param>
</filter>

<filter-mapping>
	<filter-name>GuestbookFilter</fiter-name>
	<url-pattern>/process.jsp</url-pattern>
</filter-mapping>

<filter-mapping>
	<filter-name>GuestbookFilter</fiter-name>
	<url-pattern>/index.jsp</url-pattern>
	<dispatcher>REQUEST</dispatcher>
	<dispatcher>FORWARD</dispatcher>
</filter-mapping>

```


 当用户直接访问index.jsp页面，或者在程序中通过RequestDispatcher.forward（）方法访问时，容器都将会调用GuestbookFilter。

* Step9：运行Web应用程序，测试GuestbookFilter
启动Tomcat服务器，打开浏览器，在地址栏中输入http://localhost:8080/ch16/say.html，
出现页面后，输入一些HTML代码及不雅的字句，如图16-6所示。

 图16-6　在留言时输入HTML代码和不雅字句

 单击“提交”按钮，你将看到如图16-7所示的内容。

 从图16-7中可以看到，我们编写的过滤器已经生效了，用户输入的HTML代码被原封不动地显示了出来，而输入的不雅字句则被屏蔽了。

 图16-7　过滤特殊字符和不雅字句后的留言显示页面

 提示　有读者问：在利用包装类和过滤器解决留言板程序中的两个问题的例子中，用自己编写的MyResponseWrapper类重写getWriter（）和getOutputStream（）方法，并将该类的对象用chain.doFilter（）方法发送给目标资源，但是JSP页面的out对象是使用PageContext的getOut（）方法得到的，是JspWriter类型，和用getWriter（）得到的PrintWriter对象好像并没有什么关系啊？
笔者的回答：在第8.4.2节介绍JSP的out对象时就已经说过，“out对象实际上是PrintWriter对象的带缓冲的版本（在out对象内部使用PrintWriter对象来输出数据）”。




