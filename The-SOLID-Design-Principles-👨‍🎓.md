Table Of Contents

* [Single Responsibility Principle](#single-responsibility-principle)
* [Open-Closed Design Principle](#open-closed-design-principle)
* [Liskov Substitution Principle](#liskov-substitution-principle)
* [Interface Segregation Principle](#interface-segregation-principle)
* [Dependency Inversion Principle](#dependency-inversion-principle)

Ref: [Martin, Robert C. (2000). "Design Principles and Design Patterns"](https://web.archive.org/web/20150906155800/http://www.objectmentor.com/resources/articles/Principles_and_Patterns.pdf)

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

# **O**pen-Closed Design Principle

* A module should be open for extension but closed for modification

```java
public class Pizza {
    public double getPrice (Pizza pizza) {
        if (pizza instanceof Vegetarian) {
            return pizza.getPrice() * 0.9;
        if (pizza instanceof meatFeastPizza) {
           return pizza.getPrice() * 0.5;
    }
}
```
If we want to add another subclass, there is need to modify the above class by adding another if statement. This violate the Open-Closed Principle.

A better approach would be to override getPrice() in each subclass that extends Pizza.

# **L**iskov Substitution Principle
# **I**nterface Segregation Principle
# **D**ependency Inversion Principle
