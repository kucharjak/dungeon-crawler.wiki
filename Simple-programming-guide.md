**What is this?**

Collection of simple instruction to write my game in godot.

**Why?**

These instructions emerged from an intense brainstorming, which took roughly few minutes. 

They were written to help me with decision making about project acrchitecture and programming style.

**Which instructions?**

1. Call down, signal up
2. Connections between unrelated components should be done by parent component of those components (doesn't matter how deep those componets are)
3. Special components (like state machine) can directly change state of their parent, but that shoudn't be a habit
4. Child node of a component should not be visible outside of given component (use private/protected keywords)
5. Use maximum of 3 layers of inheritance (interface is not counted), then seal the class
6. Use virtual just for methods, that will be overriden 
7. When class have reusable interface, then extract it
8. Object properties should be public 
9. Don't mix bussiness logic with exported properties 