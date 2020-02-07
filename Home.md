# What is AntRpc?
AntRpc is a Java RPC framework. It depend on Spring framework. 
## Feature list
1. Services can be configured directly to each other in the development environment, simplifying the development and debugging process.
2. Unified calling link labeling can clearly view the whole calling link of the request, facilitating troubleshooting.
3. Report logs to Kafka, Optional whether to include parameters.
4. Global circuit breaker, Circuit breaker for specified interface.
5. Interface call rate limited.
6. Return default result when interface raised exception.
7. Data encryption and decryption during data transmission.
8. Specify the IP address exposed by the service to simplify the configuration of multi-network card.

# Architecture diagram
![](https://raw.githubusercontent.com/wanggit/antrpc/master/docs/images/整体架构设计图_en.jpg)
1. Service provider submit service list to Zookeeper.
2. Service consumer subscribe service list from Zookeeper.
3. Zookeeper notifies service consumer the changed of the Zookeeper node.
4. Service consumer save the service list to local storage.
5. Service consumer call service provider.
6. Service consumer publish the call logs to Kafka.
7. Log analyzer subscribes logs from Kafka.

## Service Consumer
![](https://raw.githubusercontent.com/wanggit/antrpc/master/docs/images/服务消费者_en.jpg)
1. Business code call remote interface.
2. Cglib create an dynamic proxy class and cache it, avoid repeat create.
3. Check rate limit was enabled? Check the call times If enabled.
4. Check circuit breaker was enabled? Check the circuit breaker status.
5. Service register and Zookeeper node listener and Zookeeper node state keeper ensure that the service provider state is not expired. And save the service provider list for local stroage.
6. The load balancer choose a service provider from local stroage.
7. Serialize the parameters data into binary data.
8. If encrypt was enabled? Then encrypt the binary data.
9. If the data length great than 1024 bytes, compress it with bzip2 algorithm.
10. Encode the data into protocol.
11. Fetch a netty connection from connection pool.
12. Publish the call logs to Kafka.

## Service Provider
![](https://raw.githubusercontent.com/wanggit/antrpc/master/docs/images/服务提供者_en.jpg)
1. Netty receive the data from Service Consumer.
2. Decode the data from protocol.
3. If the data was compressed, then uncompress it.
4. If the data was encrypted, the decrypt it.
5. Unserialize it.
6. Finder the business bean from Spring container, and invoker it.
7. Service register and Zookeeper node listener and Zookeeper node state keeper ensure that the service provider state is not expired. And save the service provider list for local stroage.

## Call Flows
![](https://raw.githubusercontent.com/wanggit/antrpc/master/docs/images/调用流程图_en.jpg)
