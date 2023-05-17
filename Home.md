# 介绍
callChain是一个处理调用链路关系的工具，在这里我们提供web视图——webgraph。使用这个工具后，你将清晰的知道系统中每一个入口背后的调用链路，以及每个链路节点上所花费的时间。你也可以有更清晰的思路怎么去优化系统的代码，可以很清晰的知道哪个节点耗时最长。
# 原理&效果
## 编译前的java文件
@CallChain
public class ExampleService {

    public void example(){
        System.out.println("example");
    }
}
## 编译后的class文件
@CallChain
public class ExampleService {

    public ExampleService() {
    }
    public void example() {
        LogPool.startLog("cn.fireface.call.example.compile.ExampleService.example");
        System.out.println("example");
        LogPool.endLog("cn.fireface.call.example.compile.ExampleService.example");
    }
}
# 接入webgraph后视图
访问项目域名+“callChain/index.html”即可访问视图   
例如：localhost/callChain/index.html  
![效果示例](https://raw.githubusercontent.com/GoWith/callChain/master/demo/vedio/img.png)

# 怎么接入
添加maven依赖到项目中即可（由于目前没有上传到中央仓库，故需要自己拉代码打包）

>    < dependency>

>       < groupId>cn.fireface.call</groupId>

>       < artifactId>web-graph</artifactId>

>       < version>1.0-SNAPSHOT</version>

>     < /dependency>
