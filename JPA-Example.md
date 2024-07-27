## Description

In this example we will show, how we can implement *File* domain entities  
and separate them from the rest of the application using *JPA* encapsulation.

The whole source code is in *test-application* package *org.minuteflow.tstapp.jpa*.

### Domain Model

Let’s have following domain entities:

![UML diagram of domain entities](images/jpa-encapsulation-example.png)

### Entity

First we will define *File* entity and repository:

```
public enum FileEntityType {
    PDF, HTML
}

@Getter
@Setter
@NoArgsConstructor
@ToString
@Entity
@Table(name = "tstapp_file")
public class FileEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Enumerated(EnumType.STRING)
    private FileEntityType type;
}

public interface FileEntityRepository extends JpaRepository<FileEntity, Long> {
    public FileEntity findByName(String name);
}
```

with following provisioning *SQL*:
```
CREATE TABLE tstapp_file (
    id        INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
    name      VARCHAR(100) NOT NULL UNIQUE,
    type      VARCHAR(50) NOT NULL
);
```

### Operations

Then we will create interface *FileManager*, which will contain:
- constructor *create*
- destructor *delete*
- method *print*.

All methods should specify a reference to the current *File* entity (similar to java *this* reference),  
which is annotated using *@EntityRef* and wrapped inside *Source*.

Additionally all methods should have default behavior  
(so the implementation class can decide, which methods it will implement).

```
public interface FileManager {
    public default NullSource<FileEntity> create(String name, FileEntityType type) {
        throw new UnsupportedOperationException();
    }

    public default void print(@EntityRef Source<FileEntity> file) {
        throw new UnsupportedOperationException();
    }

    public default void delete(@EntityRef Source<FileEntity> file) {
        throw new UnsupportedOperationException();
    }
}
```

### Configuration

Now we can implement *FileConfiguration* with domain classes and high-level business logic.  
*FileConfiguration* will be spring-boot *@Configuration* with following annotations:
1. import *MinuteFlowConfiguration*
2. register *FileManager* with a reference to a static state used by the constructor
3. register *FileEntity* and bind it to all file classes (states)

```
@Slf4j
@Configuration
@Import(MinuteFlowConfiguration.class)
@MinuteServiceRef(serviceClass = FileManager.class, staticState = "fileStateAny")
@MinuteEntityRef(entityClass = FileEntity.class, statePattern = { "fileState*" }, //
        repositoryClass = FileEntityRepository.class, defaultFindMethod = "findById")
public class FileConfiguration {
```

### Classes

Then we will define states, which will represent domain classes.  
1. one (parent) state for all *File* entities
2. two child states (for PDF files and HTML files) with mapping to the type of *FileEntity*

```
    @Bean
    public State fileStateAny() {
        return new BaseState();
    }

    @Bean
    public State fileStatePdf() {
        return new BasePropertyState(fileStateAny()).withProperty("type", FileEntityType.PDF);
    }

    @Bean
    public State fileStateHtml() {
        return new BasePropertyState(fileStateAny()).withProperty("type", FileEntityType.HTML);
    }
```

### Constructor And Destructor

Now we can implement *File* constructor and destructor.

First will create service *fileManagerStateAny* and we will bind it to state *fileStateAny*.  
The service will implement *create* method (it should be annotated with *@ActionRef*).  
*Create* method will create new *file* entity and then it should return its *name* wrapped in *NullSource*.

The service will also implement *delete* method (it should be also annotated with *@ActionRef*).  
*Delete* method will mark the existing *file* entity for deletion.


```
    @ControllerRef("fileStateAny")
    @Bean
    public FileManager fileManagerStateAny() {
        return new FileManager() {
            @Autowired
            private FileEntityRepository fileEntityRepository;

            @ActionRef
            @Override
            public NullSource<FileEntity> create(String name, FileEntityType type) {
                FileEntity fileEntity = new FileEntity();
                fileEntity.setName(name);
                fileEntity.setType(type);
                //
                fileEntity = fileEntityRepository.save(fileEntity);
                log.info("created file: " + fileEntity);
                return Source.withNameAndParameters("findByName", fileEntity.getName());
            }

            @ActionRef
            @Override
            public void delete(Source<FileEntity> fileEntity) {
                fileEntity.markForDelete();
                log.info("deleted file: " + fileEntity);
            }
        };
    }
```

As you can see the client will have no direct access to *file* entity.  
Instead of it the client will use the reference (*file.name* wrapped in *NullSource*)  
in order to invoke instance methods (*encapsulation*).

```
    public void fileManagerExample() {
        NullSource<FileEntity> pdfBook = fileManager.create("book.pdf", FileEntityType.PDF);
        fileManager.print(pdfBook);
        ...
    }
```


### Implementation Of Methods

Then we can implement *print* method for each subclass (state).

We will create services *fileManagerStatePdf/Html* and we will bind them to states *fileStatePdf/Html*.  
Services will implement *print* method (it should be annotated with *@ActionRef*).

Both services are standard beans and they can use any *spring-boot* functionality  
(dependency injection, asynchronous processing, O/R mapping, etc.):


```
    @ControllerRef("fileStatePdf")
    @Bean
    public FileManager fileManagerStatePdf() {
        return new FileManager() {
            @ActionRef
            @Override
            public void print(Source<FileEntity> fileEntity) {
                log.info("printing PDF file: " + fileEntity);
            }
        };
    }

    @ControllerRef("fileStateHtml")
    @Bean
    public FileManager fileManagerStateHtml() {
        return new FileManager() {
            @ActionRef
            @Override
            public void print(Source<FileEntity> fileEntity) {
                log.info("printing HTML file: " + fileEntity);
            }
        };
    }
```

### Usage

Finally we have implemented *File* domain entities with all methods  
and now the client can create new *file* entity and invoke its methods:

```
    @Autowired
    private FileManager fileManager;

    public void fileManagerExample() {
        NullSource<FileEntity> pdfBook = fileManager.create("book.pdf", FileEntityType.PDF);
        fileManager.print(pdfBook);
        fileManager.delete(pdfBook);
        //
        NullSource<FileEntity> htmlPage = fileManager.create("page.html", FileEntityType.HTML);
        fileManager.print(htmlPage);
        fileManager.delete(htmlPage);
    }
```

### Sources

For more details please check sources:
- [FileEntity.java](https://github.com/jan-komrska/minuteflow/blob/master/test-application/src/main/java/org/minuteflow/tstapp/jpa/FileEntity.java)
- [FileEntityType.java](https://github.com/jan-komrska/minuteflow/blob/master/test-application/src/main/java/org/minuteflow/tstapp/jpa/FileEntityType.java)
- [FileEntityRepository.java](https://github.com/jan-komrska/minuteflow/blob/master/test-application/src/main/java/org/minuteflow/tstapp/jpa/FileEntityRepository.java)
- [FileManager.java](https://github.com/jan-komrska/minuteflow/blob/master/test-application/src/main/java/org/minuteflow/tstapp/jpa/FileManager.java)
- [FileConfiguration.java](https://github.com/jan-komrska/minuteflow/blob/master/test-application/src/main/java/org/minuteflow/tstapp/jpa/FileConfiguration.java)
