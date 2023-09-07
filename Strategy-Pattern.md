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

### Solution 2 with interface:






