## Description

In this example we will implement following simple workflow:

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
   (the subclass can choose, which method it will implement)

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
