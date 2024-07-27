## Description

In this example we will show, how to implement *Animal* domain model in *spring-boot*  
with help of *MinuteFlow* library. The example presents following object-oriented features:
- inheritance
- polymorphism

The whole source code is in *test-application* package *org.minuteflow.tstapp.oop*.

### Domain Model

Let’s have following domain entities:

![UML diagram of domain entities](images/oop-example.png)

### Entity

First we will define *Animal* entity:

```
public enum AnimalEntityType {
    DOG, CAT
}

@Getter
@Setter
@NoArgsConstructor
@ToString
public class AnimalEntity {
    private Long id;
    private String name;
    private AnimalEntityType type;
}
```

### Operations

Then we will create interface *AnimalManager*, which will contain business operations.
For each method we will:  
1. annotate *animal* using *@EntityRef*
2. specify default behavior as throwing *UnsupportedOperationException*  
   (so the subclass can choose, which method it will implement)

```
public interface AnimalManager {
    public default void move(@EntityRef AnimalEntity animal) {
        throw new UnsupportedOperationException();
    }

    public default void makeSound(@EntityRef AnimalEntity animal) {
        throw new UnsupportedOperationException();
    }
}
```

### Configuration

Now we can implement *AnimalConfiguration* with domain classes and high-level business logic.  
*AnimalConfiguration* will be spring-boot *@Configuration* with following annotations:
1. import *MinuteFlowConfiguration*
2. register *AnimalManager*
3. register *AnimalEntity* and bind it to all animal classes (states)

```
@Slf4j
@Configuration
@Import(MinuteFlowConfiguration.class)
@MinuteServiceRef(serviceClass = AnimalManager.class)
@MinuteEntityRef(entityClass = AnimalEntity.class, statePattern = "animalState*")
public class AnimalConfiguration {
```

### Classes

Then we will define states, which will represent domain classes.  
1. one (abstract) state for all *mammals*.  
2. child states (for dogs and cats) with mapping to *AnimalEntity*.

```
    @Bean
    public State animalStateMammal() {
        return new BaseState();
    }

    @Bean
    public State animalStateDog() {
        return new BasePropertyState(animalStateMammal()).withProperty("type", AnimalEntityType.DOG);
    }
    ...
```

### Behavior

For each domain class (state) we will specify desired behavior in the domain service:  
1. business methods will be annotated using *@ActionRef*
2. the *service* will be bound to the specific state by the *controller*

The domain service is a standard service and it can use any *spring-boot* functionality  
(dependency injection, asynchronous processing, O/R mapping, etc.):

```
    @ControllerRef("animalStateMammal")
    @Bean
    public AnimalManager animalManagerStateMammal() {
        return new AnimalManager() {
            @Override
            @ActionRef
            public void move(AnimalEntity animal) {
                log.info(animal + " is moving.");
            }
        };
    }

    @ControllerRef("animalStateDog")
    @Bean
    public AnimalManager animalManagerStateDog() {
        return new AnimalManager() {
            @Override
            @ActionRef
            public void makeSound(AnimalEntity animal) {
                log.info(animal + " make sound: woof woof.");
            }
        };
    }
    ...
```

### Usage

Finally the client can use new domain entities:

```
    @Autowired
    private AnimalManager animalManager;

    public void animalManagerExample() {
        AnimalEntity dog = new AnimalEntity();
        dog.setId(1l);
        dog.setName("Max");
        dog.setType(AnimalEntityType.DOG);
        //
        AnimalEntity cat = new AnimalEntity();
        cat.setId(2l);
        cat.setName("Molly");
        cat.setType(AnimalEntityType.CAT);
        //
        animalManager.move(dog);
        animalManager.makeSound(dog);
        animalManager.move(cat);
        animalManager.makeSound(cat);
    }
```

### Sources

For more details please check sources:
- [AnimalEntity.java](https://github.com/jan-komrska/minuteflow/blob/master/test-application/src/main/java/org/minuteflow/tstapp/oop/AnimalEntity.java)
- [AnimalEntityType.java](https://github.com/jan-komrska/minuteflow/blob/master/test-application/src/main/java/org/minuteflow/tstapp/oop/AnimalEntityType.java)
- [AnimalManager.java](https://github.com/jan-komrska/minuteflow/blob/master/test-application/src/main/java/org/minuteflow/tstapp/oop/AnimalManager.java)
- [AnimalConfiguration.java](https://github.com/jan-komrska/minuteflow/blob/master/test-application/src/main/java/org/minuteflow/tstapp/oop/AnimalConfiguration.java)
