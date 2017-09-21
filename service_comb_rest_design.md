## 设计理念
ServiceComb 支持开发者使用三种不同的风格，经典RPC、SpringMVC和JAX RS来定义业务接口，同时使用Open API来约束接口定义，一松一紧，兼顾了开发者的使用习惯和早期遗留系统的迁移，同时也让开发者遵循一定的约束，避免滥用。比较典型的例子包括早期IE定义和扩展的HTML标签，有些标签给开发者带来了极大的便利和生产效率的提升，后期随着用户规模的增长，以及用户对于跨浏览器支持的诉求越来越强烈，做好浏览器兼容测试就越来越成为开发的瓶颈。从gRPC的设计中也吸取了很多灵感，gRPC使用ProtoBuf IDL进行接口定义，为了能够跨语言和平台，gRPC在IDL定义上做了很多的简化，开发者需要采用非常简洁的IDL语言描述接口，失去了灵活性，但又无所不能，我们可以使用gRPC完成各种业务场景的开发。ServiceComb 直接选取了Open API来作为接口的约束，以更好的适应微服务的开发。Open API是一种REST风格主导的规范，同时兼顾了RPC的接口描述。

## 如何开始
一个很好的实践就是gRPC所作的，开始前先写IDL，通过IDL生成代码桩，开发者就在上面开始工作了。这种方式对于经典RPC的开发者或许可以忍受，熟练的SpringMVC和JAX RS开发者往往不可接受，为什么不先把代码写出来呢？

```java
public Person query(String id);
```

或者
```java
public Object findFromType(String type);
```

