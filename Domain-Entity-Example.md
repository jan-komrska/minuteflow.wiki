## Description

In this example we will implement the following workflow  
(the whole source code is in *test-application* package *org.minuteflow.tstapp.multi*):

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

### Operations

Then we will create interface *OrderManager*, which will contain methods for *Order* entity:
- constructor *createOrder*  
- method *startOrder*
- method *finishOrder*
- method *orderPaymentDone*
- method *orderPackagingDone*

All instance methods should specify a reference to the current *order* (similar to java *this* reference).  
This reference should be annotated using *@EntityRef* and it should be wrapped inside *Source*.

Additionally all interface methods should have default behavior  
(so the implementation can override only one specific method).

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
2. register *OrderManager* with a reference to static state used by constructor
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

### States

Then we will define states as spring beans with mapping to the *order* entity:

```
    @Bean
    public State orderStateConstructor() {
        return new BaseState();
    }

    @Bean
    public State orderStateOpen() {
        return new BasePropertyState().withStateNameProperty("states");
    }

    @Bean
    public State orderStateDone() {
        return new BasePropertyState().withStateNameProperty("states");
    }
    ...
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
    ...
```

### Usage

Now the client can use the new workflow:

```
    @Autowired
    private OrderManager orderManager;

    @Autowired
    private StateManager stateManager;

    @Autowired
    @Qualifier("orderStateOpen")
    private State orderStateOpen;

    public void orderManagerExample() {
        OrderEntity orderEntity = new OrderEntity();
        orderEntity.setId(2L);
        orderEntity.setName("Order lunch");
        stateManager.setStates(orderEntity, Set.of(orderStateOpen));
        //
        orderManager.startOrder(orderEntity);
        orderManager.orderPaymentDone(orderEntity);
        orderManager.orderPackagingDone(orderEntity);
    }
```

### Sources

For more details please check sources:
- [OrderEntity.java](https://github.com/jan-komrska/minuteflow/blob/master/test-application/src/main/java/org/minuteflow/tstapp/multi/OrderEntity.java)
- [OrderManager.java](https://github.com/jan-komrska/minuteflow/blob/master/test-application/src/main/java/org/minuteflow/tstapp/multi/OrderManager.java)
- [OrderFlowConfiguration.java](https://github.com/jan-komrska/minuteflow/blob/master/test-application/src/main/java/org/minuteflow/tstapp/multi/OrderFlowConfiguration.java)

