
>考虑生活中的一个场景，110报警中心收到群众报警电话，根据报警的内容（报警地点、事情紧急程度），将报警请求交由不同的派出所进行处理。在这里，110报警中心充当了一个调度员的角色，它负责将各种报警请求转发给实际的处理单位。这种处理模型的好处是：
 * ①给人们提供了统一的报警方式（拨打110）。
 * ②另一方面，报警中心可以根据报案人所处的位置、派出所的地理位置与人员状况，合理调度资源，安排就近的派出所及时出警。
 * ③报警中心并不处理具体的案件，缩短了对报警请求的响应时间。
 >在Web应用中，这种处理模型也得到了广泛的应用，这种调度员的角色通常由Servlet来充当，我们把这样的Servlet叫作控制器（Controller）。在控制器中，可以将请求转发（Request Dispatching）给另外一个Servlet或者JSP页面，甚至是静态的HTML页面，然后由它们进行处理并产生对请求的响应。要完成请求转发，就要用到javax.servlet.RequestDispatcher接口。


## RequestDispatcher接口
 RequestDispatcher对象由Servlet容器创建，用于封装一个由路径所标识的服务器资源。利用RequestDispatcher对象，可以把请求转发给其他的Servlet或JSP页面。在RequestDispatcher接口中定义了两种方法。

* public void forward（ServletRequest request,ServletResponse response）throws Servlet Exception,java.io.IOException

 该方法用于将请求从一个Servlet传递给服务器上的另外的Servlet、JSP页面或者是HTML文件。在Servlet中，可以对请求做一个初步的处理，然后调用这个方法，将请求传递给其他的资源来输出响应。要注意的是，这个方法必须在响应被提交给客户端之前调用，否则，它将抛出IllegalStateException异常。在forward（）方法调用之后，原先在响应缓存中的没有提交的内容将被自动清除。

* public void include（ServletRequest request,ServletResponse response）throws Servlet Exception,java.io.IOException

 该方法用于在响应中包含其他资源（Servlet、JSP页面或HTML文件）的内容。和forward（）方法的区别在于：利用include（）方法将请求转发给其他的Servlet，被调用的Servlet对该请求做出的响应将并入原先的响应对象中，原先的Servlet还可以继续输出响应信息。而利用forward（）方法将请求转发给其他的Servlet，将由被调用的Servlet负责对请求做出响应，而原先Servlet的执行则终止。

## 得到RequestDispatcher对象
 有三种方法可以得到RequestDispatcher对象。一是利用ServletRequest接口中的getRequestDispatcher（）方法：

* public RequestDispatcher getRequestDispatcher（java.lang.String path）

 另外两种是利用ServletContext接口中的getNamedDispatcher（）和getRequestDispatcher（）方法：

* public RequestDispatcher getRequestDispatcher（java.lang.String path）
 
* public RequestDispatcher getNamedDispatcher（java.lang.String name）

 可以看到ServletRequest接口和ServletContext接口各自提供了一个同名的方法getRequestDispatcher（），那么这两个方法有什么区别呢？两个getRequestDispatcher（）方法的参数都是资源的路径名，不过ServletContext接口中的getRequestDispatcher（）方法的参数必须以斜杠（/）开始，被解释为相对于当前上下文根（context root）的路径。

>例如：/myservlet是合法的路径，而../myservlet是不合法的路径；而ServletRequest接口中的getRequestDispatcher（）方法的参数不但可以是相对于上下文根的路径，而且可以是相对于当前Servlet的路径。

>例如：/myservlet和myservlet都是合法的路径，如果路径以斜杠（/）开始，则被解释为相对于当前上下文根的路径；如果路径没有以斜杠（/）开始，则被解释为相对于当前Servlet的路径。ServletContext接口中的getNamedDispatcher（）方法则是以在部署描述符中给出的Servlet（或JSP页面）的名字作为参数。

>提示　
>>调用ServletContext对象的getContext（）方法可以获取另一个Web应用程序的上下文对象，利用该上下文对象调用getRequestDispatcher（）方法得到的RequestDispatcher对象，可以将请求转发到另一个Web应用程序中的资源。但要注意的是，要跨Web应用程序访问资源，需要在当前Web应用程序的<context>元素的设置中，指定crossContext属性的值为true。


## 请求转发的实例

 在这个例子中，我们编写一个PortalServlet，在这个Servlet中，首先判断访问用户是否已经登录，如果没有登录，则调用RequestDispatcher接口的include（）方法，将请求转发给LoginServlet2（为了和第2.2.3节的LoginServlet区分），LoginServlet2在响应中发送登录表单；如果已经登录，则调用RequestDispatcher接口的forward（）方法，将请求转发给WelcomeServlet，向用户显示欢迎信息。

```java
package com.yw.ch02.servlet;

import java.io.IOException;
import java.io.PrintWriter;

import javax.servlet.RequestDispatcher;
import javax.servlet.ServletContext;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

/**
 * Servlet implementation class PortalServlet
 */
@WebServlet( "/PortalServlet" )
public class PortalServlet extends HttpServlet {
    private static final long serialVersionUID = 1L;
       
    /**
     * @see HttpServlet#HttpServlet()
     */
    public PortalServlet() {
        super();
        // TODO Auto-generated constructor stub
    }

    /**
     * @see HttpServlet#doGet(HttpServletRequest request, HttpServletResponse response)
     */
    protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        response.setCharacterEncoding("utf-8");
        request.setCharacterEncoding("utf-8");
        response.getWriter().append("Served at: ").append(request.getContextPath());
        PrintWriter out=response.getWriter();

        out.println("<html><head>");
        out.println("<title>登录页面</title>");
        out.println("</head><body>");
        
        String name=request.getParameter("username");
        String pwd=request.getParameter("password");
        
        if("zhangsan".equals(name)&&"1234".equals(pwd)) {
            ServletContext context=getServletContext();
            RequestDispatcher rd=context.getRequestDispatcher("/welcome");
            rd.forward(request, response);
        }
        else {
            RequestDispatcher rd=request.getRequestDispatcher("login2");
            rd.include(request, response);
        }

        out.println("</body></html>");
        out.close();

    
    }

    /**
     * @see HttpServlet#doPost(HttpServletRequest request, HttpServletResponse response)
     */
    protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        // TODO Auto-generated method stub
        doGet(request, response);
    }

}


```

```java
package com.yw.ch02.servlet;

import java.io.IOException;
import java.io.PrintWriter;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

/**
 * Servlet implementation class LoginServlet
 */
@WebServlet("/LoginServlet")
public class LoginServlet extends HttpServlet {
    private static final long serialVersionUID = 1L;
       
    /**
     * @see HttpServlet#HttpServlet()
     */
    public LoginServlet() {
        super();
        // TODO Auto-generated constructor stub
    }

    /**
     * @see HttpServlet#doGet(HttpServletRequest request, HttpServletResponse response)
     */
    protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        response.setCharacterEncoding("utf-8");
        request.setCharacterEncoding("utf-8");
        response.getWriter().append("Served at: ").append(request.getContextPath());
        PrintWriter out=response.getWriter();
            
        out.println("<form method=post action=portal>");
        out.println("<table>");
        
        out.println("<tr>");
        out.println("<td>请输入用户名</td>");
        out.println("<td><input type=text name=username></td>");
        out.println("</tr>");
        
        out.println("<tr>");
        out.println("<td>请输入密码</td>");
        out.println("<td><input type=password name=password></td>");
        out.println("</tr>");
        
        out.println("</table>");
        out.println("</form>");
                
        //不要调用out.close（）关闭输出流对象，
        //因为一旦关闭，响应将被提交，那么在PortalServlet中调用include（）方法之后的代码将不再有效。
    }

    /**
     * @see HttpServlet#doPost(HttpServletRequest request, HttpServletResponse response)
     */
    protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        // TODO Auto-generated method stub
        doGet(request, response);
    }

}


```


## sendRedirect()和forward()方法的区别

 HttpServletResponse接口的sendRedirect（）方法和RequestDispatcher接口的forward（）方法都可以利用另外的资源（Servlet、JSP页面或HTLM文件）来为客户端进行服务，但是这两种方法有着本质上的区别。

 下面分别给出了sendRedirectt（）方法和forward（）方法的工作原理图，如图所示。

  交互过程如下：
![](http://by-camp.oss-cn-shanghai.aliyuncs.com/jee01/7.jpeg)
 
* ①浏览器访问Servlet1。

* ②Servlet1想让Servlet2为客户端服务。

* ③Servlet1调用sendRedirect（）方法，将客户端的请求重定向到Servlet2。

* ④浏览器访问Servlet2。

* ⑤Servlet2对客户端的请求做出响应。

  
从图中的交互过程可以看出，调用sendRedirect（）方法，实际上是告诉浏览器Servlet2所在的位置，让浏览器重新访问Servlet2。调用sendRedirect（）方法，会在响应中设置Location响应报头。要注意的是，这个过程对于用户来说是透明的，浏览器会自动完成新的访问。从图2-12浏览器的地址栏中，可以看到，显示的URL是重定向之后的URL。
 交互过程如下：
![](http://by-camp.oss-cn-shanghai.aliyuncs.com/jee01/8.jpeg)

* ①浏览器访问Servlet1。
 
* ②Servlet1想让Servlet2对客户端的请求进行响应，于是调用forward（）方法，将请求转发给Servlet2进行处理。

* ③Servlet2对请求做出响应。

