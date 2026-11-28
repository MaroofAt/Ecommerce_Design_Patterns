# Ecommerce_Design_Patterns
applying design patterns on a tiny e-commerce java console application

## Execution Methods (طرق التشغيل):
we have 3 executions:
1. exec1: run main with state_strategy_test() and comment other methods:

    __order state testing__: this method tests one successful scenario and another invalid scenario. 
2. exec2:run main with facade_test() and comment other methods:
    
    __CheckoutFacade testing__: this method tests the placeOrder() only method in CheckoutFacade.
3. exec3: run main with main_task() and comment other methods:

    __All Dynamic Tests__: this method provide a console interface to interact with the system as you want, you can create order, set the payment method, change order state and see the order current state.

## Design Patterns Table

### Patterns Table
note: قمنا بشرح الانماط في هذا الجدول بدلا من ملف شرح قصير منفصل

| Pattern   | Contributed Classes                                                                                                                                                                                                                 | Where is the Code                                 | Why and for What it is used                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|-----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| State     | - OrderContext<br/>- OrderState(Interface)<br/>- PendingState<br/>- PaidState<br/>- ShippedState<br/>- DeliveredState<br/>- CancelledState                                                                                          | src/core/orders                                   | we used it for the Order State, order states are (Pending, Paid, Shipped, Delivered and Canceled).<br/>why not to put an ordinary string state field?<br/>because if we want to edit/add a new state for our order, we will have to edit a lot in the main class "OrderContext".<br/>which is violates the open-closed principle.<br/>also by applying state design pattern we apply the single responsibility principle.                                                                                                                                                                                                               |
| Strategy  | - OrderContext<br/>- PaymentStrategy(Interface)<br/>- CashOnDelivery<br/>- CardPayment<br/>- PayPalAdapter<br/>- OrderState(Interface)                                                                                              | src/core/orders/payment                           | we used it for payment methods, payment methods are (by card, cash on delivery and by pay pal).<br/>why?<br/>we have multiple payment methods that do the same action (pay) in different ways.<br/>also we may add a new payment method later so applying Strategy pattern in here is perfect and applies open-closed and single responsibility principles.                                                                                                                                                                                                                                                                             |
| Adapter   | - ExternalPayPalLib<br/>- PayPalAdapter                                                                                                                                                                                             | - src/core/orders/payment<br/>- src/third_parties | we used it to integrate external pay pal payment service (third party)with our existing code and business environment.<br/>in our application we have pay(int amount) method, but the third party has makeTransaction(int amount, String currency).<br/>so we have to create an adapter that connects the third party method with our used method "pay(int amount)".<br/>so we used it for ExternalPayPal method                                                                                                                                                                                                                        |
| Decorator | - OrderContext<br/>- OrderContextDecorator<br/>- OrderContextLoggingDecorator<br/>- OrderContextCachingDecorator                                                                                                                    | src/core/orders/decorators                        | we used it for logging and caching tasks, (we want to apply logging for OrderContext class and apply caching to it).<br/>why?<br/>we want to add functionality to the OrderContext class (logging and caching) without modifying it.                                                                                                                                                                                                                                                                                                                                                                                                    |
| Facade    | - CheckoutFacade __OR__ FullFacade<br/>- OrderContext<br/>- OrderContextLoggingDecorator<br/>- OrderContextCachingDecorator<br/>- PaymentStrategy(Interface)<br/>- InventoryService<br/>- NotificationService<br/>- ShippingService | src/core                                          | we used it for encapsulating our module/sub-system/system behaviors and provide a one single point of interaction with another module/sub-system/system.<br/>why 2 facades?<br/>actually it is one facade, checkout facade or full facade not both, but for the homework requirements we had to do 2 facades, one is the CheckoutFacade that have only one method (placeOrder) and the second is a more dynamic facade that provide an interface for the main to communicate with the module from one single channel/class (has multiple methods that let the main communicate dynamically with the module not just one single method). |

### The Difference Between Strategy and Adapter Pattern in our project
strategy is responsible for the payment method variation (multiple ways to do pay()).

but we have a third party for PayPal payment that uses a different method other than the one we use (pay vs makeTransaction), so we used an Adapter (PayPalAdapter) to integrate that third library with our payment strategies.

we preferred to create one class (PayPalAdapter) that integrate the third library (ExternalPayPalLib) and also being a strategy itself (inherits PaymentStrategy).

## UML Class Diagram:
![Class Diagram](./Diagrams/ClassDiagram.png)
note: you can get the image itself and the .drawio file in "./Diagrams/ClassDiagram.png"
    
## Execution Example

- exec1:
1

![init](./ExecutionExamples/Exec1/init.png)

2

![output](./ExecutionExamples/Exec1/output.png)

- exec2:

1

![init](./ExecutionExamples/Exec2/init.png)

2

![output_p1](./ExecutionExamples/Exec2/exec_p1.png)

3

![output_p2](./ExecutionExamples/Exec2/exec_p2.png)

- exec3:
1

![init](./ExecutionExamples/Exec3/init.png)

scenario 1

1.1

![output_p1.1](./ExecutionExamples/Exec3/exec1.1.png)

1.2

![output_p1.2](./ExecutionExamples/Exec3/exec1.2.png)

1.3

![output_p1.3](./ExecutionExamples/Exec3/exec1.3.png)

1.4

![output_p1.4](./ExecutionExamples/Exec3/exec1.4.png)

1.5

![output_p1.5](./ExecutionExamples/Exec3/exec1.5.png)

1.6

![output_p1.6](./ExecutionExamples/Exec3/exec1.6.png)

1.7

![output_p1.7](./ExecutionExamples/Exec3/exec1.7.png)

1.8

![output_p1.8](./ExecutionExamples/Exec3/exec1.8.png)

1.9

![output_p1.9](./ExecutionExamples/Exec3/exec1.9.png)

1.10

![output_p1.10](./ExecutionExamples/Exec3/exec1.10.png)

1.11

![output_p1.11](./ExecutionExamples/Exec3/exec1.11.png)

1.12

![output_p1.12](./ExecutionExamples/Exec3/exec1.12.png)

scenario 2 (don't initialize order)

2.1

![output_p2.1](./ExecutionExamples/Exec3/exec2.1.png)

2.2

![output_p2.2](./ExecutionExamples/Exec3/exec2.2.png)

2.3

![output_p2.3](./ExecutionExamples/Exec3/exec2.3.png)


## الأسماء
TODO

