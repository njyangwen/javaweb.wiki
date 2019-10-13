执行完目录如下：
![](https://img-blog.csdnimg.cn/2019070623360348.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2phcGFuc3R1ZHlsYW5n,size_16,color_FFFFFF,t_70)


 

步骤如下：

## 1.通过brew安装maven

```
brew   install     maven
```

![](https://img-blog.csdnimg.cn/20190706231908664.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2phcGFuc3R1ZHlsYW5n,size_16,color_FFFFFF,t_70)
 

## 2.执行maven clean

==============
```
mvn clean package依次执行了clean、resources、compile、testResources、testCompile、test、jar(打包)等７个阶段。
mvn clean install依次执行了clean、resources、compile、testResources、testCompile、test、jar(打包)、install等8个阶段。
mvn clean deploy依次执行了clean、resources、compile、testResources、testCompile、test、jar(打包)、install、deploy等９个阶段。
```
主要区别如下：

package命令完成了项目编译、单元测试、打包功能，但没有把打好的可执行jar包（war包或其它形式的包）布署到本地maven仓库和远程maven私服仓库


install命令完成了项目编译、单元测试、打包功能，同时把打好的可执行jar包（war包或其它形式的包）布署到本地maven仓库，但没有布署到远程maven私服仓库


deploy命令完成了项目编译、单元测试、打包功能，同时把打好的可执行jar包（war包或其它形式的包）布署到本地maven仓库和远程maven私服仓库　　

==============
```
mvn -v    查看版本

maven clean 是清除target目录下的之前打好的jar包或者是war包；
```
![](https://img-blog.csdnimg.cn/20190706232622683.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2phcGFuc3R1ZHlsYW5n,size_16,color_FFFFFF,t_70)

 

## 3.build成功后，运行jar包
![](https://img-blog.csdnimg.cn/20190706233304899.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2phcGFuc3R1ZHlsYW5n,size_16,color_FFFFFF,t_70)


 

 

 

 
