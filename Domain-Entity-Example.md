## Description

The following example explains, how to create *domain entity* with *lifecycle workflow*.

The *domain entities* are usually objects in the hearth of micro-services and the micro-service  
should manage both *domain entity* and its *lifecycle workflow*. The following example shows,  
how to create and manage a such entity with *spring-boot* and *[minuteflow](https://github.com/jan-komrska/minuteflow)* library.

## Example

Let's have simple *Order* entity with *id*, *name* and the following lifecycle (see activity diagram below).

As you can see some activities should be triggered by the client (for example *startOrder*), but other activities  
should be triggered automatically, when the workflow reaches the proper state (for example *finishOrder*).

Additionally *order* can also have multiple parallel *states* at the same time  
(for example *PACKAKING_REQUESTED* and *PAYMENT_REQUESTED*).

![UML diagram of domain entity lifecycle](images/domain-entity-example.png)

### Entity

First we will create *Order* entity and its repository *OrderEntityRepository*:

```
@Getter
@Setter
@NoArgsConstructor
@ToString
@Entity
@Table(name = "tstapp_order")
public class OrderEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Convert(converter = SetToStringConverter.class)
    private Set<String> states;
}

public interface OrderEntityRepository extends JpaRepository<OrderEntity, Long> {
}
```

with following provisioning *SQL*:
```
CREATE TABLE tstapp_order (
    id        INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
    name      VARCHAR(100) NOT NULL,
    states    VARCHAR(5000)
);
```

### Declaration Of Methods

Then we will create interface *OrderManager*, which will contain methods for *Order* entity:
- constructor *createOrder*  
- method *startOrder*
- method *finishOrder*
- method *orderPaymentDone*
- method *orderPackagingDone*

All instance methods should specify a reference to the current *order* (similar to java *this* reference),  
which is annotated using *@EntityRef* and which is wrapped inside *Source*.

Additionally all interface methods should have default behavior  
(so the implementation class can decide, which methods it will implement).

```
public interface OrderManager {
    public default Long createOrder(String name) {
        throw new UnsupportedOperationException();
    }

    public default void startOrder(@EntityRef Source<OrderEntity> order) {
        throw new UnsupportedOperationException();
    }

    public default void finishOrder(@EntityRef Source<OrderEntity> order) {
        throw new UnsupportedOperationException();
    }

    public default void orderPaymentDone(@EntityRef Source<OrderEntity> order) {
        throw new UnsupportedOperationException();
    }

    public default void orderPackagingDone(@EntityRef Source<OrderEntity> order) {
        throw new UnsupportedOperationException();
    }
}
```

### Configuration

Now we can implement *OrderConfiguration* with states and high-level business logic.  
*OrderConfiguration* will be spring-boot *@Configuration* with following annotations:
1. import *MinuteFlowConfiguration*
2. register *OrderManager* with a reference to a static state used by the constructor
3. register *OrderEntity* with *OrderEntityRepository* and bind it to all order states

```
@Slf4j
@Configuration
@Import(MinuteFlowConfiguration.class)
@MinuteServiceRef(serviceClass = OrderManager.class, staticState = "orderStateConstructor")
@MinuteEntityRef(entityClass = OrderEntity.class, statePattern = { "orderState*", "orderManager*" }, //
        repositoryClass = OrderEntityRepository.class, defaultFindMethod = "findById")
public class OrderFlowConfiguration {
```

### Constructor

We will start with implementation of the constructor *createOrder*.

First we will create static state *orderStateCostructor* and service *orderManagerStateConstructor*.  
The state and the service will be bound together using *controller*.

The service will implement *createOrder* method and in the method it will create a new *order*  
using *orderEntityRepository* and it will return its *id* to the client.

```
    @Bean
    public State orderStateConstructor() {
        return new BaseState();
    }

    @ControllerRef("orderStateConstructor")
    @Bean
    public OrderManager orderManagerStateConstructor( //
            @Autowired OrderEntityRepository orderEntityRepository, @Autowired StateManager stateManager) {
        return new OrderManager() {
            @Override
            @ActionRef
            public Long createOrder(String name) {
                OrderEntity orderEntity = new OrderEntity();
                orderEntity.setName(name);
                stateManager.setStates(orderEntity, orderStateOpen());
                //
                orderEntity = orderEntityRepository.save(orderEntity);
                return orderEntity.getId();
            }
        };
    }
```

As you can see the client will have no direct access to *order*.  
Instead of it the client will use *id* to invoke instance methods (*encapsulation*).

```
    public void orderManagerExample() {
        Long id = orderManager.createOrder("Order lunch");
        orderManager.startOrder(Source.withParameters(id));
        ...
    }
```

### Lifecycle States

Then we will define states as spring beans with mapping to the *order* entity (see activity diagram in the beginning):

```
    @Bean
    public State orderStateOpen() {
        return new BasePropertyState().withStateNameProperty("states");
    }

    @Bean
    public State orderStateDone() {
        return new BasePropertyState().withStateNameProperty("states");
    }

    @Bean
    public State orderStatePaymentRequested() {
        return new BasePropertyState().withStateNameProperty("states");
    }

    @Bean
    public State orderStatePaymentDone() {
        return new BasePropertyState().withStateNameProperty("states");
    }

    @Bean
    public State orderStatePackagingRequested() {
        return new BasePropertyState().withStateNameProperty("states");
    }

    @Bean
    public State orderStatePackagingDone() {
        return new BasePropertyState().withStateNameProperty("states");
    }
```

### Implementation Of The First Activity

Now we can start with implementation of the first activity *startOrder*.

We will create service *orderManagerStateOpen* and we will bind it to state *orderStateOpen* using *controller*.  
The service will implement *startOrder* method (it should be annotated with *@ActionRef*)  
and in the method we will update the state of the *order* using *stateManager*.

The service *orderManagerStateOpen* is a standard bean and it can use any *spring-boot* functionality  
(dependency injection, asynchronous processing, O/R mapping, etc.):

```
    @ControllerRef("orderStateOpen")
    @Bean
    public OrderManager orderManagerStateOpen(@Autowired StateManager stateManager) {
        return new OrderManager() {
            @Override
            @ActionRef
            public void startOrder(Source<OrderEntity> order) {
                log.info("startOrder: " + order);
                stateManager.updateState(order, //
                        new State[] { orderStateOpen() }, //
                        new State[] { orderStatePaymentRequested(), orderStatePackagingRequested() } //
                );
                log.info("  - updated: " + order);
            }
        };
    }
```

As was mentioned earlier the client will invoke *orderManager.startOrder* only with *id*. Upon receiving the request  
the framework will obtain *order* from *orderEntityRepository* and it will put loaded *order* into *source*.  
Then the framework will check the state of *order* (which is *orderStateOpen*) and it will forward the request  
to the service, which is bound to this state (which is *orderManagerStateOpen*).

```
    public void orderManagerExample() {
        Long id = orderManager.createOrder("Order lunch");
        orderManager.startOrder(Source.withParameters(id));
        ...
    }
```

### Self Invocation

The activities in the workflow can classified into two categories:
1. activities triggered by the client (for example *startOrder*)
2. activities triggered automatically, when the workflow reaches the proper state (for example *finishOrder*)

In out case the second type of activities is triggered from workflow using self invocation.  
In order to invoke its own activity, the workflow will use the same API as client  
(it should autowire *orderManager* and invoke its method *finishOrder*).

In the example below you can see two activities with self invocation: *orderPaymentDone* and *orderPackagingDone*.

```
    @ControllerRef("orderStatePaymentRequested")
    @Bean
    public OrderManager orderManagerStatePaymentRequested() {
        return new OrderManager() {
            @Autowired
            private OrderManager orderManager;

            @Autowired
            private StateManager stateManager;

            @Override
            @ActionRef
            public void orderPaymentDone(Source<OrderEntity> order) {
                log.info("orderPaymentDone: " + order);
                stateManager.updateState(order, orderStatePaymentRequested(), orderStatePaymentDone());
                log.info("  - updated: " + order);
                //
                orderManager.finishOrder(order);
            }
        };
    }

    @ControllerRef("orderStatePackagingRequested")
    @Bean
    public OrderManager orderManagerStatePackagingRequested() {
        return new OrderManager() {
            @Autowired
            private OrderManager orderManager;

            @Autowired
            private StateManager stateManager;

            @Override
            @ActionRef
            public void orderPackagingDone(Source<OrderEntity> order) {
                log.info("orderPackagingDone: " + order);
                stateManager.updateState(order, orderStatePackagingRequested(), orderStatePackagingDone());
                log.info("  - updated: " + order);
                //
                orderManager.finishOrder(order);
            }
        };
    }
```

### Behavior

For each state we will implement behavior (as was specified in the diagram).

The behavior will be specified by the workflow service:
1. business methods will be annotated using *@ActionRef*
2. the service will use *stateManager* to update the state of the *order*
3. the *service* will be bound to specified states by the *controller*

The workflow service is a standard service and it can use any *spring-boot* functionality  
(dependency injection, asynchronous processing, O/R mapping, etc.):

```
    @ControllerRef("orderStateOpen")
    @Bean
    public OrderManager orderManagerStateOpen(@Autowired StateManager stateManager) {
        return new OrderManager() {
            @Override
            @ActionRef
            public void startOrder(Source<OrderEntity> order) {
                log.info("startOrder: " + order);
                stateManager.updateState(order, //
                        new State[] { orderStateOpen() }, //
                        new State[] { orderStatePaymentRequested(), orderStatePackagingRequested() } //
                );
                log.info("  - updated: " + order);
            }
        };
    }

    @ControllerRef("orderStatePaymentRequested")
    @Bean
    public OrderManager orderManagerStatePaymentRequested() {
        return new OrderManager() {
            @Autowired
            private OrderManager orderManager;

            @Autowired
            private StateManager stateManager;

            @Override
            @ActionRef
            public void orderPaymentDone(Source<OrderEntity> order) {
                log.info("orderPaymentDone: " + order);
                stateManager.updateState(order, orderStatePaymentRequested(), orderStatePaymentDone());
                log.info("  - updated: " + order);
                //
                orderManager.finishOrder(order);
            }
        };
    }

    @ControllerRef("orderStatePackagingRequested")
    @Bean
    public OrderManager orderManagerStatePackagingRequested() {
        return new OrderManager() {
            @Autowired
            private OrderManager orderManager;

            @Autowired
            private StateManager stateManager;

            @Override
            @ActionRef
            public void orderPackagingDone(Source<OrderEntity> order) {
                log.info("orderPackagingDone: " + order);
                stateManager.updateState(order, orderStatePackagingRequested(), orderStatePackagingDone());
                log.info("  - updated: " + order);
                //
                orderManager.finishOrder(order);
            }
        };
    }

    @ControllerRef(type = ControllerRefType.AND, value = { "orderStatePaymentDone", "orderStatePackagingDone" })
    @Bean
    public OrderManager orderManagerStatePaPDone(@Autowired StateManager stateManager) {
        return new OrderManager() {
            @Override
            @ActionRef
            public void finishOrder(Source<OrderEntity> order) {
                log.info("finishOrder: " + order);
                stateManager.updateState(order, //
                        new State[] { orderStatePaymentDone(), orderStatePackagingDone() }, //
                        new State[] { orderStateDone() } //
                );
                log.info("  - updated: " + order);
            }
        };
    }

    @ControllerRef(type = ControllerRefType.NAND, value = { "orderStatePaymentDone", "orderStatePackagingDone" })
    @Bean
    public OrderManager orderManagerStatePaPNotDone() {
        return new OrderManager() {
            @Override
            @ActionRef
            public void finishOrder(Source<OrderEntity> order) {
                // DO NOTHING
            }
        };
    }
```

### Usage

Now the client can use the new workflow:

```
    @Autowired
    private OrderManager orderManager;

    public void orderManagerExample() {
        Long id = orderManager.createOrder("Order lunch");
        orderManager.startOrder(Source.withParameters(id));
        orderManager.orderPaymentDone(Source.withParameters(id));
        orderManager.orderPackagingDone(Source.withParameters(id));
    }
```

### Sources

For more details please check sources:
- [OrderEntity.java](https://github.com/jan-komrska/minuteflow/blob/master/test-application/src/main/java/org/minuteflow/tstapp/multi/OrderEntity.java)
- [OrderEntityRepository.java](https://github.com/jan-komrska/minuteflow/blob/master/test-application/src/main/java/org/minuteflow/tstapp/multi/OrderEntityRepository.java)
- [OrderManager.java](https://github.com/jan-komrska/minuteflow/blob/master/test-application/src/main/java/org/minuteflow/tstapp/multi/OrderManager.java)
- [OrderFlowConfiguration.java](https://github.com/jan-komrska/minuteflow/blob/master/test-application/src/main/java/org/minuteflow/tstapp/multi/OrderFlowConfiguration.java)
