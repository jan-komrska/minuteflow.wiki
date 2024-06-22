## Description

In this example we will show the support of object-oriented features for domain entities:
- inheritance
- polymorphism

The whole source code is in *test-application* package *org.minuteflow.tstapp.oop*.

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

On top of this interface, we will also create a special *proxy*, which will be used by the client to invoke the workflow.  
*Proxy* will be annotated using *@Primary*, so it will be automatically used in autowiring.


```
    @Primary
    @Bean
    public DispatchProxyFactory<AnimalManager> animalManager() {
        return new DispatchProxyFactory<AnimalManager>(AnimalManager.class, dispatcher);
    }
```

### States

Now we will define a parent state for all mammals, then its substates for dogs and cats  
and finally the mapping of the states to the *animal* entity  
(the mapping will be implemented by *StateAccessor*):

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

    @Bean
    public StateAccessor animalStateAccessor(@Autowired StateCollection stateCollection) {
        return new PropertyStateAccessor<AnimalEntity>(AnimalEntity.class). //
                withManagedStates(stateCollection.getAllStates("animalState*"));
    }
```

### Behavior

For each state (animal type) we will implement desired behavior.

The behavior will be specified by the special *service*:
1. business methods will be annotated using *@ActionRef*
2. the *service* will be bound to the specific state by the *controller*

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

Now the client can use the new workflow:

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
