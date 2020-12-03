### Design

**Design patterns used:**

The design patterns used in the development of this project were Composite design pattern and Observer design pattern. 
The Composite Design pattern was used because a tree-like structure was identified between Degrees and Courses where the simple leaf objects were Courses and the complex containers were Degrees. Other reasons why a Composite Design pattern was used amongst the classes Programme, Degrees and Courses are recursion and polymorphism could be used easily and the Open/Closed principle could adhere as new element types could be added into the app without breaking the existing code.

The Observer Design pattern was used because we only want the observer to be notified when the subject changes i.e. when the user changes the degree selected or if they select that they did not pass Math and or English. Another reason why an Observer Design pattern was used is because it allows different types of observers to observe the subject without having to change the subject code.

***

**Class Diagram:**

![AdvisingAppClassDiagram](https://github.com/nevash-gobin/OOP_Project_Group1A/blob/main/AdvisingApp%20Class%20Diagram.PNG)


***
