Table Of Contents

* [Single Responsibility Principle](#single-responsibility-principle)
* [Open/Closed Design Principle](#openclosed-design-principle)
* [Liskov Substitution Principle](#liskov-substitution-principle)
* [Interface Segregation Principle](#interface-segregation-principle)
* [Dependency Inversion Principle](#dependency-inversion-principle)

# **S**ingle Responsibility Principle

* Each class should be responsible for a single part or functionality of the system.

```java
public class Entity {
    public void printTooMuchDetails() {}
    public void calculateEstimate() {}
    public void addEntityToDatabase() {}
}
```
The Entity class has three separate responsibilities: reporting, calculation, and database. This violate the SRP principle. 

A better approach would be to separate the above class into three classes with separate responsibilities.

# **O**pen/Closed Design Principle
# **L**iskov Substitution Principle
# **I**nterface Segregation Principle
# **D**ependency Inversion Principle
