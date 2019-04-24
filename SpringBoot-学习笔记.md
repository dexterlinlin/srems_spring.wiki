# Eureka Server
Eureka Server默认也会注册自己为Eureka Client，要在yml里禁用掉
```Yaml
spring:
   profiles: peer1
server:
   port: 8761
eureka:
   instance:
      hostname: peer1
   client:
      serviceUrl:
         defaultZone: http://peer2:8762/eureka/
      register-with-eureka: false
      fetch-registry: false
```