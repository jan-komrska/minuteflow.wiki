## Description

In this example we will implement the following workflow  
(the whole source code is in *test-application* package *org.minuteflow.tstapp.json*):

![UML diagram of the workflow](images/parallel-states-example.png)

### Entity

First we will define *Order* entity:

```
@Getter
@Setter
@NoArgsConstructor
@ToString
public class OrderEntity {
    private Long id;
    private String name;
    private String states;
}
```

### Operations

Then we will create interface *OrderManager*, which will contain business operations.
For each method we will:  
1. annotate *order* using *@EntityRef*
2. specify default behavior as throwing *UnsupportedOperationException*  
   (so the subclass can choose, which method it will implement)

```
public interface OrderManager {
    public default void startOrder(@EntityRef OrderEntity order) {
        throw new UnsupportedOperationException();
    }

    public default void finishOrder(@EntityRef OrderEntity order) {
        throw new UnsupportedOperationException();
    }

    public default void orderPaymentDone(@EntityRef OrderEntity order) {
        throw new UnsupportedOperationException();
    }

    public default void orderPackagingDone(@EntityRef OrderEntity order) {
        throw new UnsupportedOperationException();
    }
}
```

On top of this interface, we will also create a special *proxy*, which will be used by the client to invoke the workflow.  
*Proxy* will be annotated using *@Primary*, so it will be automatically used in autowiring.


```
    @Primary
    @Bean
    public DispatchProxyFactory<OrderManager> orderManager() {
        return new DispatchProxyFactory<OrderManager>(OrderManager.class, dispatcher);
    }
```

### States

Now we will define basic states (as was specified in the diagram) and also two calculated states:  
1. the state for the situation, when the *order* can be finished (the packaging and the payment is done)
2. the state for the situation, when the *order* cannot be finished

```
    @Bean
    public State orderStateOpen() {
        return new BaseState();
    }
    ...

    @Bean
    public CalculatedState orderStatePaPDone() {
        return new BaseCalculatedState().applyWhenContainsAll(orderStatePackagingDone(), orderStatePaymentDone());
    }
    ...
```

Then we will define the mapping of the states to the *order* entity  
(the mapping will be implemented by *StateAccessor*):

```
    @Bean
    public StateAccessor orderStateAccessor() {
        var accessor = new JsonStateAccessor<OrderEntity>(OrderEntity.class);
        accessor.setStateGetter(OrderEntity::getStates);
        accessor.setStateSetter(OrderEntity::setStates);
        accessor.setCalculatedStates(orderStatePaPDone(), orderStatePaPNotDone());
        return accessor;
    }
```

### Behavior

For each state we will implement behavior (as was specified in the diagram).

The behavior be specified by the special *service*:
1. business methods will be annotated using *@ActionRef*
2. the service will use *stateManager* to update the state of the *task*
3. the *service* will be bound to the specific state by the *controller*

```
    @Bean
    public OrderManager orderManagerStatePaymentRequested() {
        return new OrderManager() {
            @Autowired
            private OrderManager orderManager;

            @Override
            @ActionRef
            public void orderPaymentDone(OrderEntity order) {
                log.info("orderPaymentDone: " + order);
                stateManager.updateState(order, orderStatePaymentRequested(), orderStatePaymentDone());
                log.info("  - updated: " + order);
                //
                orderManager.finishOrder(order);
            }
        };
    }
    ...

    @Bean
    public Controller orderControllerStatePaymentRequested() {
        return new BaseController(orderStatePaymentRequested(), orderManagerStatePaymentRequested());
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
- [OrderEntity.java](https://github.com/jan-komrska/minuteflow/blob/master/test-application/src/main/java/org/minuteflow/tstapp/json/OrderEntity.java)
- [OrderManager.java](https://github.com/jan-komrska/minuteflow/blob/master/test-application/src/main/java/org/minuteflow/tstapp/json/OrderManager.java)
- [OrderFlowConfiguration.java](https://github.com/jan-komrska/minuteflow/blob/master/test-application/src/main/java/org/minuteflow/tstapp/json/OrderFlowConfiguration.java)

