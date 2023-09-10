## Problem Description:

Joe works for a company that makes a highly successful duck pond simulation game, SimUDuck. The game can show a large variety of duck species swimming and making quacking sounds.

## Suggestions:

### Solution 1 with inheritance

The initial designers of the system used standard OO techniques and created one Duck superclass from which all other duck types inherit.

All method is implemented except <b>display()</b>

![image](https://github.com/khaled-taha/Design-Patterns/assets/61011535/7c30f1e8-6ea0-4b96-868b-fa3ddcbad84d)


<b>Change</b> 1 from the client 😑: We need the ducks to FLY. Add this function to the Game.

<b>What should the developer do 🤔?</b> The developer said: I just need to add fly() method in the Duck class, and then all Ducks will inherit it 😌.

![image](https://github.com/khaled-taha/Design-Patterns/assets/61011535/247ca158-0096-4c2f-bd63-e40565f16024)

<b>But something went horribly wrong...</b> : Can the rubber Duck fly?😂 

### So, with this solution, changes can unintentionally affect other ducks.

<hr>

### Solution 2 with the interface:

![image](https://github.com/khaled-taha/Design-Patterns/assets/61011535/632bbb9b-951f-426c-8467-60a63dc2d718)

<b>Problem 1:</b> Suppose that there are 40 types of ducks in this game that can fly.

<b>With this solution, you need to implement the fly() method in ALL of them. Right?💁‍♂️ <br>
<i> Isn't this a duplicated code in these subclasses? </i></b>

<b> Problem 2: What if you want to make some changes in the fly method's implementation? will you do that in ALLLLL 40 types!!!🙄 </b>

### So, with this design, there is no reusability and maintainability.

<hr>

### Solution 3 with Strategy Pattern

<b> <i> Design Principle: </i> </b>
Identify the aspects of your application that vary and separate them from what stays the same.

<b>In other words,</b> take the parts that vary and encapsulate them, so that later you can alter or extend the parts that vary without affecting those that don’t.

We know that fly() and quack() are the parts of the Duck class that vary across ducks. To separate these behaviors from the Duck class, we’ll pull both methods out of the Duck class and create a new set of classes to represent each behavior.

We should include behavior setter methods in the Duck classes so that we can change the MallardDuck’s flying behavior at runtime.

<b> <i> Design Principle: </i> </b> Program to an interface, not an implementation. That way, the Duck classes won’t need to know any of the implementation details for their own behaviors.

<hr>

![image](https://github.com/khaled-taha/Design-Patterns/assets/61011535/5643d249-0748-4981-b7dd-16318d3b108a)

![image](https://github.com/khaled-taha/Design-Patterns/assets/61011535/3082aa41-f632-4292-98fc-62592d62e055)

<b> We know it’s a Dog, but we can now use the animal reference polymorphically. </b>
<hr>

Sooo, the final design of our problem is:

![image](https://github.com/khaled-taha/Design-Patterns/assets/61011535/5719fd32-db6a-4043-94c3-d832a4015b26)

With this design, other types of objects can reuse our fly and quack behaviors because these behaviors are no longer hidden away in our Duck classes! And we can add new behaviors without modifying any of our existing behavior classes or touching any of the Duck classes that use flying behaviors. So we get the benefit of **REUSE** without all the baggage that comes along with inheritance.


<b> <i> Design Principle: </i> </b> Favor composition (HAS-A) over inheritance (IS-A).💁‍♂️

When you put two classes together like this you’re using composition. Instead of inheriting their behavior, the ducks get their behavior by being composed with the right behavior object.


As you’ve seen, creating systems using composition gives you a lot more flexibility. Not only does it let you encapsulate a family of algorithms into their own set of classes, but it also lets you change behavior at runtime as long as the object you’re composing with implements the correct behavior interface.


## This Solution is Called Strategy Pattern: 

**The Strategy Pattern defines a family of algorithms, encapsulates each one, and makes them interchangeable. Strategy lets the algorithm vary independently from clients that use it.**


<hr>

## BULLET POINTS

1. Why do we use the interface instead of the abstract class in this solution?

It's possible to use an abstract class with purely abstract methods instead of an interface in the Strategy Pattern, doing so would still introduce some coupling between the context and the strategies. Additionally, abstract classes are more suited for situations where you want to share some common implementation among multiple subclasses, which is not the primary goal of the Strategy Pattern. Therefore, interfaces are generally preferred for defining strategies in this pattern.

Example:

![image](https://github.com/khaled-taha/Design-Patterns/assets/61011535/0837af42-8eef-4e8b-942a-800393f0dc7b)

<hr>

2.

![image](https://github.com/khaled-taha/Design-Patterns/assets/61011535/b5728908-086e-416d-94b0-adcef2d6d434)

<hr>

3. Other problems that can be solved with the strategy pattern.

### Sorting Algorithms:

**Problem:** You want to sort a collection of objects, but you need the flexibility to switch between different sorting algorithms (e.g., bubble sort, quicksort, merge sort) without changing the client code.

**Solution:** Define a sorting strategy interface with a sort method and create concrete strategy classes for each sorting algorithm. The client can then choose which strategy to use.



### Payment Processing:

**Problem:** You are building an e-commerce platform, and you need to support multiple payment gateways (e.g., credit card, PayPal, Bitcoin) and switch between them easily.

**Solution:** Create a payment strategy interface with methods like processPayment and refundPayment. Implement concrete strategies for each payment gateway, allowing the client to select the appropriate one.


### Image Compression:

**Problem:** You want to apply different compression algorithms (e.g., JPEG, PNG, GIF) to images based on user preferences or image types.

**Solution:** Define an image compression strategy interface with a compress method. Create concrete strategy classes for each compression algorithm, and let the client choose the strategy to apply.


### Travel Booking:

**Problem:** You are developing a travel booking system, and you need to calculate fares for different modes of transportation (e.g., flights, trains, buses) with varying pricing policies.

**Solution:** Define a fare calculation strategy interface with a calculateFare method. Implement concrete strategies for each transportation mode's pricing policy, allowing the system to calculate fares dynamically.


### Text Editor Formatting:

**Problem:** You are building a text editor, and you want to support various text formatting options (e.g., bold, italic, underline) that can be toggled on and off.

**Solution:** Create a text formatting strategy interface with methods like applyFormat and removeFormat. Implement concrete strategies for each formatting option, enabling users to switch between them.

### Game Character Abilities:

**Problem:** You are designing a video game with different character classes (e.g., warrior, mage, archer), each having unique abilities and behaviors.

**Solution:** Define a character behavior strategy interface with methods like attack and move. Create concrete strategy classes for each character class, allowing characters to exhibit their unique abilities.

### Discount Calculations:

**Problem:** You are developing an e-commerce platform, and you need to calculate discounts differently based on user types (e.g., regular customers, premium members).

**Solution:** Define a discount calculation strategy interface with a calculateDiscount method. Implement concrete strategies for each user type's discount calculation logic, making it easy to change discount rules.

### Inventory Management:

**Problem:** You want to manage inventory levels differently for various types of products (e.g., perishable goods, non-perishable items).

**Solution:** Create an inventory management strategy interface with methods like restock and sell. Implement concrete strategies for each product type, allowing dynamic inventory management.


[Code](https://github.com/khaled-taha/Design-Patterns/tree/9c65e7d597bd9561db8e9f671cc3e6c0b156cb82/src/main/java/org/designPatterns/behavioral_patterns/strategy_pattern)

