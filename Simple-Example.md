## Description

In this example we will implement the following simple workflow  
(the whole source code is in *test-application* package *org.minuteflow.tstapp.mapped*):

![UML diagram of simple workflow](images/simple-example.png)

### Entity

First we will define *Task* entity:

```
public enum TaskEntityState {
    OPEN, IN_PROGRESS, DONE
}

@Getter
@Setter
@NoArgsConstructor
@ToString
public class TaskEntity {
    private Long id;
    private String name;
    private TaskEntityState state;
}
```

### Operations

Then we will create interface *TaskManager*, which will contain business operations.
For each method we will:  
1. annotate *task* using *@EntityRef*
2. specify default behavior as throwing *UnsupportedOperationException*  
   (so the subclass can choose, which method it will implement)

```
public interface TaskManager {
    public default void startTask(@EntityRef TaskEntity task) {
        throw new UnsupportedOperationException();
    }

    public default void finishTask(@EntityRef TaskEntity task) {
        throw new UnsupportedOperationException();
    }
}
```

On top of this interface, we will also create a special *proxy*, which will be used by the client to invoke the workflow.  
*Proxy* will be annotated using *@Primary*, so it will be automatically used in autowiring.


```
    @Primary
    @Bean
    public DispatchProxyFactory<TaskManager> taskManager() {
        return new DispatchProxyFactory<TaskManager>(TaskManager.class, dispatcher);
    }
```

### States

Now we will define states as spring beans and mapping of the states to the *task* entity
(the mapping will be implemented by *StateAccessor*):

```
    @Bean
    public State taskStateOpen() {
        return new BaseState();
    }

    @Bean
    public State taskStateInProgress() {
        return new BaseState();
    }

    @Bean
    public State taskStateDone() {
        return new BaseState();
    }

    @Bean
    public StateAccessor taskStateAccessor() {
        var stateMap = new DualHashBidiMap<TaskEntityState, State>();
        stateMap.put(TaskEntityState.OPEN, taskStateOpen());
        stateMap.put(TaskEntityState.IN_PROGRESS, taskStateInProgress());
        stateMap.put(TaskEntityState.DONE, taskStateDone());
        //
        var accessor = new MappedStateAccessor<TaskEntity, TaskEntityState>(TaskEntity.class, TaskEntityState.class);
        accessor.setStateMap(stateMap);
        accessor.setStateGetter(TaskEntity::getState);
        accessor.setStateSetter(TaskEntity::setState);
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
    public TaskManager taskManagerStateOpen() {
        return new TaskManager() {
            @Override
            @ActionRef
            public void startTask(TaskEntity task) {
                log.info("startTask: " + task);
                stateManager.updateState(task, taskStateOpen(), taskStateInProgress());
                log.info("  - updated: " + task);
            }
        };
    }

    @Bean
    public Controller taskControllerStateOpen() {
        return new BaseController(taskStateOpen(), taskManagerStateOpen());
    }
```

### Usage

Now the client can to use the new workflow:

```
    @Autowired
    private TaskManager taskManager;

    public void taskManagerExample() {
        TaskEntity taskEntity = new TaskEntity();
        taskEntity.setId(1l);
        taskEntity.setName("Prepare project");
        taskEntity.setState(TaskEntityState.OPEN);
        //
        taskManager.startTask(taskEntity);
        taskManager.finishTask(taskEntity);
    }
```
