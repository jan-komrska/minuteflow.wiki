## MinuteFlow

*MinuteFlow* is a small *spring-boot* library, which allows to easily implement the workflow.

*MinuteFlow* have two unique features, which make it a good choice
for implementation of the embedded workflow in micro-services:
1. the workflow is executed on top of the application entities
2. the workflow is composed of the application services
3. the workflow can use calculated states  
   (the calculated state is a special state, which is applied based on some condition)

*MinuteFlow* is using:
1. Java 17
2. Spring-Boot 3.0.13

## Tutorial

Please check following examples:
1. [simple flow with enum state](Simple-Example)
2. [flow with parallel states](Parallel-States-Example)
