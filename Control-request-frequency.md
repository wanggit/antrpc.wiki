In some cases we need to limit the frequency of access to the interface to N times in M seconds.
# Demo
[Control request frequency Demo](https://github.com/wanggit/antrpc_demo/tree/master/rate_limit)

# Service Api Project
Create a maven project `rate_limit_api` and create interface `io.github.wanggit.antrpc.demo.api.RateLimitService`.

The `pom.xml`.
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>io.github.wanggit.antrpc.demo</groupId>
    <artifactId>rate_limit_api</artifactId>
    <version>1.0-SNAPSHOT</version>

    <dependencies>
        <dependency>
            <groupId>io.github.wanggit</groupId>
            <artifactId>antrpc-core</artifactId>
            <version>2.0.0.RELEASE</version>
            <scope>compile</scope>
        </dependency>
    </dependencies>

</project>
```
The `pom.xml` depend on `antrpc-core` jar with compile scope. The purpose of this is to test the effect of the interface tagged by the `@RpcMethod` annotation.

The `io.github.wanggit.antrpc.demo.api.RateLimitService`
```java
package io.github.wanggit.antrpc.demo.api;

import io.github.wanggit.antrpc.commons.annotations.RpcMethod;

public interface RateLimitService {

    @RpcMethod(rateLimitEnable = true, limit = 10, durationInSeconds = 2)
    String upperIt(String content);

    String lowerIt(String content);

    String trim(String content);

}

```
The `upperIt` method of `io.github.wanggit.antrpc.demo.api.RateLimitService` class was tagged by `@RpcMethod(rateLimitEnable = true, limit = 10, durationInSeconds = 2)`, It means only call 10 times in 2 seconds.

# Service Provider
Create a maven project `rate_limit_provider` and import `rate_limit_api`.

The `pom.xml`
```xml
<properties>
	<java.version>1.8</java.version>
</properties>

<dependencies>
	<dependency>
		<groupId>io.github.wanggit.antrpc.demo</groupId>
		<artifactId>rate_limit_api</artifactId>
		<version>1.0-SNAPSHOT</version>
	</dependency>

	<dependency>
		<groupId>io.github.wanggit</groupId>
		<artifactId>antrpc-spring-boot-starter</artifactId>
		<version>2.0.1.SNAPSHOT</version>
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
Implements the `io.github.wanggit.antrpc.demo.api.RateLimitService` interface.
```java
package io.github.wanggit.antrpc.demo.rate_limit_provider.service;

import io.github.wanggit.antrpc.commons.annotations.RpcMethod;
import io.github.wanggit.antrpc.commons.annotations.RpcService;
import io.github.wanggit.antrpc.demo.api.RateLimitService;

@RpcService
public class RateLimitServiceImpl implements RateLimitService {
    @Override
    public String upperIt(String s) {
        return null == s ? "" : s.toUpperCase();
    }

    @RpcMethod(rateLimitEnable = true, limit = 10, durationInSeconds = 2)
    @Override
    public String lowerIt(String s) {
        return null == s ? "" : s.toLowerCase();
    }

    @RpcMethod
    @Override
    public String trim(String s) {
        return null == s ? "" : s.trim();
    }
}

```
The `lowerIt` method of the `io.github.wanggit.antrpc.demo.rate_limit_provider.service.RateLimitServiceImpl` class was tagged by `@RpcMethod(rateLimitEnable = true, limit = 10, durationInSeconds = 2)`, It means the method only call 10 times in 2 seconds.

The `application.properties`.
```properties
spring.application.name=rate_limit_provider
antrpc.port=6060
antrpc.zk-servers=localhost:2181
```

# Service Consumer
Create a maven project `rate_limit_consumer` and import `rate_limit_api`.

The `pom.xml`.
```xml
<properties>
	<java.version>1.8</java.version>
</properties>

<dependencies>

	<dependency>
		<groupId>io.github.wanggit.antrpc.demo</groupId>
		<artifactId>rate_limit_api</artifactId>
		<version>1.0-SNAPSHOT</version>
	</dependency>

	<dependency>
		<groupId>io.github.wanggit</groupId>
		<artifactId>antrpc-spring-boot-starter</artifactId>
		<version>2.0.1.SNAPSHOT</version>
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
Create a spring controller and reference the `io.github.wanggit.antrpc.demo.api.RateLimitService` interface.
```java
package io.github.wanggit.antrpc.demo.rate_limit_consumer.web;

import io.github.wanggit.antrpc.commons.annotations.RpcAutowired;
import io.github.wanggit.antrpc.demo.api.RateLimitService;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("rate_limit")
public class RateLimitController {

    @RpcAutowired
    private RateLimitService rateLimitService;

    @GetMapping("upper")
    public String upper(@RequestParam String content){
        return rateLimitService.upperIt(content);
    }

    @GetMapping("lower")
    public String lower(@RequestParam String content){
        return rateLimitService.lowerIt(content);
    }

    @GetMapping("trim")
    public String trim(@RequestParam String content){
        return rateLimitService.trim(content);
    }

}

```
The `application.properties`.
```properties
server.port=8082
spring.application.name=rate_limit_consumer
antrpc.port=6061
antrpc.zk-servers=localhost:2181
```

# Test
## Test Upper Method
```bash
for x in {1..200}
do
curl http://localhost:8082/rate_limit/upper?content=antrpc
done
```
The result is only 10 request successed in 2 seconds. The `upper` method of the `io.github.wanggit.antrpc.demo.api.RateLimitService` tagged by `@RpcMethod(rateLimitEnable = true, limit = 10, durationInSeconds = 2)`, So it is worked.

## Test Lower Method
```bash
for x in {1..200}
do
curl http://localhost:8082/rate_limit/lower?content=ANTRPC
done
```
The result is only 10 requests successed in 2 seconds. The `lower` method of the `io.github.wanggit.antrpc.demo.rate_limit_provider.service.RateLimitServiceImpl` tagged by `@RpcMethod(rateLimitEnable = true, limit = 10, durationInSeconds = 2)`, So it is worked.
**It not work on 2.0.0.RELEASE, 2.0.1.RELEASE will come soon.**

## Test Trim Method
```bash
for x in {1..200}
do
curl http://localhost:8082/rate_limit/trim?content=%20%20ant%20rpc%20%20
done
```
It all successed.