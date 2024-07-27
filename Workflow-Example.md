## Description

In this example we will show, how to implement the simple *task* workflow  
in *spring-boot* with help of *MinuteFlow* library.

The whole source code is in *test-application* package *org.minuteflow.tstapp.simple*:

### Activity Diagram

Let's have simple *Task* entity with *id* and the following workflow (see activity diagram below).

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

### Configuration

Now we can implement *TaskConfiguration* with states and high-level business logic.  
*TaskConfiguration* will be spring-boot *@Configuration* with following annotations:
1. import *MinuteFlowConfiguration*
2. register *TaskManager*
3. register *TaskEntity* and bind it to all task states

```
@Slf4j
@Configuration
@Import(MinuteFlowConfiguration.class)
@MinuteServiceRef(serviceClass = TaskManager.class)
@MinuteEntityRef(entityClass = TaskEntity.class, statePattern = "taskState*")
public class TaskFlowConfiguration {
```

### States

Then we will define states as spring beans with mapping to the *task* entity:

```
    @Bean
    public State taskStateOpen() {
        return new BasePropertyState().withProperty("state", TaskEntityState.OPEN);
    }

    @Bean
    public State taskStateInProgress() {
        return new BasePropertyState().withProperty("state", TaskEntityState.IN_PROGRESS);
    }
    ...
```

### Behavior

For each state we will implement behavior (as was specified in the diagram).

The behavior will be specified by the workflow service:
1. business methods will be annotated using *@ActionRef*
2. the service will use *stateManager* to update the state of the *task*
3. the *service* will be bound to the specific state by the *controller*

The workflow service is a standard service and it can use any *spring-boot* functionality  
(dependency injection, asynchronous processing, O/R mapping, etc.):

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

Finally the client can use the new workflow:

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
