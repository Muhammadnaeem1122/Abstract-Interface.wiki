Abstract Classes:

           Abstract classes use to get common charateristics of the subclasses. It can be only used as a supper class by its sub classes.Abstract class are used to create template for it sub classes down the hierarchy.

The general method is as follows

Public class abstract  std{
Create  method//
}
Interface Class  :

     An interface class is a collection of abstact class methods. A class implements an interface , there by inheriting the abstract method of the interface .So it is kind of  singing a contract  you agree  if u implement this interface then you have to use it. It is just pattern it can’t do anything itself.

The syntax is as follows:
Pbulic class std Int implement uni{
Pbulic void study(){
System.out.println("std study");
}
Pbulic void learn(){
System.out.println("std learn");
}
Pbulic void teach(){
Return 0;
}
Pbulic ststic void main(string{},args)
{
stdInt i   = new stdInt();
i.study();
i.learn();    
         }
}
                                            
Difference between Abstract and Interface:

              Abstract Class                                     
1. Abstract classes  can extend  only one
Class or one class at time.
2. Abstract classes can extend from a class        
 Or from an abstract class
3. Abstract classes can have both abstract 
and concrete methods.
4. A class can extend only one abstract class.
5.  An abstract class keyword’Abstract’ is 
mandatory to declare a method as 
an abstract class.

               Interface Class
1.  Interface can extent any numbr of interfaces at time
2.   Interface can extend only from an interface                        
3.   Interface can only abstract method.
4.  A class can implement any number of interfaces.
5.  In an interface keyword’Abstract’ is optional to
         declare a method as an abstract.