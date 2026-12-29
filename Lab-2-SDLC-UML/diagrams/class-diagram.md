
# Class Diagram: To-Do List Application

```mermaid
classDiagram
    class Task {
        +int id
        +string description
        +bool isCompleted
        +markComplete()
    }

    class User {
        +int id
        +string name
        +string email
        +addTask()
        +removeTask()
    }

    User "1" --> "*" Task : manages
```
