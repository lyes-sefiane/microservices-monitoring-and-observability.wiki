Table Of Contents

* [Exploring the Power of Spring Events](#Exploring-the-Power-of-Spring-Events)
  * [Spring Events vs Direct Method Calls](#Spring-Events-vs-Direct-Method-Calls)
  * [Highlights of Spring Events](#Highlights-of-Spring-Events)
* [Implementing Custom Spring Events](#Implementing-Custom-Spring-Events)

# Exploring the Power of Spring Events

## Spring Events vs Direct Method Calls

Spring events are one of the most used functionalities in the framework but also one of the more useful. It provides a way for different components to communicate and have more flexibility with each other than the traditional method calls.    

### Event System

Leads to **Flexible** and **loosely coupled** architecture design. 

<figure>
    <img src="https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/spring-events.PNG" width="100%">
    <figcaption>
      <a href="https://www.linkedin.com/learning/advanced-spring-application-events?autoplay=false">Ref.:[1]</a>
    </figcaption>
</figure>


#### Benefits 

- The loose coupling architecture design can handle changes because it : 
  - Reduces the dependency between multiple components.  
  - Reduces the risk of unanticipated impact on the other component.   
  - Simplifies testing, maintenance and troubleshooting problems. 
- Provides pub/sub capability, which means subscribers can be added or removed at any time.  
  - Event publishers and event subscribers (listeners) are not tied up and can be used independently of each other.
  - Changes in the publisher or subscribers will not affect each other as both are independent. 
- Allows sending data to other components effectively.
- Allows invoking logic on multiple components at **the same time**

## Highlights of Spring Events

Core components of Spring Events are : Event, Publisher and Listener.

### Event

An Application Event is a simple POJO class that holds data and is exchanges between publisher and listener.

```java
public class CusrtomEvent {
    private String name;
}
```

### Publisher

Constructs event objects and publishes it to anyone who is listening. It uses **ApplicationEventPublisher** and its **publishEvent** method. 

```java
@Autowired
private final ApplicationEventPublisher publisher;

public void placeOrder(Order order) {
   publisher.publishEvent(new CustomEvent());
}
```

### Listener

There are different flavors of implementing listeners to an event. It can be implemented with **annotations** or by implementing **ApplicationListener**.  

```java
public class MyListener implements ApplicationListener<CustomEvent> {

  @EventListener
  public void onEvent(CustomEvent customEvent){}

  @Override
  public void onApplicationEvent(CustomEvent customEvent){}
}
```

Spring does all the heavy lifting for us and registered all listeners, so there is no need for manual registration. 

Spring events are by default synchronous, meaning the publisher thread blocks until all listeners have finish processing the event. 

<figure>
    <img src="https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/spring-synchronous.PNG" width="100%">
    <figcaption>
      <a href="https://www.linkedin.com/learning/advanced-spring-application-events?autoplay=false">Ref.:[1]</a>
    </figcaption>
</figure>  

However, Spring also supports Asynchronous mode, meaning that the event is published in a new thread and release execution of publisher independently from the listener.     

<figure>
    <img src="https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/spring-asynchronous.PNG" width="100%">
    <figcaption>
      <a href="https://www.linkedin.com/learning/advanced-spring-application-events?autoplay=false">Ref.:[1]</a>
    </figcaption>
</figure>   
    
### Transaction Bound Events

_Spring allows us to bind an event listener to a phase of the current transaction. This allows events to be used with more flexibility when the outcome of the current transaction matters to the listener._

<figure>
    <img src="https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/spring-transaction.PNG" width="100%">
    <figcaption>
      <a href="https://www.linkedin.com/learning/advanced-spring-application-events?autoplay=false">Ref.:[1]</a>
    </figcaption>
</figure>

_When we annotate our method with **@TransactionalEventListener**, we get an extended event listener that is aware of the transaction_. [[2]](https://reflectoring.io/spring-boot-application-events-explained/) 


```java
public class MyListener {

  @TransactionalEventListener(phase=TransactionPhase.AFTER_COMPLETION)
  public void onEvent(CustomEvent customEvent) {
     // Will only be invoked when the current transaction completes.
  }

}
```

### Predefined Events

By default, Spring provides several predefined application events that are tied to the life cycle of **Spring Application Context**.
<figure>
    <img src="https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/spring-predefined-events.PNG" width="100%">
    <figcaption>
      <a href="https://www.linkedin.com/learning/advanced-spring-application-events?autoplay=false">Ref.:[1]</a>
    </figcaption>
</figure>

Some events are triggered before the ApplicationContext is created, so we cannot register a listener on those as a @Bean. We can register listeners for these events by adding the listener manually.

```java
  public static void main(String[] args) {
    SpringApplication springApplication = new SpringApplication(Application.class);
    springApplication.addListeners(new MyListener());
    springApplication.run(args);
  }
```

# Implementing Custom Spring Events

## Customer Registration Use Case

Imagine a customer has initiated registration, such a use case would persist a customer in the database and trigger an email service, may be invoke external CRM registration system and many other things.    

<figure>
    <img src="https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/spring-customer-registration.PNG" width="100%">
    <figcaption>
      <a href="https://www.linkedin.com/learning/advanced-spring-application-events?autoplay=false">Ref.:[1]</a>
    </figcaption>
</figure>

In a typical imperative style, the CustomerService class would call CustomerRepository to store a customer in the database and trigger an EmailService as shown in the following code.  

```java
import lombok.RequiredArgsConstructor;
import org.springframework.context.ApplicationEventPublisher;
import org.springframework.stereotype.Component;

@Component
@RequiredArgsConstructor
public class CustomerService {

    private final CustomerRepository customerRepository;

    private final EmailService emailService;

    public void register(Customer customer) {
        customerRepository.save(customer);
        emailService.sendRegistration(customer)
    }

    public void remove(Customer customer){
        customerRepository.delete(customer);
    }
}
```

Q1 : Why should the customer registration process know about email registration and/or any other functionalities ? 

* This could create a **cyclic dependencies** and **Single Responsibility Principle** violation. Testing becomes much more harder as we might need to mock different dependencies.   

Q2 : What would this look like in an Event System ?    

1. Let's create an Event : CustomerRegisteredEvent (we can extends an 'ApplicationEvent' base class, however since Spring 4.2 this is no longer required).

```java
import lombok.Data;

@Data
public class CustomerRegisteredEvent {

    private final Customer customer;
}
```

2. In CustomerSerice class, in order to publish an event, we need to inject 'ApplicationEventPublisher' bean and call 'publishEvent' method and provide 'CustomerRegisteredEvent' as argument.  


```java
import lombok.RequiredArgsConstructor;
import org.springframework.context.ApplicationEventPublisher;
import org.springframework.stereotype.Component;

@Component
@RequiredArgsConstructor
public class CustomerService {

    private final CustomerRepository customerRepository;

    private final ApplicationEventPublisher publisher;

    public void register(Customer customer) {
        customerRepository.save(customer);
        publisher.publishEvent(new CustomerRegisteredEvent(customer));
    }

    public void remove(Customer customer) {
        customerRepository.delete(customer);
    }
}
```

3. Let's implement an event listener

* ApplicationListener Interface Usage Limitations
  - Only used for objects extending 'ApplicationEvent' 
  - Listener can only have one method for event type
  - Supports **void** return type
 
Starting Spring 4.2, it's possible to annotate a method over Spring bean with **@EventListener**. Each method will be automatically registered as a new application listener to listen for one or many events depending on the signature of the method.
<figure>
    <img src="https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/spring-new-listeners.PNG" width="100%">
    <figcaption>
      <a href="https://www.linkedin.com/learning/advanced-spring-application-events?autoplay=false">Ref.:[1]</a>
    </figcaption>
</figure>

Annotated methods may have a **non-void** return type (unlike ApplicationListener interface). When they do, the result of the method is sent as new event. If the return type is either an array or a collection, each element is sent as a new individual event.    

<figure>
    <img src="https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/spring-new-listeners-response.PNG" width="100%">
    <figcaption>
      <a href="https://www.linkedin.com/learning/advanced-spring-application-events?autoplay=false">Ref.:[1]</a>
    </figcaption>
</figure>

It is also possible to defined the order in which listeners for the same event are to be invoked (add @Order(i) where i is an integer, on the method signature along with @EventListener annotation).   

<figure>
    <img src="https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/spring-new-listeners-order.PNG" width="100%">
    <figcaption>
      <a href="https://www.linkedin.com/learning/advanced-spring-application-events?autoplay=false">Ref.:[1]</a>
    </figcaption>
</figure>

* Let's create EmailListener class

```java
import com.linkedin.events.customer.CustomerRegisteredEvent;
import lombok.RequiredArgsConstructor;
import org.springframework.context.event.EventListener;
import org.springframework.stereotype.Component;

@Component
@RequiredArgsConstructor
public class EmailListeners
{
    private final EmailService emailService;

    @EventListener
    public void onRegisterEvent(CustomerRegisteredEvent event) {
        emailService.sendRegisterEmail(event.getCustomer());
    }
}
```






