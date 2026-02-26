## MODULE 1 (SECURITY)
### DATA HIDING
- Outside person can't access our internal data directly or our internal data should not go out directly. This OOP feature is nothing but Data Hiding.
- After validation or authentication outside person can access our internal data. 
- EXAMPLE 1 : After providing proper username and password we are able to access Gmail information.
- EXAMPLE 2 : Even though we are valid customer of the bank we are able to access account information, we can't access other accounts information.
- By declaring, data memeber (variable) as private we can achieve data hiding.
- ADVANTAGES : The main advantage of data hiding is security.
- NOTE : Highly recommended to declare data memeber/ variable as private.
``` java
public class Account{
    private double balance;
    public double getBalance(){
        // perform validation
        return balance;
    }
}
```
### ABSTRACTION
- Hiding internal implementation and just highlight the set of services what we are offering is the concept of Abstraction.
- Example : Through Bank ATM GUI screen bank people are highlighting the set of services what they are offering, without highlighting internal implementation.
- ADVANTAGES :
    1. We can achieve security becauase we are not highlighting our internal implementation.
    2. Without effecting outside person, we can be able to perform any changes to internal system. Hence, enhancement becomes easy.
    3. It improves maintainability of application.
    4. It improves easiness to use our interfaces.
- By using interfaces and abstract classes, we can implement abstraction.
### ENCAPSULATION
- The process of binding data and corresponding methods into a single unit is nothing but Encapsulation.
- Example : 
``` java
class Student{
    data members;
    +
    methods(behaviour)
}
```
- If any component follows DataHiding and abstraction such type of component is said to be Encapsulated component.
- ENCAPSULATION = DATA HIDING + ABSTRACTION 
``` java
public class Account{
    private double balance;
    public double getBalance(){
        // validation
        return balance;
    }
    public void setBalance(double balance){
        this.balance = balance;
    }
}
```
- ADVANTAGES : 
    1. We can achieve security.
    2. Enhancement will become easy.
    3. It improves maintainability of application.
- DISADVANTAGE: It increases length of the code and slows down execution.
### TIGHTLY ENCAPSULATED CLASS
- A class is said to be tightly encapsulated if and only if each and every variable declared as **private**. Whether class contains corresponding getter and setter methods or not and whether these methods are declared as public or not these things we are not required to check.
``` java
public class Account{
    private double balance;
    public double getBalance(){
        return balance;
    }
}
```
- NOTE : If the parent class is not tightly encapsulated then no child class is tightly encapsulated.
## MODULE 2 (REUSABILITY)
### IS-A RELATIONSHIP/INHERITANCE
- It is also known as Inheritance.
- The main advantage of Is-A relationship is code reusability.
- By using extends keyword we can implement Is-A relationship.
    ``` java
    class Parent{
        public void m1(){
            SOP("parent");
        }
    }
    class Child extends Parent{
        public void m2(){
            SOP("Child");
        }
    }
    class Test{
        public static void main(String args[]){
            Parent p = new Parent();
            p.m1(); // valid
            p.m2(); // invalid - Child methods are not available to the parent.

            Child c = new Child();
            c.m1(); // valid
            c.m2(); // valid

            Parent p = new Child();
            p.m1(); // valid
            p.m2(); // invalid : Compile-Time error : Cannot find symbol method m2() location: class Parent

            Child c = new Parent(); // invalid : Compile-time error : Incompatible types found : Parent required Child
        }
    }
    ```

- CONCLUSIONS : 
    1. Whatever methods child has by default not available to the parent and Hence on the parent reference we can't call child specific methods.
    2.  Whatever methods parent has by default available to the child and Hence, on the child reference we can call both parent and child class methods.
    3. Parent reference can be used to hold child object, but using that reference we can't call child specific methods but we can call the methods present in parent class.
    4. Parent reference can be used to hold child object, but child reference can't be used to hold parent object.
- WITHOUT INHERITANCE

    ``` java
    class VLoan{
        300 methods;
    }
    class HLoan{
        300 methods;
    }
    class PLoan{
        300 methods;
    }
    ```
- WITH INHERITANCE

    ``` java
    class Loan{
        250 methods;
    }
    class VLoan extends Loan{
        50 specific methods;
    }
    class HLoan extends Loan{
        50 specific methods;
    }
    class PLoan extends Loan{
        50 methods;
    }
    ```
- NOTE : The most common methods which are applicable for anytype of child, we have to define in Parent class. The specific methods which are applicable for a particular child, we have to define in Child class.
- Total Java API is implemented based on Inheritance concept.
- The most common methods which are applicable for any java object are defined in Object class.
- Every class in java is a child class of Object either directly or indirectly. So that Object class methods are by default available to every java class without rewriting. Due to this Object class acts as root for all java classes.
- Throwable class defines the most common methods which are required for every Exception and Error classes. Hence, this class acts as root for Java Exception Hierarchy.
#### MULTIPLE INHERITANCE
- A java class can't extend more than one class at a time. Hence, java won't provide support for multiple inheritance in classes.
``` java
class A extends B,C { }// COMPILE-TIME ERROR
```
- NOTE : If our class doen't extend any other class, then only our class is direct child class of Object. If our class extends any other class, then our class is indirect child of Object class.

![alt text](image.png)

- NOTE : Either directly or indirectly Java doesn't provide multiple inheritance with respect to classes.
- #### WHY JAVA WON'T PROVIDE SUPPORT FOR MULTIPLE INHERITANCE ?
    There may be a chance of Ambiguity problem. Hence, java won't provide support for Multiple inheritance.

    ``` java
    class Parent1{
        void m1(){ }
    }
    class Parent2{
        void m1(){ }
    }
    Child c = new Child(); // if multiple inheritance
    c.m1(); // ambiguity issue because m1() is present in both classes and compiler gets confused 
    ```
- But interface can extend any number of interfaces simultaneously. Hence, java provides for multiple inheritance with respect to interfaces.

    ``` java
    interface A{ 
        void m1(); 
    }
    interface B{ 
        void m1();
    }
    interface C extends A,B{ 
        void m1();
    }
    class D{
        void m1{
            // implementation
        }
    }
    ```
- #### WHY AMBIGUITY PROBLEM IS NOT THERE IN INTERFACES ?
    Even though multiple method declarations are available but implementation is unique. Hence, there is no chance of ambiguity problem in interfaes.
- NOTE : Strictly speaking through interfaces we won't get any inheritance. As there is no code reusability.
#### CYCLIC INHERITANCE
- Cyclic inheritance is not allowed in java.

![alt text](image-1.png)

``` java 
// EXAMPLE 1
class A extends A{ }

// EXAMPLE 2
class A extends B{ }
class B extends A{ }
```
### HAS-A RELATIONSHIP
- Has-A relationship is also known as Composition/Aggregation.
- There is no specific keyword to implement Has-A relation. Most of the time we depend on **new** keyword.
- ADVANTAGE : Code reusability

``` java
class Engine{
    // Engine specific functionality
}
class Car{
    Engine e = new Engine();
} // class Car Has-A Engine reference
```

#### COMPOSITON vs AGGREGATION
1. Without existing container object, If there is no chance of contained objects, then contanier and contained objects are strongly associated.This strong association is **Composition**.
    - Example : University consists of several Departments. Without existing University, there is no chance of existing Departments. Hence, University and Departments are strongly associated. This strong association is Composition.
2. Without existing container object, if there is a chance of existing container object, then container and contained objects are weakly associated. This weak association is nothin but **Aggregation**.
    - Example : Department consists of several Professors. Without existing Department there may be a chance of existing Professor objects. Hence, Department and Professor objects are weakly associated. This weak association id nothing but Aggregation.

![alt text](image-2.png)

#### NOTE : 
- In Composition objects are strongly associated whereas in Aggregation objects are weakly associated.
- In Composition container object holds directly contained objects. Whereas in Aggregation container object holds just references of contained objects.

#### IS-A vs HAS-A
- If we want total functionality of a class, then we should go for Is-A relationship.
- If we want part of the functionality of a class, then we should go for Has-A relationship.

### METHOD SIGNATURE
- In java, method signature consists of method names follwed by argument types.
- Return type and modifiers are not part of method signature in java.

``` java
public static int m1(int i, float f);

Method signature --> m1(int, float)
```
- Compiler will use method signature to resolve method calls.

``` java
class Test{
    public void m1(int i){ }
    public void m2(String s){ }
}
Test t = new Test();
t.m1(10); // valid
t.m2("Chaitanya"); // valid
t.m3(10.5) // Compile-Time error : Cannot find symbol : method m3(double) lcoation : class Test
```
- Within a class 2 methods with the same signature is not allowed.
``` java
class Test{
    public void m1(int i){ };
    public int m1(int x){ return 10; }
} // Throws Compile-Time error : m1(int) is already defined in Test
```
### OVERLOADING
Two methods are said to be overloaded, if and only if both methods having same name, but different argument types.
- In C language, method overloading concePt is not available. Hence, we can't declare multiple methods with same name but different argument types. If there is a change in argument type, compulsory we should go for a new method name, which increases complexity of programming.
- In java, we can declare multiple methods with same name, but different argument types, such type of methods are called overloaded methods. Having overloading concept in Java, reduces complexity of programming.
``` java
class Test{
    public void m1(){
        SOP("NO ARG");
    }
    public void m1(int i){ 
        SOP("INT ARG");
    }
    public void m1(double d){ 
        SOP("DOUBLE ARG");
    }
    public static void main(String args[]){
        Test t = new Test();

        t.m1(); // NO ARG
        t.m1(10); // INT ARG
        t.m1(10.5); // DOUBLE ARG
    }
}
```
- In overloading, Method resolution is always taken care by compiler based on Reference type. Hence, Overloading is also considered as **Compile-time polymorphism** or **Early Binding**.
#### CASE - 1 AUTOMATIC PROMOTION IN OVERLOADING
- While resolving overloaded methods, if exact match in method is not available, then we won't get any compile-time error immediately. 
- First it will promote argument to the next level and check whether matched method is available or not. If a matched method is available then it will be considered. 
- If the matched method is not available, compiler promotes argument once again to the next level. This process will be continued until all possible promotions. Still, if the matched method is unavilable, then we will get Compile-Time error.
- This process is called Automatic promotion in overloading.

    ![alt text](image-3.png)

``` java
class Test{
    public void m1(int i){
        System.out.println("Int args");
    }
    public void m1(float f){
        System.out.println("Float args");
    }
    public static void main(String args[]){
        Test t = new Test();

        t.m1(10); // Int args
        t.m1(10.5f); // Float args
        t.m1('a'); // Int args
        t.m1(10l); // Float args
        t.m1(10.6); // Compile-Time Error
    }
}
```
#### CASE - 2 CHILD LEVEL
- While resolving overloaded methods, compiler will always gives the precedence for child type argument when compared with parent type argument.
``` java
class Test{
    public void m1(String s){
        System.out.println("String");
    }
    public void m1(Object o){
        System.out.println("Object");
    }
    public static void main(String args[]){
        Test t = new Test();

        t.m1(new Object()); // Object
        t.m1("Naruto"); // String
        t.m1(null); // String (child level)
    }
}
```
#### CASE - 3 AMBIGUOUS REFERENCE
- When overloaded method parameter types are unrelated and at the same level, passing null causes a compile-time ambiguity.
- String and StringBuffer are unrelated classes at the same level, so neither method is more specific than the other. Because String and StringBuffer are sibling types (no IS-A relationship), passing null makes the overloaded call ambiguous.
``` java
class Test{
    public void m1(String s){
        System.out.println("String");
    }
    public void m1(StringBuffer sb){
        System.out.println("String Buffer");
    }
    public static void main(String args[]){
        Test t = new Test();
        
        t.m1("Naruto"); // String
        t.m1(new StringBuffer("Durga")); // String Buffer
        t.m1(null); // Compile-Time Error : reference to m1() is ambiguous
    } 
}
```
#### CASE - 4 PARAMETERS ORDER, CHILD LEVEL, AMBIGUOUS REFERENCE
``` java
class Test{
    public void m1(int i, float f){
        System.out.println("int - float version");
    }
    public void m1(float f, int i){
        System.out.println("float - int version");
    }
    public static void main(String args[]){
        Test t = new Test();

        t.m1(10, 10.5f); // int - float version
        t.m1(10.6f, 10); // float - int version

        // India - right-->left : int - float version
        // Pakistan - left-->right : float - float version
        t.m2(10, 10) // Compile-Time error : reference to m1() is ambiguous

        t.m1(10.5f, 10.5f); // Compile-Time error : cannot find symbol : m1(float, float) location : class Test
    }
}
```
#### CASE - 5 VAR-ARGS METHODS
- Var-args methods are treated as the least priority in overloading to maintain backward compatibility with old (pre–Java 5) code.
- It is exactly same as default case inside switch.
``` java
class Test{
    public void m1(int x){
        System.out.println("General method");
    }
    public void m1(int... x){
        System.out.println("Var args");
    }
    public static void main(String args[]){
        Test t = new Test();

        t.m1(); // Var args
        t.m1(10, 20); // Var args
        t.m1(100); // General method
    }
}
```
#### CASE - 6
- In overloading, method resolution is always taken care by compile-time based on reference type. 
- In overloading, runtime object won't play any role.
``` java
class Animal{ }
class Monkey extends Animal{ }
class Test{
    public void m1(Animal a){
        System.out,println("Animal");
    }
    public void m1(Monkey m){
        System.out,println("Monkey");
    }
    public static void main(String args[]){
        Test t = new Test();
        Animal a = new Animal();
        t.m1(a); // Animal

        Monkey m = new Monkey();
        t.m1(m); // Monkey

        Animal a = new Monkey();
        t.m1(a) // Animal

        Monkey m = new Animal(); // Compile-Time error 
    }
}
```
### OVERRIDING
- Whatever methods Parent has are by default available to the Child class through Inheritance. 
- If child class is not satisfied with parent class implementation, then child is allowed to redefine that method. This process is called **Overriding**.
``` java
class Parent{
    public void property(){
        System.out.println("Cash land gold");
    }
    // overridden method
    public void marry(){
        System.out.println("Subba Laxmi");
    }
}
class Child extends Parent{
    // overriding method
    public void marry(){
        System.out.println("Trisha");
    }
}
```
- In overriding, method resolution always takes care by JVM based on runtime object.Hence, overriding is also considered as **Run-Time polymorphism/ Dynamic polymorphsim/ Late Binding**.
``` java
class Test{
    Parent p = new Parent();
    a.marry(); // Subba Laxmi

    Child c = new Child();
    c.marry(); // Trisha

    Parent p = new Child();
    p.marry(); // Trisha
    //  Compile-Time : Parent reference
    //  Run-Time : Child object
}
```
#### RULES FOR OVERRIDING
1. In overriding, method names and argument types must be matched that is method signatures must be same.
2. In overriding return types must be same, but this rule is applicable until 1.4V only. From 1.5V we can take **co-variant return types**.    

    ![alt text](image-4.png)

    - According to this, child class method return type need not be same as parent method return type. It's child type is also allowed.
    - Co-variant return type is applicable only for Object types but not for primitive types.

    ``` java
    class Parent{
        public Object m1(){ 
            return null;
        }
    }
    class Child extends Parent{
        public String m1(){
            return null;
        }
    } // Object, String are co-variant types
    ```
3. Parent class private methods not available to the child and Hence, overriding concept not applicable for private methods. Based on our requirement, we can define exactly same private method in child class, it is valid but not overriding.

    ``` java
    class P{
        private void m1(){ }
    }
    class C extends P{
        private void m1(){ } // valid and child specific method but not overriding
    }
    ````
4. We can't override parent class final methods in child classes. If we are trying to override we will get compile-time error.

    ``` java
    class P{
        public final void m1(){ }
    }
    class C extends P{
        public void m1(){ } // Compile-Time error : m1() in C cannot override m1() in P, overriden method is final
    }
    ```
5. Parent class abstract methods we should override in child class, to provide implementation.

    ``` java
    abstract class P{
        public abstract void m1();
    }
    class C extends P{
        public void m1(){ }
    }
    ```
6. We can override non-abstract method as abstract. The main advantage of this approach is we can stop the availability of parent method implementation to the next level child classes.

    ``` java
    class P{
        public void m1(){ }
    }
    abstract class C extends P{
        public abstract void m1();
    }
    ```
7. In overriding, the following modifiers, won't keep any restriction : 1. syncronized 2. native 3. strictfp

    ![alt text](image-5.png)

8. While overriding, we can't reduce scope of access modifiers, but we can increase the scope.

    ![alt text](image-6.png)

    ``` java
    class P{
        public void m1(){ }
    }
    class C extends P{
        void m1(){ } // Compile-Time Error : m1() in C cannot override m1() in P, attempting to assign weaker access privileges was public
    }
    ```
    - **Internal Reason for this** : Everywhere the parent object is expected, the child object must also work safely. This is the Liskov Substitution Principle (LSP). Parent says method is public (accessible everywhere). Child reduces it to protected. Now the method may become inaccessible in some contexts. This breaks the contract promised by Parent. Polymorphism becomes unsafe.
9. If, child class method throws any checked exception, the parent class method should also throw the same checked exception or its parent compulsorily otherwise, we will get compile-time error. But there are no restrictions for unchecked exceptions.

    ``` java
    P : public void m1() throws Exception
    C : public void m1() // valid

    P : public void m1()
    C : public void m1() throws Exception // invalid

    P : public void m1() throws Exception
    C : public void m1() throws IOException // valid

    P : public void m1() throws IOException
    C : public void m1() throws Exception // invalid

    P : public void m1() throws IOException
    C : public void m1() throws FileNotFoundException, EOFException // valid

    P : public void m1() throws IOException
    C : public void m1() throws EOFException, InterruptedException // invalid
    // Compile-Time error : m1() in C cannot override m1() in P; overidden method does not throw java.lang.InteruuptedException

    P : public void m1() throws IOException
    C : public void m1() throws ArithmeticException, NullPointerException, ClassCastException // valid
    ```
    - **Internal Reason for this** : The caller writes the try–catch based on the parent method’s throws clause, so the child method must not throw any new checked exception that the caller is not catching. 
    - **Why no restriction for unchecked exceptions?**
        Because unchecked exceptions: occur at runtime, are not required to be handled,already considered programmer errors
#### OVERRIDING WITH RESPECT TO STATIC MODIFIER
1. We can't override a static method as non-static. Otherwise, we will get compile-time error.

    ``` java
    class P{
        public static void m1(){ }
    }
    class C extends P{
        public void m1(){ } // Compile-Time error : m1() in C cannot override m1() in P; overridden method is static
    }
    ```
2. We can't override a non-static method as static. Otherwise, we will get compile-time error.

    ``` java
    class P{
        public void m1(){ }
    }
    class C extends P{
        public static void m1(){ } // Compile-Time error : m1() in C cannot override m1() in P; overriding method is static
    }
    ```
3. If both parent and child class methods are static then, we won't get any compile-time error. It seems override concept applicable for static methods, but it is not overriding it is Method hiding.

    ``` java
    class P{
        public static void m1(){ 
            System.out.print("Parent");
        }
    }
    class C extends P{
        public static void m1(){ 
            System.out.print("Child");
        }
    }
    class Test{
        public static void main(String args[]){
            P p = new P();
            p.m1() // Parent

            C c = new C();
            c.m1(); // Child

            P p = new C();
            p.m1(); // Parent
        }
    }
    ```
    - If the methods in child and parent are non-static then it is called overriding. In this case, output would be
    ```Parent Child Child ```
    #### METHOD HIDING 
    All rules of method hiding are exactly same as overriding, except the following differences : 
    1. Both parent and child class methods should be static.
    2. Both parent and child class methods should be non-static.
    3. Compiler is responsible for method resolution based on reference type.
    4. JVM is always responsible for method resolution based on runtime object.
    5. It is also known as Compile-time polymorphism/ Static polymorphism/ Early binding
#### OVERRIDING WITH RESPECT TO VAR-ARGS METHOD

## MODULE 3
### STATIC CONTROL FLOW
### INSTANCE CONTROL FLOW
### CONSTRUCTORS
### COUPLING
### COHESION
### TYPE-CASTING