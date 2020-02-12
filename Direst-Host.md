If it has many service providers, Which will be called in the development environments. It difficult to debugging, so can be direct connection to a service provider.

**Example:**
There are two servcie providers, one listening on port 6062 and the other listening on port 6063. Now make sure all requests call port 6063. We can use a direct connection configuration.

# Demo
[Download The Demo](https://github.com/wanggit/antrpc_demo/tree/master/direct_host)

# Service Api Project
Create a maven project `direct_host_api` and create interface `io.github.wanggit.antrpc.demo.api.DirectHostService`.
```java
package io.github.wanggit.antrpc.demo.api;

public interface DirectHostService {

    String directHost(String param);

}
```
The `pom.xml`.
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>io.github.wanggit.antrpc.demo</groupId>
    <artifactId>direct_host_api</artifactId>
    <version>1.0-SNAPSHOT</version>

</project>
```

# Service Provider
Create a maven project `direct_host_provider` and maven import `direct_host_api`.

The `pom.xml`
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
		<groupId>io.github.wanggit.antrpc.demo</groupId>
		<artifactId>direct_host_api</artifactId>
		<version>1.0-SNAPSHOT</version>
	</dependency>
	<dependency>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter</artifactId>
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
Implements the `io.github.wanggit.antrpc.demo.api.DirectHostService` interface.
```java
package io.github.wanggit.demo.direct_host_provider.service;

import io.github.wanggit.antrpc.commons.annotations.RpcMethod;
import io.github.wanggit.antrpc.commons.annotations.RpcService;
import io.github.wanggit.antrpc.demo.api.DirectHostService;

@RpcService
public class DirectHostServiceImpl implements DirectHostService {

    @RpcMethod
    @Override
    public String directHost(String param) {
        System.out.println("Run........");
        return "Direct Host " + param;
    }
}

```
The `application.properties`
```properties
spring.application.name=direct_host_provider
antrpc.port=6060
antrpc.zk-servers=localhost:2181
```

# Service Consumer
Create a maven project `direct_host_consumer` and maven import `direct_host_api`.

The `pom.xml`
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
		<groupId>io.github.wanggit.antrpc.demo</groupId>
		<artifactId>direct_host_api</artifactId>
		<version>1.0-SNAPSHOT</version>
	</dependency>

	<dependency>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-web</artifactId>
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
Create a spring controller and import `io.github.wanggit.antrpc.demo.api.DirectHostService` interface.
```java
package io.github.wanggit.antrpc.demo.direct_host_consumer.web;

import io.github.wanggit.antrpc.commons.annotations.RpcAutowired;
import io.github.wanggit.antrpc.demo.api.DirectHostService;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("direct_host")
public class DirectHostController {

    @RpcAutowired
    private DirectHostService directHostService;

    @GetMapping("test")
    public String test(@RequestParam("content") String content){
        return directHostService.directHost(content);
    }

}

```
The `application.properties`
```properties
server.port=8082
spring.application.name=direct_host_consumer
antrpc.port=6061
antrpc.zk-servers=localhost:2181

antrpc.direct-hosts.io.github.wanggit.antrpc.demo.api.DirectHostService=localhost:6063
```
The **antrpc.direct-hosts.io.github.wanggit.antrpc.demo.api.DirectHostService=localhost:6063** configuration means direct access to the `localhost:6063` when the `io.github.wanggit.antrpc.demo.api.DirectHostService` interface is invoked.

# Test
## Run Service Provider
Run a servcie provider listening on port 6062.
```bash
java -jar -Dantrpc.port=6062 target/direct_host_provider-0.0.1-SNAPSHOT.jar
``
Run a service provider listening on port 6063.
```bash
java -jar -Dantrpc.port=6063 target/direct_host_provider-0.0.1-SNAPSHOT.jar
```
Start the service consumer.
```bash
java -jar target/direct_host_consumer-0.0.1-SNAPSHOT.jar
```
At last, run the command to test it.
```bash
curl http://localhost:8082/direct_host/test?content=xxxx
```