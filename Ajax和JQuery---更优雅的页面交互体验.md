
## JSON
 json是JavaScript提供的一种数据交换格式
### json对象和json串
#### json对象: 我们就是指js中的对象 {属性名:属性值, 属性名:属性值}

```
var person={name:"zhangsan",age:18,sex:"男",
	getName:function(){       
		return this.name;
}};
```

在js中如何访问对象中的值 : 对象名.属性名

#### json串: 指的就是字符串, 花括号中的key都必须用""包起来

 var person = '{"name": "zhangsan", "age": 18, "sex": "女"}';
 而在servlet如果使用ajax作为请求的话，请求参数不要是 json串 ,
 可以为json对象, 也可以为key=value字符串, 推荐是key=value字符串

>使用原生态javascript写法：

>>* 如何将json串转换为json对象:

>>```
>>var person2="{\"name\":\"zhangsan\",\"age\":18,\"sex\":\"男\"}";
>> alert(person2);
>> //eval("("+json串+")");
>> person3=eval("("+person2+")");
>> alert(person3);
>> alert(person3.name);
>>```

>>* 将json对象转换成json串
>>```
>> //JSON.stringify(json对象);
>> person4=JSON.stringify(person);
>> alert(person4);
>>
>>```

>使用jquery写法：

>>* 将json对象转化为js对象
>>```
>>//parseJSON 将json对象转化为js对象
>> var jsonString = "{\"id\":1,\"name\":\"zhangsan\",\"password\":\"123456\"}";
>> var user = $.parseJSON(jsonString);
>> alert(user.id);
>> alert(user.name);
>> alert(user.password);
>>
>> var jsonArray = "[\"suns\",\"huxz\"]";
>> var names = $.parseJSON(jsonArray);
>> for( var i = 0; i < names.length; i++){
>> alert(names[i]);
>> }
>>
>>```
 
## GSON 简介
GSON是一个Java语言编写的用于处理JSON数据格式的开源应用程序编程接口项目。它将Java对象转换为JSON表示。还可以用于将JSON字符串转换为等效的Java对象。

gson包包含了JSON数据处理的所有常见类和接口。gson内部的子包reflect, annotation, 和 stream。reflect包包含处理Java泛型类型信息的类和接口。annotation包包含相关的类和接口，用于对象属性的自定义名称映射。stream包包含与读写相关的类和接口。
GSON设计的初衷如下:
有一个简单的转换机制，可以将Java对象转换为JSON。GSON Java项目有大量的实用方法作为api供开发人员使用。
允许将先前存在的不可修改的Java对象转换为JSON和从JSON转换。
定制对象的表示。GSON为对象字段提供了名称的自定义映射，同时将其序列化为JSON字符串。
提供一个紧凑和格式化的输出。默认情况下，为Java对象生成的JSON字符串是紧凑的形式。GSON提供漂亮的打印设备以使其以人类可读的格式。

### 1. 在 GSON 中创建你的第一个 JSON
在本节中，将学习实例化GSON及其各种方法的含义，然后是一个快速示例代码，展示包装类型Java对象的基本序列化。
步骤1 - 实例化GSON
要使用GSON库，Gson类需要实例化一个com.google.GSON的对象。GSON对象不维护任何状态，这个特性有助于在多个地方重用GSON对象。
GSON库提供了实例化的两种方法:
默认方法
构造器使用设置方法

默认方法
在这种方法中，可以使用new关键字实例化GSON类对象。这种方法创建了一个没有设置的object实例。
构造器使用设置方法
在这种方法中，可以使用GsonBuilder类和create方法创建一个GSON类对象:
Gson gson = new GsonBuilder ().create ();
前面的代码调用了GsonBuilder的create方法，它返回一个Gson对象进行初始化。
下表列举了GSON公共的一些方法：


方法|描述
--- | ---
fromJson |此方法用于反序列化以获取Java对象。 API中有此方法的重载的形式。|
toJson |该方法将Java对象序列化为等效的JSON表示形式。 API中有此方法的重载的形式。|
toJsonTree |该方法使用它们的泛型类型序列化对象。API中有此方法的重载的形式。|


