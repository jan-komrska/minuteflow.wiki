## MinuteFlow

*MinuteFlow* is a small *spring-boot* library, which is using domain-driven design in order to implement  
the business logic (or the business workflow) on top of the domain entities.

*MinuteFlow* add object-oriented features to *spring-boot* (see [OOP example](OOP-Example)):
- inheritance
- polymorphism

*MinuteFlow* has two unique features, which make it a good choice for implementation  
of the embedded workflow in micro-services (see [simple flow](Simple-Example)):
1. the workflow is executed on top of the domain entities
2. the workflow is composed of the domain services

*MinuteFlow* is using:
1. Java 17
2. Spring-Boot 3.0.13

For more info please check project [wiki](https://github.com/jan-komrska/minuteflow/wiki)
or three examples in *test-application* module in the repository.

## Tutorial

Please check following examples:
1. [object-oriented features](OOP-Example)
2. [simple flow with enum state](Simple-Example)
3. [flow with parallel states](Parallel-States-Example)

## Installation

*MinuteFlow* packages are stored in [maven central repository](https://repo1.maven.org/maven2/org/minuteflow/minuteflow-core/).  
For the latest version please use following dependency:

```
<dependency>
  <groupId>org.minuteflow</groupId>
  <artifactId>minuteflow-core</artifactId>
  <version>0.3.8</version>
</dependency>
```
