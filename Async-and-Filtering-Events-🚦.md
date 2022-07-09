Table Of Contents

* [Implementing Asynchronous Events](#Implementing-Asynchronous-Events)
* [External Analytics System Use Case](#External-Analytics-System-Use-Case)

# Implementing Asynchronous Events

By default, Spring events are **synchronous**, meaning that the publisher thread blocks until all listeners interested in a particular event have finished processing the event. 

What if we have a listener that takes too long to get executed an publishing synchronously ? 

<figure>
    <img src="https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/spring-synchronous-exec.PNG" width="100%">
    <figcaption>
      <a href="https://www.linkedin.com/learning/advanced-spring-application-events?autoplay=false">Ref.:[1]</a>
    </figcaption>
</figure> 

The solution is to make the event listener running in Async mode. To do so, we have to annotate the listener with **@Async** annotation ( **@EnableAsync** is required on top of the Spring configuration).  

Please note that, the usage of @Async comes with its limitations : 

- Cannot publish event by returning value.
  - Use ApplicationEventPublisher.publish() if any.
- Exceptions are not propagated to the caller.
  - Use AsyncUncaughExceptionHandler interface if any. 

# External Analytics System Use Case

An external call is really slow and it doesn't make sense to block the whole use case. Executing this call as an event asynchronously is the best approach.   

<figure>
    <img src="https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/spring-asynchronous-example.PNG" width="100%">
    <figcaption>
      <a href="https://www.linkedin.com/learning/advanced-spring-application-events?autoplay=false">Ref.:[1]</a>
    </figcaption>
</figure> 

```java
import com.linkedin.events.customer.CustomerRegisteredEvent;
import lombok.RequiredArgsConstructor;
import org.springframework.context.event.EventListener;
import org.springframework.scheduling.annotation.Async;
import org.springframework.stereotype.Component;

@Component
@RequiredArgsConstructor
public class AnalyticsCustomerRegisteredListener {
    
    private final AnalyticsService analyticsService;

    @EventListener
    @Async
    public void onRegisterEvent(CustomerRegisteredEvent event) {
        analyticsService.registerNewCustomer(event.getCustomer());

    }
}
```
