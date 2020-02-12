# Quick Start With Spring Boot
## Hello World Demo
[Hello World](https://github.com/wanggit/antrpc_demo/tree/master/hello_world)
## Dependency
The **Zookeeper** url is `localhost:2181`
```xml
<dependency>
    <groupId>io.github.wanggit</groupId>
    <artifactId>antrpc-spring-boot-starter</artifactId>
    <version>2.0.1.RELEASE</version>
</dependency>
```

## Interfaces
Create a maven project `demo_commons`, Create a `HelloService` interface like the follow:
```java
package io.github.wanggit.antrpc.demo.commons;

public interface HelloService {

    String sayHello(String name);

}
```
And use Maven install the jar.
```xml
<dependency>
	<groupId>io.github.wanggit.antrpc.demo.commons</groupId>
	<artifactId>demo_commons</artifactId>
	<version>1.0-SNAPSHOT</version>
</dependency>
```

## Service Provider
Create a maven project `service_provider`. import `spring-boot` and `demo_commons` jars.
```xml
<properties>
	<java.version>1.8</java.version>
</properties>

<dependencies>
	<dependency>
		<groupId>io.github.wanggit</groupId>
		<artifactId>antrpc-spring-boot-starter</artifactId>
		<version>2.0.1.RELEASE</version>
	</dependency>

	<dependency>
		<groupId>io.github.wanggit.antrpc.demo.commons</groupId>
		<artifactId>demo_commons</artifactId>
		<version>1.0-SNAPSHOT</version>
	</dependency>

	<dependency>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter</artifactId>
	</dependency>
	<dependency>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-web</artifactId>
	</dependency>

	<dependency>
		<groupId>org.projectlombok</groupId>
		<artifactId>lombok</artifactId>
		<optional>true</optional>
	</dependency>
	<dependency>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-test</artifactId>
		<scope>test</scope>
		<exclusions>
			<exclusion>
				<groupId>org.junit.vintage</groupId>
				<artifactId>junit-vintage-engine</artifactId>
			</exclusion>
		</exclusions>
	</dependency>
</dependencies>
```
The `ServiceProviderApplication` tagged by `@EnableAntRpc`.
```java
package io.github.wanggit.demo.service_provider;

import io.github.wanggit.antrpc.boot.EnableAntRpc;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
@EnableAntRpc
public class ServiceProviderApplication {

    public static void main(String[] args) {
        SpringApplication.run(ServiceProviderApplication.class, args);
    }

}

```
Service provider implements the `io.github.wanggit.antrpc.demo.commons.HelloService` interface.
```java
package io.github.wanggit.antrpc.demo2.service;

import io.github.wanggit.antrpc.commons.annotations.RpcMethod;
import io.github.wanggit.antrpc.commons.annotations.RpcService;
import io.github.wanggit.antrpc.demo.commons.HelloService;

@RpcService
public class HelloServiceImpl implements HelloService {

    @RpcMethod
    @Override
    public String sayHello(String s) {
        return "Hello " + s;
    }

}

```
Class tagged by `@RpcService` are exported as remote services. Method tagged by `@RpcMethod` are exported as remote method.

Modify the `application.properties` file.
```properties
server.port=8082
spring.application.name=service_provider1

antrpc.port=6060
antrpc.zk-servers=localhost:2181
```
The `spring.application.name` must not be null, It will be used service name.

## Service Consumer
Create a maven project `service_consumer`. import `spring-boot` and `demo_commons` jars.
```xml
<properties>
	<java.version>1.8</java.version>
</properties>

<dependencies>

	<dependency>
		<groupId>io.github.wanggit.antrpc.demo.commons</groupId>
		<artifactId>demo_commons</artifactId>
		<version>1.0-SNAPSHOT</version>
	</dependency>

	<dependency>
		<groupId>io.github.wanggit</groupId>
		<artifactId>antrpc-spring-boot-starter</artifactId>
		<version>2.0.1.RELEASE</version>
	</dependency>

	<dependency>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter</artifactId>
	</dependency>
	<dependency>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-web</artifactId>
	</dependency>

	<dependency>
		<groupId>org.projectlombok</groupId>
		<artifactId>lombok</artifactId>
		<optional>true</optional>
	</dependency>
	<dependency>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-test</artifactId>
		<scope>test</scope>
	</dependency>
</dependencies>
```

The `ServiceConsumerApplication` tagged by `@EnableAntRpc`.
```java
package io.github.wanggit.demo.service_consumer;

import io.github.wanggit.antrpc.boot.EnableAntRpc;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
@EnableAntRpc
public class ServiceConsumerApplication {

    public static void main(String[] args) {
        SpringApplication.run(ServiceConsumerApplication.class, args);
    }

}
```

Create a spring controller class, and import `io.github.wanggit.antrpc.demo.commons.HelloService`
```java
package io.github.wanggit.antrpc.demo1.web;

import io.github.wanggit.antrpc.commons.annotations.RpcAutowired;
import io.github.wanggit.antrpc.demo.commons.HelloService;
import org.springframework.util.StopWatch;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;


@RestController
@RequestMapping("demo")
public class DemoController {

  @RpcAutowired private HelloService helloService;

  @GetMapping("sayHello")
  public String sayHello(@RequestParam("name") String name) {
    StopWatch stopWatch = new StopWatch();
    String result = helloService.sayHello(name);
    stopWatch.stop();
    System.out.println(stopWatch.prettyPrint());
    return result;
  }
}

```
The field tagged with `@RpcAutowired` are reference remote services.

Modify `application.properties` file.
```properties
spring.application.name=service_consumer1

antrpc.port=6061
antrpc.zk-servers=localhost:2181
```
The spring.application.name must not be null, It will be used service name.

## Test
Start up the service provider and the service consumer.
```bash
curl http://localhost:8081/demo/sayHello?name=antrpc
```
OK! Congratulations!

