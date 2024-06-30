## Description

In this example we will implement the following simple workflow  
(the whole source code is in *test-application* package *org.minuteflow.tstapp.mapped*):

![UML diagram of the simple workflow](images/simple-example.png)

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

Now we will define states as spring beans and the mapping of the states to the *task* entity  
(the mapping will be implemented by *StateAccessor*):

```
    @Bean
    public State taskStateOpen() {
        return new BasePropertyState().withProperty("state", TaskEntityState.OPEN);
    }
    ...

    @Bean
    public StateAccessor taskStateAccessor(@Autowired StateCollection stateCollection) {
        return new PropertyStateAccessor<TaskEntity>(TaskEntity.class). //
                withManagedStates(stateCollection.getAllStates("taskState*"));
    }
```

### Behavior

For each state we will implement behavior (as was specified in the diagram).

The behavior be specified by the special *service*:
1. business methods will be annotated using *@ActionRef*
2. the service will use *stateManager* to update the state of the *task*
3. the *service* will be bound to the specific state by the *controller*

```
    @ControllerRef("taskStateOpen")
    @Bean
    public TaskManager taskManagerStateOpen(@Autowired StateManager stateManager) {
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
    ...
```

### Usage

Now the client can use the new workflow:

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

### Sources

For more details please check sources:
- [TaskEntity.java](https://github.com/jan-komrska/minuteflow/blob/master/test-application/src/main/java/org/minuteflow/tstapp/simple/TaskEntity.java)
- [TaskEntityState.java](https://github.com/jan-komrska/minuteflow/blob/master/test-application/src/main/java/org/minuteflow/tstapp/simple/TaskEntityState.java)
- [TaskManager.java](https://github.com/jan-komrska/minuteflow/blob/master/test-application/src/main/java/org/minuteflow/tstapp/simple/TaskManager.java)
- [TaskFlowConfiguration.java](https://github.com/jan-komrska/minuteflow/blob/master/test-application/src/main/java/org/minuteflow/tstapp/simple/TaskFlowConfiguration.java)
