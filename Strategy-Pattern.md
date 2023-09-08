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

So, <b> Program to an interface, not an implementation. That way, the Duck classes won’t need to know any of the implementation details for their own behaviors. </b>





