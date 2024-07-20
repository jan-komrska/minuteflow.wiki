## Description

In this example we will implement the following workflow  
(the whole source code is in *test-application* package *org.minuteflow.tstapp.multi*):

![UML diagram of domain entity lifecycle](images/domain-entity-example.png)

### Entity

First we will define *Order* entity and its repository *OrderEntityRepository*:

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

and we will create also its provisioning *SQL* for *FlyWay*:
```
CREATE TABLE tstapp_order (
    id        INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
    name      VARCHAR(100) NOT NULL,
    states    VARCHAR(5000)
);
```

### Operations

Then we will create interface *OrderManager*, which will contain business operations.

*OrderManager* will contain:
- constructor *createOrder*  
- method *startOrder*
- method *finishOrder*
- method *orderPaymentDone*
- method *orderPackagingDone*

All instance methods contains reference to current order (similar to java *this* reference).  
The *order *reference is annotated using *@EntityRef* and it is wrapped inside *Source*.

All methods have default behavior as throwing *UnsupportedOperationException*  
(so the subclass can choose, which method it will implement).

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
2. register *OrderManager*
3. register *OrderEntity* and bind it to all order states

```
@Slf4j
@Configuration
@Import(MinuteFlowConfiguration.class)
@MinuteServiceRef(OrderManager.class)
@MinuteEntityRef(entityClass = OrderEntity.class, statePattern = { "orderState*", "orderManager*" })
public class OrderFlowConfiguration {
```

### States

Then we will define states as spring beans with mapping to the *order* entity:

```
    @Bean
    public State orderStatePaymentDone() {
        return new BasePropertyState().withStateNameProperty("states");
    }

    @Bean
    public State orderStatePackagingDone() {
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
    @ControllerRef(type = ControllerRefType.AND, value = { "orderStatePaymentDone", "orderStatePackagingDone" })
    @Bean
    public OrderManager orderManagerStatePaPDone(@Autowired StateManager stateManager) {
        return new OrderManager() {
            @Override
            @ActionRef
            public void finishOrder(OrderEntity order) {
                log.info("finishOrder: " + order);
                stateManager.updateState(order, //
                        new State[] { orderStatePaymentDone(), orderStatePackagingDone() }, //
                        new State[] { orderStateDone() } //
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

