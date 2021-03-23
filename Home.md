# Spring Cloud框架开发笔记

### 简介

Spring Cloud=分布式微服务架构的一站式解决方案，是多种微服务架构落地技术的集合体，俗称微服务全家桶。

### 版本选型

Spring boot：官网强烈建议升级到2.x版本（1.5版本建议不再使用）。【2.2.2.RELEASE】

Spring cloud：版本以伦敦地铁站命名（A-Z），H版对应Spring Boot2.2.x版本，G对应2.1.x。spring cloud目前已停更。【Hoxton.SR1】

Spring cloud alibaba：【2.1.0.RELEASE】

Java：Java8

Maven：3.5及以上

Mysql：5.7及以上

cloud有些组件已经停更，以下组件不建议使用：

- 服务注册：Nacos替换Eureka
- 服务调用：OpenFeign替换Feign
- 服务降级：sentienl替换Hystrix
- 服务网关：gateway替换Zuul
- 服务配置：Nacos替换Config
- 服务总线：Nacos替换Bus

alibaba的Nacos几乎替换了很多coud原生组件，是目前的主流框架。

该教程以订单-支付模块为实战。

## 创建父工程

### Pom文件DependencyManagement和Dependency

 Maven中使用dependencyManagement元素来提供了一种管理依赖版本号的方式。通常会在一个组织或者项目的最顶层的父POM中看到dependencyManagement元素。

使用pom.xml中的dependencyManagement元素能让所有在子项目中引用一个依赖而不用显式的列出版本号。Maven会沿着父子层次向上走，直到找到一个拥有dependencyManagement元素的项目，然后它就会使用这个dependencyManagement元素中指定的版本号。

这样做的好处就是：如果有多个子项目都引用同一样依赖，则可以避免在每个使用的子项目里都声明一个版本号，这样当想升级或切换到另一个版本 时，只需要在顶层父容器里更新，而不需要一个一个子项目的修改；另外如果某个子项目需要另外一个版本，只需要声明version就可。

`注意：dependencyManagement里只是声明依赖，并不实现引入，因此子项目需要显示的声明需要用的依赖`；

`如果不在子项目中声明依赖，是不会从父项目中继承下来的；只有在子项目中写了该依赖项，并且没有指定具体版本，才会从父项目中继承该项，并且version和scope都读取自父pom`；

父工程创建完成后执行mvn:install将父工程发布到仓库方便子工程继承

### Maven中的optionnal和scope

optional是Maven依赖jar时的一个选项，表示该依赖是可选的，项目之间依赖不传递。不设置optional（默认）或者optional是false，表示传递依赖。在Maven项目中，恰当的使用optional配置，可以在很大程度上减少jar包的大小，提升编译和发布速度。

scope元素主要用来控制依赖的使用范围，指定当前包的依赖范围和依赖的传递性，也就是哪些依赖在哪些classpath中可用。常见的可选值有：compile, provided, runtime, test, system等。

- compile：默认值。compile表示对应依赖会参与当前项目的编译、测试、运行等，是一个比较强的依赖。打包时通常会包含该依赖，部署时会打包到lib目录下。比如：spring-core这些核心的jar包。
- Test：scope为test表示依赖项目仅参与测试环节，在编译、运行、打包时不会使用。最常见的使用就是单元测试类【junit依赖】。
- Runtime：runntime仅仅适用于运行和测试环节，在编译环境下不会被使用。比如编译时只需要JDBC API的jar，而只有运行时才需要JDBC驱动实现。【mysql驱动包】
- provided：provided适合在编译和测试的环境，和compile功能相似，但provide仅在编译和测试阶段生效，provide不会被打包，也不具有传递性。
- System: system范围依赖与provided类似，不过依赖项不会从maven仓库获取，而需要从本地文件系统提供。使用时，一定要配合systemPath属性。不推荐使用，尽量从Maven库中引用依赖。

### Maven install和package命令

Maven install 安装指令，其做了两件事情：

**1.** 将项目打包（jar/war），将打包结果放到项目下的 **target** 目录下

**2.** 同时将上述打包结果放到**本地仓库**的相应目录中，供其他项目或模块引用（以gav形式引用）

而Maven package只是将项目打包并把打包结果放在target目录下。

## 编写微服务模块

主要步骤就是：

1. 建module
2. 改POM
3. 写YML
4. 主启动
5. 业务类

数据传输：(vue->)controller->service->dao->mysql，一般现在不用关心前端，java程序员只需要传给前端json串就行了。

### 知识点

#### 序列化问题

在java web开发过程中，json数据格式是规范的前端数据格式，java对象->json对象称之为序列化。一个对象序列化的接口，一个类只有实现了Serializable接口，它的对象才是可序列化的。因此如果要序列化某些类的对象，这些类就必须实现Serializable接口。而实际上，Serializable是一个空接口，没有什么具体内容，它的目的只是简单的标识一个类的对象可以被序列化。@ResponseBody是作用在方法上的，@ResponseBody 表示该方法的返回结果直接写入 HTTP response body 中，以json字符串形式。

服务消费者一般都是80端口，因为80可以省略。

【微服务消费者】 只需要controller就可以了，不需要操作数据库。

#### RestTemplate

RestTemplate提供了多种便捷访问远程Http服务的方法，是一种简单便捷的访问restful服务模版类，是Spring提供的用于访问Rest服务的客户端模版工具集。

(Url, requestMap, ResponseBean.class)这三个参数分别代表Rest请求地址，请求参数，HTTP响应被转换成的对象类型。

主要方法：

getForObject：返回对象为响应体中数据转化成的对象，基本上可以理解为json

getForEntity：返回对象为ResponseEntity对象，包含了响应中的一些重要信息，比如响应头、响应状态、响应体等

想要更详细的信息用getForEntity。

### Spring配置类

（1）概念：从Spring3.0，@Configuration用于定义配置类，`可替换xml配置文件`，被注解的类内部包含有一个或多个被@Bean注解的方法。
@Configuration可理解为用spring的时候xml里面的<beans>标签
@Bean可理解为用spring的时候xml里面的<bean>标签
（2）用途
作为spring配置Bean的一种方式之一。
（3）@Bean注解
会实例化、配置并初始化一个新的对象，这个对象会由spring IoC 容器管理。

### 注解的使用

- @controller 控制器（注入服务）用于标注控制层，相当于struts中的action层
- @service 服务（注入dao）用于标注服务层，主要用来进行业务的逻辑处理
- @repository（实现dao访问）用于标注数据访问层，也可以说用于标注数据访问组件，即DAO组件
- @Component （把普通pojo实例化到spring容器中，相当于配置文件中的<bean id="" class="">)，泛指各种组件，就是说当我们的类不属于各种归类的时候（不属于@Controller、@Services等的时候），我们就可以使用@Component来标注这个类。SpringBoot 在注入文件失败时，可能实例化类缺少@Component

@Component和@bean的区别

@Component注解表明一个类会作为组件类，并告知Spring要为这个类创建bean；@Bean注解告诉Spring这个方法将会返回一个对象，这个对象要注册为Spring应用上下文中的bean。通常方法体中包含了最终产生bean实例的逻辑。两者的目的是一样的，都是注册bean到Spring容器中。

@Component（@Controller、@Service、@Repository）通常是通过类路径扫描来自动侦测以及自动装配到Spring容器中。而@Bean注解通常是我们在标有该注解的方法中定义产生这个bean的逻辑。@Component 作用于类，@Bean作用于方法

## 服务注册

微服务之间的调用就像病人看医生一样，随着病人增多，管理起来就会很麻烦，所以需要一个门诊台，管理记录医生还有多少号，有多少病人，然后进行统一调度管理。

一般服务注册中心和服务提供者都是集群状态，以避免单点故障。

- 服务治理：Spring Cloud封装了Netflix公司开发的Eureka模块来实现服务治理。在传统的rpc远程调用框架中，管理每个服务与服务之间依赖关系比较复杂，管理比较复杂，所以需要使用服务治理，管理服务与服务之间的依赖关系，可以实现服务调用、负载均衡、容错等，实现服务发现与注册。

### Eureka

Eureka包含两个组件：Eureka Server和Eureka Client。

Eureka Server提供服务注册服务，各个微服务节点通过配置启动后，会在EurekaServer中进行注册，这样Eureka中的`服务注册表`中将会存储所有可用服务节点的信息，服务节点的信息可以在界面中直观看到。

EurekaClient是一个java客户端，用于简化EurekaServer的交互，客户端同时也具备一个内置的、使用轮询负载算法的负载均衡器。在应用启动后，将会向EurekaServer发送心跳。如果EurekaServer在多个心跳周期没有接受到某个节点的心跳。Eureka Server将会从服务注册表中把这个服务节点移除。 

##### 单节点Eureka部署

添加依赖->修改application.yml文件->主启动加上@EnableEurekaServer注解

```yml
server:
  port: 7001

eureka:
  instance:
    hostname: localhost #eureka服务端实例名称
  client:
    #false表示不向注册中心注册自己
    register-with-eureka: false
    #false表示自己端就是注册中心，我的指责就是维护服务实例，并不需要去检索服务
    fetch-registry: false
    service-url:
      #设置与eureka server交互的地址，查询服务和注册服务都需要依赖这个地址
      #缩紧和空格一个都不能少！！！！否则会报错！！！
      defaultZone: http://${eureka.instance.hostname}:${server.port}/eureka/
```

客户端不再累述。

##### Eureka集群部署

一句话：互相注册、相互守望。

修改hosts文件

```bash
###SpringCloud###
127.0.0.1 eureka7001.com
127.0.0.1 eureka7002.com
```

修改application.yml

```yml
server:
  port: 7001

eureka:
  instance:
    #hostname: localhost #单机部署eureka服务端实例名称
    hostname: eureka7001.com #集群部署eureka服务端实例名称
  client:
    #false表示不向注册中心注册自己
    register-with-eureka: false
    #false表示自己端就是注册中心，我的指责就是维护服务实例，并不需要去检索服务
    fetch-registry: false
    service-url:
      #设置与eureka server交互的地址，查询服务和注册服务都需要依赖这个地址
      #缩紧和空格一个都不能少！！！！否则会报错！！！
      #defaultZone: http://${eureka.instance.hostname}:${server.port}/eureka/
      defaultZone: http://eureka7002.com:7002/eureka  #相互注册
```

功能模块相应要注册进Eureka集群

```yaml
defaultZone: http://eureka7001.com:7001/eureka,http://eureka7002.com:7002/eureka
```

启动时候一定要先启动Eureka集群，在启动功能模块。

服务提供者部署为集群时，服务消费者的请求url不能写死，要写服务名称。

```java
public static final String PAYMENT_URL = "http://CLOUD-PAYMENT-SERVICE";
```

此时还需要使用`@LoadBalanced注解`赋予RestTemplate负载均衡的能力，这样才能通过微服务名称调用我们的微服务。否则会出错。(默认是轮询算法)

#### 服务发现

对于注册进eureka里面的微服务，可以通过服务发现来获得该服务的信息。

```java
   //业务类添加信息
		@Resource
    private DiscoveryClient discoveryClient;

    @GetMapping(value = "/payment/discovery")
    public Object discovery(){
        List<String> services = discoveryClient.getServices();
        for(String element : services){
            log.info("***element:"+element);
        }

        List<ServiceInstance> instances = discoveryClient.getInstances("CLOUD-PAYMENT-SERVICE");
        for(ServiceInstance instance : instances){
            log.info(instance.getServiceId()+"\t"+instance.getHost()+"\t"+instance.getPort()+"\t"+instance.getUri());
        }
        return this.discoveryClient;
    }


//主启动加上类注解
@EnableEurekaClient
```

#### Eureka自我保护

保护模式主要用于一组客户端和Eureka Server之间存在网络分区场景下的保护。一旦进入保护模式，Eureka Server将会尝试保护其服务注册表中的信息，不再删除服务注册表中的数据，也就是不会注销任何微服务。

一句话：某时刻某一个微服务不可用了，Eureka不会立刻清理，依旧会对该微服务的信息进行保存，属于CAP里面的AP分支。

当EurekaServer节点在短时间内丢失过多客户端时（可能发生了网络分区故障），那么这个节点就会进入自我保护模式。

如果首页看到EMERGENCY!这段提示，说明Eureka进入了保护模式。

### Zookeeper

zookeeper是一个分布式协调工具，可以实现注册中心功能。【自行安装和配置】

改POM

```xml
<!-- SpringBoot整合zookeeper客户端 -->
<dependency>
  <groupId>org.springframework.cloud</groupId>
  <artifactId>spring-cloud-starter-zookeeper-discovery</artifactId>
</dependency>
```

写yml

```yml
spring:
  application:
    name: cloud-provider-payment #微服务名称
  cloud:
    zookeeper:
      connect-string: localhost:2181 #默认地址为本地2181端口
```

主启动只需要`@EnableDiscoveryClient`注解即可。**该注解用于向使用consul或者zookeeper作为注册中心时注册服务。**

#### 解决zookeeper版本jar包冲突问题

 启动后会报错，原因是自身带的jar包跟zookeeper服务器里装的jar包版本不一致而引起了冲突。一般不会改服务器上zk的版本，那么我们需要修改POM文件:

```xml
        <!-- SpringBoot整合zookeeper客户端 -->
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-zookeeper-discovery</artifactId>
            <!-- 先排出自带的zookeeper3.5.3 -->
            <exclusions>
                <exclusion>
                    <groupId>org.apache.zookeeper</groupId>
                    <artifactId>zookeeper</artifactId>
                </exclusion>
            </exclusions>
        </dependency>
        <!-- 添加zookeeper3.4.9版本-->
        <dependency>
            <groupId>org.apache.zookeeper</groupId>
            <artifactId>zookeeper</artifactId>
            <version>3.4.9</version>
        </dependency>
```

服务节点是临时还是持久呢？当微服务实例挂掉后，zk会立即清除，所以是临时的。满足CP。

实际生产中，用zk作为服务注册中心的比较少。

### Consul

Consul 是一套开源的分布式服务发现和配置管理系统，用GO语言开发的。  提供了微服务系统中的服务治理、配置中心、控制总线等功能。这些功能中的每一个都可以根据需要单独使用，也可以一起使用以构建全方位的服务王哥，总之Consul提供了一种完整的服务网格解决方案。【自行安装下载】

改POM

```xml
<!-- SpringCloud consul-server -->
<dependency>
		<groupId>org.springframework.cloud</groupId>
  	<artifactId>spring-cloud-starter-consul-discovery</artifactId>
</dependency>
```

写yml

```yml
server:
	port: 8006
spring:
	application:
		name: consul-provider-payment
  ###consul注册中心地址
  cloud:
    consul:
      host: localhost
      port: 8500
      discovery:
        service-name: ${spring.application.name}
```

#### 三个注册中心的异同点

| 组件名    | 语言 | CAP  | 服务健康检查 | 对外暴漏接口 | Spring Cloud集成 |
| --------- | ---- | ---- | ------------ | ------------ | ---------------- |
| Eureka    | Java | AP   | YES          | HTTP         | YES              |
| Consul    | Go   | CP   | YES          | HTTP/DNS     | YES              |
| Zookeeper | Java | CP   | YES          | Client       | YES              |



## 服务调用

### Ribbon

Spring Cloud Ribbon是机遇Netflix Ribbon实现的一套`客户端负载均衡工具`，主要功能是提供客户端的软件负载均衡算法和服务调用。

Ribbon客户端组件提供一系列完善的配置项如连接超时，重试等。简单的说就是在配置文件中列出Load Balancer后面所有的机器，Ribbon会自动帮助你基于某种规则去连接这些机器。我们很容易使用Ribbon实现自定义的负载均衡算法。**它可以和其他所需请求的客户端结合使用，和eureka结合只是其中一个实例。**

**Ribbon目前也进入了维护模式。**未来可能会被spring cloud loadbalancer替换，但它仍是目前的主流。

#### Ribbon本地负载均衡客户端 VS Nginx服务端负载均衡

集中式LB：Nginx是服务器负载均衡，客户端所有请求都会交给nginx，然后由nginx实现转发请求，负载均衡是由服务端实现的。即在服务的消费方和提供方之间使用独立的LB设施，由该设施负责把访问请求通过某种策略转发至服务提供方。

进程内LB：Ribbon是本地负载均衡，在调用微服务接口的时候，会在注册中心上获取注册信息服务列表之后缓存到JVM本地，从而在本地实现RPC远程服务调用技术。即LB逻辑集成到消费方，消费方从服务注册中心获知有哪些地址可用，然后自己在从这些地址中选择出一个合适的服务器。

#### 工作流程

- 第一步先选择同一区域内负载较少的Eureka Server。
- 第二步在根据用户指定的策略（`随机、轮询、根据响应时间加权重`），在server取到的服务注册列表中选择一个地址。

`之前案例没有添加Ribbon也能做负载是因为新版的Eureka Client已经帮我们集成了Ribbon依赖。`

#### Ribbon核心组件IRule及负载规则替换

IRule是设置Ribbon负载均衡规则的一个接口，Ribbon默认的负载均衡规则有七种，出厂规则为轮询。

**注意：自定义Ribbon配置类不能放在@ComponentScan所扫描的当前包下以及子包下，否则我们自定义的这个配置类就会被所有的Ribbon客户端所共享，达不到特殊定制化的目的。（即不能放在com.atguigu.springcloud包下）**

1. 新建package com.atguigu.myrule

2. 在这个包下新建MySelfRule规则类

   ```java
   @Configuration
   public class MySelfRule {
       @Bean
       public IRule myRule(){
           return new RandomRule();//定义为随机
       }
   }
   ```

3. 为主启动添加注解

   ```java
   //表示访问"CLOUD-PAYMENT-SERVICE"服务使用MySelfRule规则
   @RibbonClient(name = "CLOUD-PAYMENT-SERVICE",configuration = MySelfRule.class)
   ```

#### Ribbon负载均衡算法

轮询负载均衡算法：rest接口第几次请求数 % 服务器集群总数量 = 实际调用服务器位置下标，每次服务重启后rest接口计数从1开始。

#### 手写一个负载算法：原理+JUC（CAS+自旋锁）

1. 8001/8002微服务改造controller

   ```java
   @GetMapping(value = "/payment/lb")
   public String getPayment(){
     return serverPort;
   }
   ```

2. 80服务去掉@LoadBalanced注解

3. 已有需求，先写接口。

   ```java
   public interface LoadBalancer {
       ServiceInstance instances(List<ServiceInstance> serviceInstances);
   }
   
   /*******************/
   
   //实现类
   @Component //表示将此类标记为Spring容器中的一个Bean，不加的话会扫描不到
   public class MyLB implements LoadBalancer{
       private AtomicInteger atomicInteger = new AtomicInteger(0);
   
       public final int getIncrement(){
           int current;
           int next;
           do{
               current = this.atomicInteger.get(); //得到当前的值
               next = current >= 2147483647 ? 0 : current + 1;
           }while (!this.atomicInteger.compareAndSet(current,next));//自旋
           System.out.println("***next:"+next);
           return next;
       }
   
       @Override
       public ServiceInstance instances(List<ServiceInstance> serviceInstances) {
           int index = atomicInteger.getAndIncrement() % serviceInstances.size();
           return serviceInstances.get(index);
       }
   }
   ```

4. 修改OrderController

   ```java
   @GetMapping(value = "consumer/payment/lb")
   public String getPaymentLB(){
   List<ServiceInstance> instances = discoveryClient.getInstances("CLOUD-PAYMENT-SERVICE");
   if(instances == null || instances.size() <= 0){
   return null;
   }
   ServiceInstance serviceInstance = loadBalancer.instances(instances);
   URI uri = serviceInstance.getUri();
   
   return restTemplate.getForObject(uri+"/payment/lb",String.class);
   }
   ```



### OpenFeign

#### 介绍

Feign旨在使编写Java Http客户端变得更容易。前面在使用Ribbon + RestTemplate时，利用RestTemplate对http请求的封装处理，形成了一套模版化的调用方法。但是在实际开发中，由于对服务依赖的调用可能不止一处，往往一个接口会被多处调用，所以通常都会针对每个微服务自行封装一些客户端类来包装这些依赖服务的调用。所以，Feign在此基础上做了进一步封装，由他来帮助我们定义和实现依赖服务接口的定义。在Feign的实现下，我们只需要创建一个接口并使用注解的方式来配置它（以前是Dao接口上面标注Mapper注解，现在是一个微服务接口上面标注一个Feign注解即可），即可完成对服务提供方的接口绑定，简化了使用Spring Cloud Ribbon时，自动封装服务调用客户端的开发量。

Feign集成了Ribbon，利用Ribbon维护了Payment的服务列表信息，并且通过轮询实现了客户端的负载均衡。而与Ribbon不同的是，通过feign只需要定义服务绑定接口且以声明式的方法，优雅而简单的实现了服务调用。

#### 使用

1. 新建消费客户端feign-order80，改pom，添加依赖

   ```xml
   <!-- openfeign -->
   <dependency>
   <groupId>org.springframework.cloud</groupId>
   <artifactId>spring-cloud-starter-openfeign</artifactId>
   </dependency>
   ```

2. 写yml

   ```yml
   #微服务一定要有服务端口号和服务名称
   server:
     port: 80
   
   eureka:
     client:
       #表示是否将自己注册进EurekaServer 默认true
       register-with-eureka: false
       service-url:
         defaultZone: http://eureka7001.com:7001/eureka,http://eureka7002.com:7002/eureka #集群版
   ```

3. 主启动添加@EnableFeignClients注解

4. 业务类

   编写业务逻辑接口+@FeignClient配置调用provider服务

   ```java
   @Component
   @FeignClient(value = "CLOUD-PAYMENT-SERVICE")  //表示这是一个作为Feign功能使用的接口,value表示请求的哪个微服务
   public interface PaymentFeignService {
   
       @GetMapping(value = "/payment/get/{id}")  //微服务提供者对外暴漏的服务地址
       public CommonResult<Payment> getPaymentById(@PathVariable("id") Long id);
   }
   ```

5. 控制层controller

   ```java
   @RestController
   @Slf4j
   public class OrderFeignController {
   
       @Resource
       private PaymentFeignService paymentFeignService;
   
       @GetMapping(value = "/consumer/payment/get/{id}") //消费者对外提供的服务地址
       public CommonResult<Payment> getPaymentById(@PathVariable("id") Long id){
           return paymentFeignService.getPaymentById(id);
       }
   }
   ```

#### openFeign超时控制

openFeign调用服务接口默认等待1s，超过后就会报错。为了避免这种情况，有时候我们需要设置Feign客户端的超时控制。

修改feign-order80的yml文件，添加：

```yml
#设置feign客户端超时时间(OpenFeign默认支持ribbon)
ribbon:
  #指的是建立连接所用的时间，适用于网络状况正常的情况下，两端连接所用的时间
  ReadTimeout: 5000
  #指的是建立连接后从服务器读取到可用资源所用的时间
  ConnectTimeout: 5000
```

表示可以等待5s。

#### OpenFeign日志打印功能

Feign提供了日志打印功能，我们可以通过配置来调整日志级别，从而了解Feign中Http请求的细节，说白了就是对Feign接口的调用情况进行监控和输出。

日志级别：

- NONE：默认的，不显示任何日志
- BASIC：仅记录请求方法、URL、响应状态吗及执行时间
- HEADERS：除了BASIC中定义的信息外，还有请求和响应头信息
- FULL：扯了HEADERS定义信息，还有请求和响应正文及原数据 

配置日志bean

```java
@Configuration
public class FeignConfig {
    @Bean
    Logger.Level feignLoggerLevel(){
        return Logger.Level.FULL;
    }
}
```

yml文件里需要开启日志的Feign客户端

```yaml
logging:
  level:
    #feign日志以什么级别监控哪个接口
    com.atguigu.springcloud.service.PaymentFeignService: debug
```



## 服务降级

复杂分布式体系结构中的应用程序有数十个依赖关系，每个依赖关系在某些时候将不可避免的失败。 

A调B、C，B、C又调其他微服务，这就是`扇出`。如果扇出的扇出的连路上某个微服务不可用，对微服务A的调用就会占用越来越多的系统资源，进而引起系统崩溃，所谓`雪崩效应`。对于高流量的应用来说，单一的后端依赖会导致所有服务器上的所有资源都在几秒钟内饱和，比失败更糟糕的是，这些应用程序还可能导致其他系统资源的紧张，导致整个系统发生更多的级联故障。

这些都表示需要对故障和延迟进行隔离管理，以便单个依赖的失败，不能取消整个应用程序或系统。

### Hystrix（已停更）

Hystrix是一个用于处理分布式系统的延迟和容错的开源库，能够保证在一个依赖出问题的情况下，不会导致整体服务的失败，避免级联故障，以提高分布式系统的弹性。

“断路器”本身是一种开关装置，当某个服务单元发生故障之后，通过断路器的故障监控（类似熔断保险丝），向调用方返回一个符合预期的、可处理的备选响应（FullBack），而不是长时间的等待或者抛出调用方无法处理的一场，这样就保证了服务调用方的线程不会被长时间、不必要的占用，从而避免了故障在分布式系统中的蔓延，乃至雪崩。

#### Hystrix重要概念

- 服务降级（fallback）：对出错的调用包装一下，不让客户端等待并立刻返回一个友好的提示，比如服务器忙，请稍后再试。
- 服务熔断（break）：类比保险丝达到最大服务访问后，直接拒绝访问，拉闸限电，然后调用服务降级的方法并返回友好提示。
- 服务限流（flowlimit）：秒杀高并发等操作，严禁一窝蜂的过来拥挤，大家排队，一秒钟N个，有序进行。

#### 整合Hystrix

新建工程hystrix-payment8001

改pom文件，添加hystrix依赖

```xml
<!-- hystrix -->
<dependency>
<groupId>org.springframework.cloud</groupId>
<artifactId>spring-cloud-starter-netflix-hystrix</artifactId>
</dependency>
```

#### Jmeter性能压测

进行JMeter压测后，tomcat的默认工作线程数被打满了，没有多余的线程来分解压力和处理，原来正常的服务也会变卡顿。

#### 80新建加入

OrderHystrixController调用Feign服务PaymentHystrixService，底层使用hystrix-payment8001微服务的PaymentService接口。

2W个线程压 8001，消费端80微服务再去访问正常的ok微服务8001地址要么等待很久，要么消费端报超时错误。

正因为有上述故障或表现不佳，才有我们的降级/容错/限流等技术的诞生。

超时导致服务器变慢：超时不再等待

出错（宕机或程序运行出错）：出错要有兜底

#### 服务降级

8001先从自身找问题，设置自身调用超时时间的峰值，峰值内可以正常运行，超过了需要有兜底的方法处理，作为服务降级fallback。

在需要降级处理的业务类接口上添加：

```java
    @HystrixCommand(fallbackMethod = "paymentInfo_TimeOutHandler",commandProperties = {
            @HystrixProperty(name = "execution.isolation.thread.timeoutInMilliseconds",value = "3000")
    }) //指定服务不可用（超时或出错）时的兜底方法,@HystrixProperty指定峰值上线
    public String paymentInfo_TimeOut(Integer id){
        int timeNumber = 3;
       // int age = 10 / 0; //制造一场代码
        try{
            TimeUnit.SECONDS.sleep(3);
        }catch (InterruptedException e){
            e.printStackTrace();
        }
        return "线程池: "+Thread.currentThread().getName()+" paymentInfo_TimeOut,id:  "+id+"\t"+"嘤嘤～～"+
        "耗时:"+timeNumber+"秒";
    }

    public String paymentInfo_TimeOutHandler(Integer id){
        return "线程池: "+Thread.currentThread().getName()+" paymentInfo_TimeOutHandler,id:  "+id+"\t"+"哭哭～～";
    }
```

主启动激活@EnableCircuitBreaker。

**HystrixCommand使用单独的线程池，起到了隔离的作用。**

------

80订单微服务，也可以更好的保护自己。Hystrix服务降级既可以放在客户端，也可以放在服务端，但一般放在客户端，因为客户端可以自己定制化峰值上线，自己离开。

客户端使用Hystrix和在服务端使用稍微有一点点不同。

**注意：我们自己配置过的热部署方式对java代码的改动明显，但对@HystrixCommand内属性的修改建议重启微服务**

改yml，让feign支持hystrix添加：

```yml
feign:
  hystrix:
    enabled: true
```

主启动加上@EnableHystrix注解

业务类的使用和在服务端一样，修改controller代码。

------

**问题1：每个业务方法对应一个兜底的方法，代码膨胀，需要统一的和自定义的分开**

解决方式：在业务类前加上全局fallback注解@DefaultProperties(defaultFallback = "payment_Global_FallbackMethod")。未使用fallback的方法将统一使用全局fallback方法收拾烂摊子。在方法面前加上@HystrixCommand注解。

**问题2业务逻辑代码和解决代码耦合度太高**

只需要为Feign客户端定义的接口添加一个服务降级处理的实现类即可实现解耦。

1. 重新建立一个类PaymentFallbackService实现该接口，统一为接口里面的方法进行异常处理

   ```java
   @Component
   public class PaymentFallbackService implements PaymentHystrixService{
       @Override
       public String paymentInfo_OK(Integer id) {
           return "------PaymentFallbackService fall back-paymentInfo_OK, 哭哭～～";
       }
   
       @Override
       public String paymentInfo_TimeOut(Integer id) {
           return "------PaymentFallbackService fall back-paymentInfo_TimeOut,哭哭～～";
       }
   }
   ```

2. 改yml，设置feign对hystrix的支持

   ```yml
   feign:
     hystrix:
       enabled: true
   ```

3. 修改PaymentHystrixService类的注解

   ```java
   @FeignClient(value = "CLOUD-PROVIDER-HYSTRIX-PAYMENT",fallback = PaymentFallbackService.class)
   ```

   表示这个类的接口如果出错，由PaymentFallbackService去降级处理

   **此时controller里面不需要@HystrixCommand注解**



## 服务熔断

当扇出链路的某个微服务出错不可用或者响应时间太长时，会进行服务的降级。进而熔断该节点的微服务调用，快速返回错误的响应信息。当检测到该节点微服务调用相应正常后，恢复调用链路。

在Spring Cloud框架里，熔断机制通过Hystrix实现。Hystrix会监控微服务间的调用状况，当失败的调用到一定阈值，缺省是5秒内20次调用失败，就会启动熔断机制。熔断机制的注解是@HystrixCommand。

### Hystrix

修改hystrox-payment8001的PaymentService

```java
    //======服务熔断
    @HystrixCommand(fallbackMethod = "paymentCircuitBreaker_fallback",commandProperties = {
            @HystrixProperty(name = "circuitBreaker.enabled",value = "true"),//是否开启断路器
            @HystrixProperty(name = "circuitBreaker.requestVolumeThreshold",value = "10"),//请求次数
            @HystrixProperty(name = "circuitBreaker.sleepWindowInMilliseconds",value = "10000"),//时间窗口期
            @HystrixProperty(name = "circuitBreaker.errorThresholdPercentage",value = "60"),//失败率达到多少后跳闸
    })//表示在10000毫秒这个时间窗口期内，10次请求60%失败就会触发断路器
    public String paymentCircuitBreaker(@PathVariable("id") Integer id){
        if (id < 0){
            throw new RuntimeException("******id 不能为负数");
        }
        String serialNumber = IdUtil.simpleUUID();

        return Thread.currentThread().getName()+"\t"+"调用成功，流水号"+serialNumber;
    }
    public String paymentCircuitBreaker_fallback(@PathVariable("id") Integer id){
        return "id 不能为负数，请稍后再试，～～id: "+id;
    }
```

#### 断路器工作流程

- 根据我们设定的规则，如果触发断路器，断路器状态就会从`CLOSED`变成`OPEN`
- `OPEN`状态，短期内**所有请求**都不能工作，即便是正确的请求。
- 过了我们时间窗口期设定的时间后，断路器会变成`HALF-OPEN`状态，下一次请求会尝试着让它进入。如果请求失败断路器在这个时间窗口期内会重新进入`OPEN`状态，如果请求成功，断路器会进入`CLOSED`状态。如此循环往复。

服务降级->进而熔断->恢复调用链路

当断路器打开的时候，再有请求调用的时候，将不会调用主逻辑。此时将会调用降级fallback，实现了自动地发现错误并将降级逻辑切换为主逻辑，减少相应时间延迟的效果。



## 服务监控HystrixDashboard

除了隔离依赖服务的调用以外，Hystrix还提供了准实时的调用监控（Hystrix Dashboard），Hystrix会持续地记录所有通过Hystrix发起的请求的执行信息，并以统计报表和图形的形式展示给用户，包括每秒执行多少请求多少成功，多少失败等。Netflix通过hystrix-metrics-event-stream项目实现了对以上指标的监控。Spring Cloud也提供了Hystrix Dashboard的整合，对监控的内容转化成可视化界面。

1. 新建hysteria-dashboard9001项目

2. 改pom

   ```xml
   <!-- hystrix dashboard -->
   <dependency>
   <groupId>org.springframework.cloud</groupId>
   <artifactId>spring-cloud-starter-netflix-hystrix-dashboard</artifactId>
   </dependency>
   ```

3. 写yml，加个端口就够了。

4. 主启动加上新的注解@EnableHystrixDashboard

5. 所有微服务提供类（8001 8002 8003）都需要监控依赖配置，添加actuator依赖。

6. 测试：http://localhost:9001/hystrix

### 监控8001

**注意：新版本Hystrix需要在主启动类MainAppHystrix8001中指定监控路径**

修改PaymentHystrixMain8001

```java
/*
    * 此配置是为了服务监控而配置，与服务容错本身无关，springcloud升级后的坑
    * ServletRegistrationBean因为springboot的默认路径不是"/hystrix.stream",
    * 只要在自己的项目里配置上下面的servlet就可以了*/
@Bean
public ServletRegistrationBean getServlet(){
  HystrixMetricsStreamServlet streamServlet = new HystrixMetricsStreamServlet();
  ServletRegistrationBean registrationBean = new ServletRegistrationBean(streamServlet);
  registrationBean.setLoadOnStartup(1);
  registrationBean.addUrlMappings("/hystrix.stream");
  registrationBean.setName("HystrixMetricsStreamServlet");
  return registrationBean;
}
```

9001监控8001，在localhost:9001/hystrix页面上填写监控地址http://localhost:8001/hystrix.stream

 

## 服务网关

Zuul不推荐使用了

### Gateway

Cloud全家桶中有个很重要的组件就是网关，在1.x版本中都采用的Zuul网关；但在2.x版本中，zuul的升级一直跳票。Spring Cloud最后自己研发了一个网关替代Zuul，那就是SpringCloud Gateway。

SpringCloud Gateway是Spring Cloud的一个全新项目，它旨在为微服务架构提供一种简单有效的统一的API路由管理方式。**为了提升网关性能，SpringCloud Gateway是基于WebFlux框架实现的，而WebFlux框架底层使用了高性能的Reactor模式通信框架Netty**，而Zuul是非Reactor模式的老版本，Zuul 1.x**基于Servlet 2.5使用阻塞架构**，它不支持任何长连接（如WebSocket），Zuul的设计模式和Nginx比较像，每次I/O操作都是从工作线程中选择一个执行，请求线程被阻塞到工作线程完成，但是差别是Nginx用C++实现，Zuul用Java实现，而JVM本身会有第一次加载较慢的情况，使得Zuul的性能相对较差。

Spring Cloud Gateway的目标提供统一的路由方式且基于Filter链的方式提供了网关基本的功能。例如：安全，监控/指标，和限流。

#### Gateway三大核心概念

- Route（路由）：路由是构建网关的基本模块，它由ID，目标URI，一系列的断言和过滤器组成，如果断言为true，则匹配该路由。
- Predicate（断言）：开发人员可以匹配HTTP请求中的所有内容，如果请求与断言相匹配则进行路由。
- Filter（过滤）：指的是Spring框架中GatewayFilter的实例，使用过滤器，可以在请求被路由前或之后对请求进行修改。

#### Gateway工作流程

- 客户端向Gateway发出请求，然后在Gateway Handler Mapping中找到与请求相匹配的路由，将其转发到Gateway Web Handler。
- Handler再通过指定的过滤器链来请求发送到我们实际的服务执行业务逻辑，然后返回。
- Filter在"pre"类型的过滤器可以做参数校验，权限校验，流量监控，日志输出，协议转换等。在"post"类型的过滤器中可以做响应的内容，响应头的修改，日志的输出，流量监控等有着非常重要的作用。

核心逻辑就是`路由转发+执行过滤链`

#### 配置服务网关

新建工程gateway9527

**Pom**

```xml
        <!-- gateway -->
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-gateway</artifactId>
        </dependency>
        <!-- eureka client -->
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
        </dependency>
```

网关作为一种微服务也要注册进eureka。

**application.yml**

```yml
server:
  port: 9527

spring:
  application:
    name: cloud-gateway
  cloud:
    gateway:
      routes:
        - id: payment_route             #路由ID，没有固定规则但要求唯一，建议配合服务名
          uri: http://localhost:8001    #匹配后提供服务的路由地址
          predicates:
            - Path=/payment/get/**      #断言，路径相匹配的进行路由

        - id: payment_route2             #路由ID，没有固定规则但要求唯一，建议配合服务名
          uri: http://localhost:8001    #匹配后提供服务的路由地址
          predicates:
            - Path=/payment/lb/**      #断言，路径相匹配的进行路由

eureka:
  instance:
    hostname: cloud-gateway-service
  client: #微服务提供者provider注册进eureka服务列表内
    register-with-eureka: true
    fetch-registry: true
    service-url:
      defaultZone: http://eureka7001.com:7001/eureka,http://eureka7002.com:7002/eureka
```

网关没有业务类。

**启动9527报错**

```java
Parameter 0 of method modifyResponseBodyGatewayFilterFactory in org.springframework.cloud.gateway.config.GatewayAutoConfiguration required a bean of type 'org.springframework.http.codec.ServerCodecConfigurer' that could not be found.
```

原因：依赖冲突，spring-cloud-starter-gateway与spring-boot-starter-web和spring-boot-starter-webflux依赖冲突

解决：删掉web和actuator依赖

**访问说明**

- 添加网关之前访问：http://localhost:8001/payment/get/1
- 添加网关之后访问：http://localhost:9527/payment/get/31

#### Gateway网关路由配置的两种方式

第一种就是前面的yml配置方式；第二种是在代码中注入RouteLocator的Bean

业务需求：通过9527网关访问到外网的百度新闻网址

添加一个配置类，重启应用即可

```java
@Configuration
public class GetWayConfig {
    @Bean
    public RouteLocator customeRouteLocator(RouteLocatorBuilder routeLocatorBuilder){
        RouteLocatorBuilder.Builder routes = routeLocatorBuilder.routes();

        /*
        * 配置了一个id为path_route_atguigu1的路由规则，
        * 当访问地址http://localhost:9527/guonei时会自动转发到地址：http://news.baidu.com/guonei
        * */
        routes.route("path_route_atguigu1",
                r -> r.path("/guonei").
                uri("http://news.baidu.com/guonei")).build();
        return routes.build();
    }
}
```



#### 通过微服务名实现动态路由

目前问题：路由地址被写死，微服务通常以集群方式提供服务。因此需要从网关侧识别负载

默认情况下Gateway会根据注册中心的服务列表，以注册中心上微服务名为路径创建动态路由进行转发，从而实现动态路由功能。

修改application.yml

```yml
spring:
  application:
    name: cloud-gateway
  cloud:
    gateway:
      discovery:
        locator:
          enabled: true #开启从注册中心动态创建路由的功能，利用微服务名进行路由
      routes:
        - id: payment_route             #路由ID，没有固定规则但要求唯一，建议配合服务名
          #uri: http://localhost:8001    #匹配后提供服务的路由地址
          uri: lb://cloud-payment-service
          predicates:
            - Path=/payment/get/**      #断言，路径相匹配的进行路由

        - id: payment_route2             #路由ID，没有固定规则但要求唯一，建议配合服务名
          #uri: http://localhost:8001    #匹配后提供服务的路由地址
          uri: lb://cloud-payment-service
          predicates:
            - Path=/payment/lb/**      #断言，路径相匹配的进行路由
```

**需要注意的是uri的协议为lb，表示启用Gateway的负载均衡功能。lb://serviceName时spring cloud gateway在微服务中自动为我们创建的负载均衡uri**

#### predicate的使用

Spring Cloud Gateway将路由匹配作为Spring WebFlux HandlerMapping基础架构的一部分。Spring Cloud Gateway包括许多内置的Route Predicate工厂。所有这些Predicate都与HTTP请求的不同属性匹配。多个Route Predicate工厂可以进行组合。

Spring Cloud Gateway创建Route对象时，使用RoutePredicateFactory创建Predicate对象，Predicate对象可以赋值给Route。Spring Cloud Gateway包含许多内置的Route Predicate Factorier。

所有这些谓词都匹配HTTP请求的不同属性。多种谓词工厂可以组合，并通过逻辑and。

**常用的Route Predicate**

```yml
predicates:
  - Path=/payment/lb/**      #断言，路径相匹配的进行路由
  - After=2021-03-19T17:04:06.087+08:00[Asia/Shanghai] #表示在这个时间之后，请求路由才有效
  #- Before=2021-03-19T17:04:06.087+08:00[Asia/Shanghai]
  #- Between=2021-03-19T17:04:06.087+08:00[Asia/Shanghai]
  #Cookie Route Predicate需要两个参数，一个是Cookie name，一个是正则表达式。路由规则会通过获取对应的Cookie name值和正则表达式去匹配，如果匹配上就会执行路由，如果没有则不执行。
  - Cookie=username,zzyy
  #请求头要有X-Request-Id属性并且值为整数的正则表达式
  - Header=X-Request-Id,\d+
```

时间格式的获取可以写一个测试类（在test/java下创建测试类）打印时间。

```java
public class T2 {
    public static void main(String[] args) {
        ZonedDateTime zbj = ZonedDateTime.now(); //默认时区
        System.out.println(zbj);
        //2021-03-19T17:04:06.087+08:00[Asia/Shanghai]
    }
}
```

发送带cookie的get请求命令：

```bash
curl http://localhost:9527/payment/lb --cookie "username=zzyy"
```

发送带Header的get请求命令：

```bash
curl http://localhost:9527/payment/lb -H "X-Request-Id:123"
```



#### Filter的使用

路由过滤器可用于修改进入的HTTP请求和返回的HTTP响应，路由过滤器只能指定路由进行使用。Spring Cloud Gateway内置了多种路由过滤器，他们都由GatewayFilter的工厂类来产生。

用法和predicates类似：

```yml
filters:
  - AddRequestParameter=X-Request-Id,1024 #过滤器工厂会在匹配的请求头加上一对请求头，名称为X-Request-Id值为1023
```

**自定义过滤器**

新建一个类

```java
@Component
@Slf4j
public class MyLogGateWayFilter implements GlobalFilter, Ordered {

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        log.info("********come in MylogGatewayFilter: "+new Date());
        //过滤逻辑，请求带有uname字段，并且不能为空
        String uname = exchange.getRequest().getQueryParams().getFirst("uname");
        if(uname == null){
            log.info("*******用户名为null，非法用户！！");
            exchange.getResponse().setStatusCode(HttpStatus.NOT_ACCEPTABLE);
            return exchange.getResponse().setComplete();
        }
        //传给下一个过滤器
        return chain.filter(exchange);
    }

    @Override
    public int getOrder() {
        return 0;
    }
}
```



## 服务配置

微服务意味着要将单体应用中的业务拆分成一个个子服务，每个服务的粒度相对较小，因此系统中会出现大量的服务。由于每个服务都需要必要的配置信息才能运行，所以一套集中式的、动态的配置管理设施是必不可少的。

SpringCloud提供了ConfigServer来解决这个问题，我们每一个微服务自己带着一个application.yml，上百个配置文件的管理......

### SpringCloud Config分布式配置中心

SpringCloud Config为微服务架构中的微服务提供集中化的外部配置支持，配置服务器为各个微服务应用的所有环境提供了一个`中心化的外部配置`。

SpringCloud Config分为服务端和客户端两部分。

服务端也称为分布式配置中心，它是一个独立的微服务应用，用来连接配置服务器并为客户端提供获取配置信息，加密/解密信息等访问接口。

客户端则是通过指定的配置中心来管理应用资源，以及业务相关的配置内容，并在启动的时候从配置中心获取和加载配置信息。配置服务器默认采用git来存储配置信息，这样就有助于对环境配置进行版本管理，并且可以通过git客户端工具来方便的管理和访问配置内容。

#### 能干嘛？

1. 集中管理配置文件
2. 不同环境不同配置
3. 运行期间动态调整配置，不再需要在每个服务部署的机器上编写配置文件，服务会向配置中心统一拉取自己的配置
4. 当配置发生变动时，服务不再需要重启即可感知到配置的变化并应用新的配置
5. 将配置信息以REST接口的形式暴露

#### 服务端搭建

**前提：IDEA已经整合github，否则后面测试时会出错**

1. 在github上新建一个名为springcloud-config的Repository，并克隆到本地

2. 新建Module模块config-center-3344，它即为cloud的配置中心模块cloud config center

   ```xml
           <!-- config-server依赖 -->
           <dependency>
               <groupId>org.springframework.cloud</groupId>
               <artifactId>spring-cloud-config-server</artifactId>
           </dependency>
   ```

3. application.yml

   ```yml
   server:
     port: 3344
   
   spring:
     application:
       name: cloud-config-center #注册进Eureka服务器的微服务名
     cloud:
       config:
         server:
           git:
             uri: git@github.com:YRXING/springcloud-config.git #github上面的git仓库名
             #搜索目录
             search-paths:
               - springcloud-config
         #读取分支
         label: main
         
   #服务注册到eureka地址
   eureka:
     client:
       service-url: 
         defaultZone: http://localhost:7001/eureka,http://localhsot:7002/eureka
   
   ```

4. 主启动加入@EnableConfigServer注解,修改hosts文件：127.0.0.1 config-3344.com

**关于启动ConfigCenter后报错Auth fail，是因为没有成功连上github**如果IDEA没有配置github，uri可以用https方式，指定用户和密码来连接：

```yml
spring:
  application:
    name: cloud-config-center #注册进Eureka服务器的微服务名
  cloud:
    config:
      server:
        git:
          #uri: git@github.com:YRXING/springcloud-config.git #github上面的git仓库名
          uri: https://github.com/YRXING/springcloud-config.git
          #搜索目录
          search-paths:
            - springcloud-config
          username: ****
          password: ****
      #读取分支
      label: main
```



#### 配置读取规则

```yml
/{lable}/{application}-{profile}.yml #lable：分支
/{application}-{profile}.yml				 #默认master分支
/{application}/{profile}/{lable}		 #返回json字符串，需要自己解析
```



#### 客户端搭建

1. 新建module config-client3355

2. 添加依赖

   ```xml
           <!-- config-client依赖 -->
           <dependency>
               <groupId>org.springframework.cloud</groupId>
               <artifactId>spring-cloud-starter-config</artifactId>
           </dependency>
   ```

3. 新建bootstrap.yml

   application.yml是用户级的资源配置项

   Bootstrap.yml是系统级的，优先级更高，他们不会被本地配置覆盖。

   Spring Cloud会创建一个"Bootstrap Context"，作为Spring应用的Application Context的父上下文。初始化的时候，Bootstrap Context负责从外部资源加载配置属性并解析配置。这两个上下文共享一个从外部获取的Environment。

   `要将Client模块下的application.yml文件改为bootstrap.yml，这是很关键的`，因为bootstrap先加载。

   ```yml
   server:
     port: 3355
   
   spring:
     application:
       name: config-client
     cloud:
       #config客户端配置
       config:
         label: main #分支名称
         name: config #配置文件名称
         profile: dev #读取的后缀
         #以上三个读取：main分支上config-dev.yml的配置文件
         uri: http://localhost:3344 #配置中心地址
   eureka:
     client:
       service-url: 
         defaultZone: http://localhost:7001/eureka
   ```

4. 主启动，业务类

   ```java
   @RestController
   public class ConfigClientController {
       @Value("${config.info}")
       private String configInfo;
       
       @GetMapping("/configInfo")
       public String getConfigInfo(){
           return configInfo;
       }
   }
   ```

以上表示从配置中心的config-dev.yml读取config.info的信息。

#### 客户端之动态刷新****

**分布式配置动态刷新问题**：修改github上配置文件内容。刷新3344，发现配置中心立刻响应，刷新3355，发现ConfigCient客户端没有任何响应，除非自己重启或者重新加载。

1. 修改3355模块pom，引入actuator依赖，这个插件含义是自己发生变化能够被别人监控到

2. 修改yml，暴露监控端口

   ```yml
   #暴露监控端点
   management:
     endpoints:
       web:
         exposure:
           include: "*"
   ```

3. 主启动添加@RefreshScope注解，具备刷新能力

4. 此时想要获取新的内容还需要post请求刷新3355，相当于激活一下。

   ```bash
   curl -X POST "http://localhost:3355/actuator/refresh"
   ```

   此时刷新url后就能获取最新配置，避免了服务重启。

假如有多个微服务客户端，每一个微服务都要执行一次post请求手动刷新？可否广播，一次通知，处处生效？能否定点刷新特定的机器？这些就是消息总线要做的事情



## 服务总线

在微服务架构中，通常会使用轻量级的消息代理来构建一个公用的消息主题，并让系统中所有微服务实例都连接上来。由于该主题中产生的消息会被所有实例监听和消费，所以称它为消息总线。在总线上的各个实例，都可以方便地广播一些需要让其他连接在该主题上的实例都知道的消息。

### SpringCloud Bus分布式消息总线

配合Spring Cloud Config使用可以实现配置的动态刷新。Spring Cloud Bus是用来将分布式系统的节点与轻量级消息系统链接起来的框架，它整合了java事件处理机制和消息中间件的功能（消息中间件不是Queue就是Topic），目前支持两种消息代理：RabbitMQ和kafka。

基本原理：ConfigClient实例监听MQ中同一个topic（默认是SpringCloudBus）。当一个服务刷新数据的时候，它会把这个信息放入Topic中，这样其他监听同一Topic的服务就能得到通知，然后去更新自身的配置。
