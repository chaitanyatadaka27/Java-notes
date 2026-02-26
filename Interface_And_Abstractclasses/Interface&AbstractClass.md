## INTERFACES
### INTRODUCTION
1. DEFINITION 1 : 
    - Any service requirement specification(SRS) is considered as an interface.
    - Example 1 : JDBC acts as requirement specfication to develop database driver. Database vendor is responsible to implement JDBC API.
    - Example 2 : Servlet API acts as requirement specification to develop web server. Web server vendor is responsible to implement Servlet API.
2. DEFINITION 2 : 
    - From client POV, An interface defines as the set of services what they are expecting.
    - From service provider POV, An interface defines the set of services what he is offering.
    - Hence, any contract between client and service provider is coonsidered as interface.
    - Example : Through Bank ATM GUI screen bank people are highlighting the set of services that they are offering, At the same time the same GUI represents the set of services what customer is expecting. Hence, this GUI screen acts as contract between customer and bank people.
3. DEFINITION 3 : 
    - Inside interface every method is always abstract. Hence, interface is considered as 100% pure abstract class.

### INTERFACE DECLARATION & IMPLEMENTATION
- Whenever we are implementing an interface for each and every method of that interface, we have to provide implementation otherwise we have to declare class as abstract.
- Then, next level child class is responsible to provide implementation.
- Every interface method is always public and abstract whether we are declaring or not. Hence, whenever we are implementing an interface method compulsory we should declare it as public. Otherwise we will get compile-time error
``` java
interface Interf{
    void m1();
    void m2();
}
abstract class Service implements Interf{
    public void m1(){}
}
class SubService extends Service{
    public void m2(){}
}
```
### EXTENDS VS IMPLEMENTS
**NOTE : extends > implements**
1. A class can extend only one class at a time.
2. An interface can extend any number of interfaces simultaneously.
    ``` java
    interface I1{

    }
    interface I2{

    }
    interface I3 extends I1,I2{ }
    ```
3. A class can implement any number of interfaces at a time.
    ``` java
    class A implements B, C, D{ }
    ```
4. A class can extend another class and can implement any number of interfaces simultaneously
    ``` java
    class A extends B implements C, D, E{ }
    ```
#### INVALID COMBINATIONS 
1. A class can extend any number of classes at a time. 
2. A class can implement only one interface at a time. 
3. An interface can extend only one interface at a time. 
4. An interface can implement any number of interfaces at a time.
5. A class can extend another class and can implement an interface but not both simultaneously.
### INTERFACE METHODS
1. Every method present inside interface is always public and abstract whether we are declaring or not.
2. PUBLIC  : To make this method available to every implementation class
3. ABSTRACT : Implementation class is responsible to provide implementation.
``` java
// The following method declarations are equal in interfaces
void m1();
public void m1();
abstract void m1();
public abstract void m1();
```
4. As every interface method is public and abstract we can't declare interfaces with following modifiers : 
    
        private protected static final synchronized strictfp native
### INTERFACE VARIABLES
1. An interface can contain variables. The main purpose is to define requirement level constants. Every interface variable is always **public final static**
2. PUBLIC : To make this variable available to every implementation class
3. STATIC : Without existing object, implementation class can access their variable.
4. FINAL : If one implementation class changes value, then remaining implementation classes will be effected. To restrict this every interface variable is always final whether we are declaring or not.
``` java
// The following variable declarations are equal
int x = 10;
public int x = 10;
static int x = 10;
final int x = 10;
public static int x = 10;
public final int x = 10;
static final int x = 10;
public static final int x = 10;
```
5. As, every interface variable is always public static final we can't declare with the following modifiers :

      private protected transient volatile
6. For interface variables we must initialize with a value at declaration otherwise we get compile-time error.

### INTERFACE NAMING CONFLICTS
##### 1. METHOD NAMING CONFLICTS : 
- CASE 1:
    - If 2 interfaces contains a method with same signature and same return type then, in the implementation class we have to provide implementation for only one method.
- CASE 2 :
    - If 2 methods contains same name but different arguments, then in implementation class we have to provide implementation for both methods. These methods act as overloaded methods.
    ``` java
        interface Left{
            public void m1();
        }
        interface Right{
            public void m1();
            public void m1(int i);
        }
        class A implements Left, Right{
            public void m1(){ // only 1 implementation of m1()
            }
            public void m1(int i){ // overloaded method
            }
        }
    ```
- CASE 3
    - If 2 interfaces contains a method with same signature but different return types, then it is impossible to implement both interfaces simultaneously (if return types are not co-variant)
    ``` java
    interface Left{
        public void m1();
    }
    interface Right{
        public int m1();
    }
    ```
##### 2. VARIABLE NAMING CONFLICTS :
- Two interfaces can contain a variable with same name and there may be a chance of variable naming conflicts but we can solve this problem by using interface names.
    ``` java
    interface Left{
        int x = 777;
    }
    interface Right{
        int x = 888;
    }
    class Test implements Left, Right{
        public static void main(String args[]){
            SOP(x); // ERROR : Reference to x is ambiguous
            SOP(Left.x); // VALID
            SOP(Right.x); // VALID
        }
    }
    ```
### MARKER INTERFACE
- If an interface doesn't contain any methods and by implementing that interface, If our object will get some ability such type of interfaces are called Marker interfaces/ Tag interfaces/ Ability interfaces.
- EXAMPLE : Serializable, Cloneable, RandomAccess, SingleThreadModel
- EXAMPLE 1 : By implementing Serializable interface, our objects can be saved to the file and can travel across the network.
- EXAMPLE 2 : By implementing Cloneable interface, ou objects are in a position to produce exactly duplicate cloned objects.
##### WITHOUT HAVING ANY METHODS HOW OBJECTS GET SOME ABILITY ?
- Internally, JVM is responsible to provide required ability.
##### WHY JVM IS PROVIDING REQUIRED ABILITY IN MARKER INTERFACES ?
- To reduce complexity of programming, and to make Java language as simple.
##### OUR OWN MARKER  
- Yes, but customization of JVM is required.
### ADAPTER CLASSES
- Adapter class is a simple java class, that implements an interface with only empty implementation of abstract methods.

![alt text](image.png)

- Implementing an interface, we are forced to implement all the methods present in the interface forcefully even though not required.
- The problem in this approach is it increases length of the code, and reduces readability.
- We can solve this problem using Adapter clsses.
- Instead of implementing interface, if we extend adapter class, we have to provide implementation to required methods and we are not responsible to provide implementation for each and every method of that interface. Hence, length of the code is reduced.
- EXAMPLE : 
    - We can develop a servlet in the following 3 ways :
        1. By implementing Servlet interface.
        2. By extending GenericServlet abstract class.
        3. By extending HttpServlet abstract class.
    - If we implement Servlet interface for each and every method of that interface we should provide implementation. It increases length of code and reduces readability.
    - Instead of implementing Servlet interface directly, If we extend GenericServlet we have to provide implementation for only service() method. For all remaining methods we are not required to provide implementation. More or less, GenericServlet class acts as an adapter class for Servlet.

**NOTE : Marker interfaces and adapter classes simplifies complexity of programming, And these are best utilities to the programmer. The programmer's life becomes simple.**
### INTERFACES VS ABSTRACT CLASS VS CONCRETE CLASS
1. If we don't know anything about implementation just we have requirement specification, then we should go for interface. Ex: Servlet
2. If we are talking about implementation but not completely (partial implementation) then we should go for abstract class. Ex: GenericServlet, HTTPServlet
3. If we are talking about implementation and ready to provide service we should go for concrete class. Ex: MyOwnServlet
### DIFFERENCES BETWEEN INTERFACES & ABSTRACT CLASSES
![alt text](image-1.png)

- Inside interface we can't declare static & instance blocks. Inside abstract classes we can declare static & instance blocks.
- Inside interfaces we can't declare Constructors. Inside abstract classes we can declare Constructors.
### CONCLUSIONS
1. We can't create objects for abstract class, but abstract class can contain constructor. What is the Use?

    Abstract class constructor will be executed whenever we are creating child class object, to perform initialization of child class object.

    **WITHOUT HAVING CONSTRUCTOR IN ABSTRACT CLASS : More code and code redundancy**
    ``` java
    abstract class Person{
        String name;
        int age;--------100 properties
    }
    class Student extends Person{
        int rollno;
        Student(String name, int age.....101 properties){
            this.name = name;
            this.age = age;-------100 properties are same
            this.rollno = rollno;// 1 property is different -> 101th
        }
    }
    Student stu = new Student(101 properties);

    class Teacher extends Person{
        String subject;
        Teacher(String name, int age----101 properties){
            this.name = name;
            this.age = age;----100 properties are same
            this.subject = subject; // 1 property is different ->101th
        }
    }
    Teacher t = new Teacher(101 properties);
    ```
    **WITH CONSTRUCTOR INSIDE ABSTRACT CLASS : Less code and less code redundanc**
    ``` java
    abstract class Person{
        String name;
        int age;------100 properties
        Person(String name, int age, -----100 properties){
            this.age = age;
            this.name = name;
            ---------100 properties
        } // This constructor works for every child object initialization
    }
    class Student extends Person{
        int rollno;
        Student(String name, int age...100 properties){
            super(100 properties);
            this.rollno = rollno;
        }
    }
    Student stu = new Student(100 properties);
    class Teacher extends Person{
        String subject;
        Teacher(String name, int age.....101 properties){
            super(100 properties)
            this.subject = subject; // 1 property is different ->101th
        }
    }
    Teacher t = new Teacher(101 properties);
    ```
2. Either directly or indirectly we can't create object for abstract class. Any way we can't create objects for abstract classes and interfaces. But abstract class can contain constructor but interface don't have constructor. Why?
    - The main purpose of constructor is to perform initialization for the instance variables. 
    - Abstract class can contain instance variables which are required for child object. To perform initialization of those instance variables consrtuctor is required for abstract class. 
    - Every variable present inside interface is always public static final whether we are declaring or not. And there is no chance of existing instance variable inside interface. Hence, constructor concept is not required for interface.
3. Whenever we are creating child class object, parent object won't be created just parent class constructor will be executed for the child object purpose only.
    ``` java
    class P{
        P(){
            SOP(this.hashCode()); //100
        }
    }
    class C extends P{
        C(){
            SOP(this.hashCode()); //100
        }
    }
    class Test{
        public static void main(String argsp[]){
            C c = new C();
            SOP(c.hashCode()); //100
        }
    }
    ```
4. Inside interface, every method is always abstract and we can take only abstract methods in abstract class also, Then what is the difference between interface and abstract class. Is it possible to replace interface with abstract class?
    - We can replace interface with abstract class, but it is not a good programming practice. This is something like recruiting IAS office for Sweeping activity. If everything is abstract then it is highly recommended to go with interfaces.
    - APPROACH 1 : While extending abstract class it is not possible to extend any other class, and Hence we are missing inheritance benefit. 
    - In this case Object creation is costly
    ``` java
    abstract class X{
    }
    class Test extends X{
    }
    Test t = new Test(); // 2 mins for object creation--> parent class constructor gets called
    ```
    - APPROACH 2 : While implementing interface we can extend some other class, Hence we won't miss any inheritance benefit. 
    - In this case object creation is not costly.
    ``` java
    interface X{
    }
    class Test implements X{
    }
    Test t = new Test(); // 2 secs because there is no parent class constructor
    ```