## JAVA SOURCE FILE STRUCTURE
1. A java program can contain any number of classes, but only one public class. The name of the public class must be the same as the name of the java source file, otherwise it will give a compile time error. Same goes with interfaces.

2. Compilation creates separate .class files for each class in the source file. At runtime, JVM executes only the class you explicitly run, and that class must contain a valid main() method. If the chosen class has no main() or the class name is wrong, the JVM throws an error.
    ```java 
        // Durga.java
        class A{
            public static void main(String[] args) {
                System.out.println("A class main method");
            }
        }
        class B{
            public static void main(String[] args) {
                System.out.println("B class main method");
            }
        }
        class C
        {
        }

    // javac Durga.java --> 3 .class files will be generated A.class, B.class and C.class

    // java A --> will print "A class main method"

    // java B --> will print "B class main method"

    // java C --> will give "No main method found in class C" error because C class doesn't have main method --> Exception in thread "main" java.lang.NoSuchMethodError: main

    // java Durga --> will give "Could not find or load main class Durga" error because Durga class is not public and it doesn't have main method ---> Exception in thread "main" java.lang.NoClassDefFoundError: Durga
    ```
### IMPORT STATEMENT
- The import statement is used to bring other classes and packages into the current class. It must be the first statement in the source file, before any class or interface definitions. If you try to place it after a class definition, it will result in a compile-time error.

    ```java
        // Durga.java
        import java.util.*; // valid import statement

        class A{
            public static void main(String[] args) {
                System.out.println("A class main method");
            }
        }

        import java.io.*; // invalid import statement, will cause compile-time error
    ```
- TYPES OF IMPORT STATEMENTS :
    1. Explicit import : It is used to import a specific class from a package. For example, `import java.util.ArrayList;` imports only the ArrayList class from the java.util package.
    2. Implicit import : It is used to import all the classes from a package. For example, `import java.util.*;` imports all the classes from the java.util package.

    NOTE : Recommended to use explicit import statements instead of implicit import statements to avoid naming conflicts and improve code readability.

- AMBIGUITY CASE
    ```java
        // Durga.java
        import java.util.*; // imports all classes from java.util package
        import java.sql.*; // imports all classes from java.sql package

        class A{
            public static void main(String[] args) {
                // Ambiguous reference to List class, as both java.util and java.sql packages have a List class

                Date d = new Date(); // Compile-time error due to ambiguity --> Reference to Date is ambiguous, both java.util and java.sql packages have a Date class
            }
        }
    ```

- PRIORITY of import statements :
    1. Explicit imports are processed first.
    2. Then, the current package is searched for the class.
    3. Finally, implicit imports are processed.

- **NOTE** : All classes and interfaces present in the imported package are by default available, but not the sub-packages. For example, if you import `java.util.*;`, you can use classes like ArrayList, HashMap, etc., but you cannot directly access classes in sub-packages like `java.util.concurrent` without an explicit import statement for that sub-package.

- DEFAULT CASE : `import java.lang.*;` and default package(Current working directory) are implicitly imported in every java program.

- DIFFERENCE BETWEEN C AND JAVA IMPORTS :
   - In C, the #include directive is used to include header files, which typically contain declarations of functions and macros. The preprocessor replaces the #include directive with the contents of the specified header file before compilation. 

   - In contrast, Java's import statement allows you to access classes and packages without needing to include their source code directly. It simply tells the compiler where to find the classes you want to use, without copying their contents into your source file.

- STATIC IMPORT
    - According to SUN microsystems, static import is a feature that allows you to access static members (fields and methods) of a class directly without qualifying them with the class name. It is introduced in Java 5 and is used to improve code readability by reducing the need for class name qualification when accessing static members.

    - But according to world wide programming experts, usage of static imports creates confusion and ambiguity in the code, as it can lead to naming conflicts and make it difficult to determine which class a static member belongs to. Therefore, it is generally recommended to avoid using static imports in Java programming.

- EXPLAIN ABOUT SOP STATEMENT
    - out is a static member hence we can access it using System class but whenever we are writing static import it is not required to use class name and we can directly access out.
    ``` java
        class System{
            static PrintStream out;
            void println(){}  // System.out.println()
        }
    ```
- PRIORITY OF STATIC MEMBERS WHILE RESOLVING
    1. Current class static memebers.
    2. Explicit static imports.
    3. Implicit static imports.
    ``` java
        // Durga.java
        import static java.lang.Integer;
        import static java.lang.Number;
        class Durga{
            static int MAX_VALUE = 10; // current class static member

            public static void main(String[] args) {
                System.out.println(MAX_VALUE); // will print 10, as current class static member has highest priority
            }
        }
    ```

### PACKAGE STATEMENT
- It is an encapsulation mechanism to group related classes and interfaces into a single unit.
- EXAMPLE 1 : All classes and interfaces required for DB operations can be grouped into a package named `java.sql`.

## CLASS LEVEL MODIFIERS
Whenever we are writing our own classes, we have to provide some information about the class to JVM, like :
- Whether this class can be accessible from anywhere or not.
- Whether child class creation is allowed or not.
- Whether object creation is allowed or not.

We can specify this information using class level modifiers.

- The only applicable modifiers for top level classes are **public, default, final, abstract and strictfp**.
- But for inner classes, applicable modifiers are **public, private,static, protected, default, final, abstract and strictfp**.
### ACCESS SPECIFIERS VS ACCESS MODIFIERS
1. **public, private, protected and default** are access specifiers, which are used to specify the accessibility of classes, methods and variables.
2. **final, abstract and strictfp** are access modifiers, which are used to specify the behavior of classes, methods and variables.
3. **NOTE** : This rule is applicable for old language versions like C++, In java all are considered as access modifiers. There is no word like access specifier in java.
### 1. PUBLIC CLASSES :
- If a class is declared as public, then we can access that class from anywhere.
- We can create child classes for public classes and we can also create objects for public classes.
- We can access a public class from outside the package by using the fully qualified name of the class. For example, if we have a public class named `MyClass` in a package named `com.example`, we can access it from outside the package using `com.example.MyClass`.
### 2. DEFAULT CLASSES :
- If a class is declared without any access modifier, then it is called default class.
-  We can access default class only within the same package. We cannot access default class from outside the package.
- Default access is also known as package-level/ package-private access.
### 3. FINAL :
- Final modifier is applied for classes, variables, methods.
- **Final methods**: 
    - If a method is declared as final, then it cannot be overridden by any subclass. 
    - This is useful when you want to prevent modification of a method's behavior in subclasses.
- **Final classes**: 
    - If a class is declared as final, we can't extend the functionality of that class. 
    - We can't create child classes for that class. This is useful when you want to prevent inheritance and ensure that the class's behavior remains unchanged.
- **Final variables**: 
    - If a variable is declared as final, then its value cannot be changed once it is initialized. 
    - This is useful when you want to create constants or ensure that a variable's value remains constant throughout the program.
- **NOTE** : Every method in a final class is implicitly final, so we cannot override any method of a final class. Variables of a final class need not be final.

- ADVANTAGES OF FINAL CLASSES :
    1. Final classes are more secure because they cannot be extended and modified by other classes. We can provide unique implementations.
    2. Final classes are faster than non-final classes because the JVM can optimize the code for final classes.
- DISADVANTAGES OF FINAL CLASSES :
    1. We are missing key benefits of OOPS concepts like inheritance (final classes) and polymorphism (final methods), which are the core features of object-oriented programming.
    2. If there is no specific requirement to make a class final, it is generally recommended to avoid using the final modifier.
### 4. ABSTRACT :
- Abstract modifier is applied for classes and methods, not for variables.
- **Abstract methods**: 
    - If a method is declared as abstract, then it does not have a body and must be implemented by the subclasses. This is useful when you want to define a common interface for a group of related classes.

    ``` java
    public abstract void m1(); // abstract method, no body
    public abstract void m2(){} // invalid abstract method, cannot have a body
    ```
    - If we declare an abstract method in parent class, then the child class must compulsorily override that method, otherwise it will give compile time error. This is because abstract methods are meant to be overridden by subclasses to provide specific implementations.
    - **NOTE** : Abstract method never talks about implementation, if any modifier talks about implementation then it forms illegal combination with abstract modifier.
    - ILLEGAL COMNBINATION OF MODIFIERS WITH ABSTRACT :
        1. Abstract and final --> ERROR : Illegal combination of modifiers : abstract and final 
        2. Abstract and private 
        3. Abstract and static
        4. Abstract and synchronized
        5. Abstract and native
        6. Abstract and strictfp --> method level illegal
- **Abstract classes**: 
    - For any java class, if we are not allowed to create objects due to partial implementation, then we can declare that class as abstract.
    - For abstract classes, instantiation is not possible.
    #### Abstract class and abstract method relationship :
    - If a class contains at least one abstract method, then that class must be declared as abstract. 
    - This is because the presence of an abstract method indicates that the class is incomplete and cannot be instantiated on its own.
    - Even though class doesn't contain any abstract method, we can declare that class as abstract, but it is not mandatory. 
    - This is useful when you want to prevent instantiation of a class that is meant to be a base class for other classes.
    - EXAMPLE 1 : **HTTPServlet** class is an abstract class that doesn't contain any abstract method, but it is declared as abstract to prevent instantiation and to provide a base class for creating specific types of servlets.
    - EXAMPLE 2 : **Adapter class** is recommended to be declared as abstract, even though it doesn't contain any abstract method, to prevent instantiation and to provide a base class for creating specific types of adapters.
    ``` java
        class P{
            public abstract void m1();
            // ERROR : P is not abstract and does not override abstract method m1() in P
        }
    ```
    - If we are extending abstract class, then for each and every abstract method of parent class, we must provide implementation otherwise we have to declare child class as abstract.
    ``` java
        abstract class P{
            public abstract void m1();
            public abstract void m2();
        }
        class C extends P{
            public void m1(){} // compile-time error, as m2() is not implemented
        }
    ```
    - In this case, next level child class is responsible to provide implementation for remaining abstract methods of parent class.
    ``` java
        abstract class P{
            public abstract void m1();
            public abstract void m2();
        }
        abstract class C extends P{
            public void m1(){}
        }
        class D extends C{
            public void m2(){} // no compile-time error, as m2() is implemented
        }
    ```
    #### ABSTRACT VS FINAL
    - Abstract methods compulsory we should override in child classes, to provide implementation and final methods cannot be overridden in child classes, to prevent modification of method's behavior in subclasses.
    - Abstract classes can be extended by other classes to provide implementation, while final classes cannot be extended.
    - Hence, final-abstract combination is not possible, as they have opposite meanings.
    - **NOTE : Abstract class can contain final methods, but final class cannot contain abstract methods.**
- Highly recommended to use abstract keyword because it promotes OOPs concepts like abstraction, polymorphism and inheritance.
### 5. STRICTFP :
- Introduced in java 1.2V, We can use strictfp for classes and methods, but not for variables.
- Usually, the result of floating point arithmetic may vary from platform to platform, If we want platform independent results for floating point arithmetic, then we can declare the class or method as strictfp. 
- This is useful when you want to ensure that your floating-point calculations produce the same results on all platforms.
- **strictfp method**:
    - If a method is declared as strictfp, then all floating-point calculations within that method follow the IEEE 754 standard for floating-point arithmetic, to get platform independent results.
    - abstract method never talks about implementation, whereas strictfp method talks about implementation, hence strictfp and abstract combination is illegal for methods.
- **strictfp class**:
    - If a class is declared as strictfp, then all **concrete methods** in that class follow the IEEE 754 standard for floating-point arithmetic, to get platform independent results.
    - We can declare an abstract class as strictfp, but all concrete methods of that class will follow the IEEE 754 standard for floating-point arithmetic, to get platform independent results. Hence, strictfp and abstract combination is legal for classes.

## MEMBER LEVEL/ VARIABLE LEVEL MODIFIERS
### 1. PUBLIC
- If a member is declared as public, then we can access that member from anywhere only if the corresponding class should be visible in that scope.
- Before checking member visibility, we need to check class visibility. If the class is not visible in that scope, then we cannot access that member even if it is declared as public.
``` java
    // Durga.java
    package com.example;

    class MyClass {
        public int myPublicVariable; // public member variable

        public void myPublicMethod() { // public member method
            System.out.println("This is a public method.");
        }
    }
```
``` java
    // Main.java
    package com.test;

    import com.example.MyClass;

    public class Main {
        public static void main(String[] args) {
            MyClass obj = new MyClass(); // Compile-time error, as MyClass is not visible in this scope
            obj.myPublicVariable = 10; // Cannot access myPublicVariable, as MyClass is not visible
            obj.myPublicMethod(); // Cannot access myPublicMethod(), as MyClass is not visible
        }
    }
```
### 2. DEFAULT
- If a member is declared as default, then we can access that member only within the same package. We cannot access default members from outside the package.
- Hence, default access is also known as package-level/package-private access.
### 3. PRIVATE
- If a member is declared as private, then we can access that member only within the same class. We cannot access private members from outside the class.
- Hence, private access is also known as class-level access.
- **PRIVATE VS ABSTRACT**
    - Abstract methods should be available to the child classes for providing implementation, whereas private methods are not available to the child classes. Hence, abstract and private combination is illegal for methods.
### 4. PROTECTED (most misunderstood modifier)
- If a member is declared as protected, then we can access that member within the same package and also from outside the package but through inheritance only. 
- We cannot access protected members from outside the package without inheritance.
- **protected = default + inheritance**
``` java
package pack1;
public class A{
    protected void m1(){
        System.out.println("This is a protected method in class A.");
    }
}
class B extends A{
    public static void main(String[] args) {
        A a = new A();
        a.m1(); //valid
        B b = new B();
        b.m1(); // valid
        A a = new B()
    }
} 
```
``` java
package pack2;
import pack1.A;
class C extends A{
    public static void main(String[] args) {
        A a = new A();
        a.m1(); // invalid, as we can't access protected members from parent reference variable 
        C c = new C();
        c.m1(); // valid
        A a = new C();
        a.m1(); // invalid
    }
}
```
**NOTE : We can access protected members within the current package anywhere, either by using parent reference or child reference, But we can use protected members from outside the package only through inheritance and by using child reference variable. Parent reference cannot be used to access protected members from outside the package.**
``` java
package pack3;
import pack1.A;
class C extends A{

}
class D extends C{
    public static void main(String args[]){
        A a = new A();
        a.m1(); // invalid
        C c = new C();
        c.m1(); // invalid
        D d = new D();
        d.m1(); // valid
        A a = new C();
        a.m1(); // invalid
        A a = new D();
        a.m1(); // invalid
        C c = new D();
        c.m1(); // invalid
    }
}
```
**NOTE : We can access protected members only in child classes outside the package, and we should use that child class reference only. From D if we want to access we should use D class reference only.**

### SUMMARY
![alt text](image.png)

- Priority order  : **private < default < protected < public**
- Recommended modifier for data member/variable is private and recommended modifier for methods is public.
## FINAL VARIABLES
1. FINAL INSTANCE VARIABLES :
- If the value of a variable is varied from object to object such type of variables are called, instance variables.
- For every object, a separate copy of instance variable will be created in the memory. Hence, we can assign different values to instance variables for different objects.
- For instance variables, we are not required to initialize them explicitly, because they will be initialized with default values by JVM. 
- If we declare an instance variable as final, then we must initialize that variable explicitly, otherwise it will give compile time error.
- **RULE** : Must initialize final instance variables before constructor completion. We can initialize final instance variables in either of the following ways :
    1. We can initialize final instance variables at the time of declaration.
    ```java
        class A{
            final int x = 10; // initialized at the time of declaration
        }
    ```
    2. We can initialize final instance variables inside the constructor.
    ```java
        class A{
            final int x;
            A(){
                x = 10; // initialized inside the constructor
            }
        }
    ```
    3. We can initialize final instance variables inside an instance block or static block.
    ```java
        class A{
            final int x;
            // static 
            {
                x = 10; // initialized inside an instance block
            }
        }
    ```
## LOCAL VARIABLES
- Sometimes, to meet temporary requirements of the programmer, we have to declare variables inside a method, block or constructor. Such type of variables are called local variables/ automatic variables.
- For local variables, JVM wont provide any default values, compulsory we should perform initialization explicitly before using that local variable. If we are not using then, it is not required to perform initialization for local variable. 
- Even though local variable is final, before using only we have to perform initialization, if we are not using then it is not required to perform initialization even though it is final.
- The only applicable modifier for local variable is, **final**, by mistake if we are trying to apply any other modifier then we will get a compile-time error.
``` java
    class Test{
        public static void main(String args[]){
            public int x = 10; //invalid
            private int c = 10; //invalid
            protected int x = 10; //invalid;
            static int x = 10; //invalid;
            transient int x = 10; //invalid;
            volatile int x = 10; //invalid;

            final int x; // valid
        }
    }
```
- If we are not declaring any modifier by default it is default, but this rule is applicable only for instance and static variables but not for local variables.
- Formal parameters simply acts as local variables of that method, Hence we can declare formal parameters as final. If formal parameters are declared as final, then within the method we can't perform reassignment.
``` java
    class Test{
        public static void main(String args[]){
            m1(10, 20);
        }
        public static void m1(final int x, int y){
            x = 100; // COMPILE TIME ERROR : Can't modify final formal params.
            y = 100;
        }
    }
```
## STATIC MODIFIER
- Static is a modifier applicable for methods and variables but not for classes.
- We can't declare top level class with static modifer, but we can declare inner class as static (Static Nested classes)
- In the case of instance variables, for every object a separate copy will be created but in the case of static variables a single copy will be created at class level and shared by every object of that class.
``` java
    class Test{
        static int x = 10;
        int y = 20;
        public static void main(String args[]){
            Test t1 = new Test();
            t1.x = 888;
            t1.y = 999;
            Test t2 = new Test();
            System.out.println(t2.x + "," + t2.y) // 888 , 20 
        } 
    }
```
- We can't access instance members directly from static area, but we can access from instance area directly. We can access static members from both instance and static areas directly.
``` java
    class Test{
        int X = 10;
        static int Y = 10;
        public void m1(){
            SOP(X); // valid
            SOP(Y); // valid
        }
        public static void m2(){
            SOP(X); // invalid -> non-static variable cannot be referenced from a static context
            SOP(Y); // valid
        }
    }
```
- CASE 1 : Overloading concept applicable for static methods including main(), but JVM always calls String[] args method only. Other overloaded method we have to call like a normal method call.
- CASE 2 : Inheritance concept is applicable for static methods including main(). Hence, while executing if child doesn't contain main method then parent class main() will be executed.
- CASE 3 : It seems overriding is applicable for static methods, but it is not overriding and it is method hiding.
- **NOTE** : For static methods overloading, inheritance is applicable but overriding is not applicable. But instead of overriding method hiding concept is applicable.
``` java
    class P{
        public static void main(String args[]){
            SOP("Parent main");
        }
    }
    class C extends P{
        public static void main(String args[]){
            SOP("Child main");
        }
    }
```
#### WHEN SHOULD WE GO FOR STATIC METHODS OR INSTANCE METHODS:
    - Inside method implementation, if we are using atleast one instance variable then that method talks about a particular object. Hence, we should declare method as instance method.
    - Inside method implementation, if we are not using any instance variable then this method is no where related to a particular object. Hence, we have to declare such type of method as static method irrespective of whether we are using static variables or not.
- For static methods, implementation should be available, whereas abstract methods dont have any implementation. Therefore, abstract-static combination is illegale for methods.

## SYNCHRONIZED MODIFIER (dog & biryani)
- Synchronized modifier is applicable only for methods and blocks but not for classes and variables.
- If multiple thread trying to operate simultaneously on the same object, then there may be a chance of **Data inconsistency problem**. This is called **Race condition**. We can overcome this problem using synchronized keyword.
- If a method or block declared as synchronized, then at a time only one thread is allowed to execute that method or block, so that Data inconsistency problem is solved.
- But the main disadvantage of synchronized is it increases waiting time of threads, and creates performance problems. Hence, if there is no specific requirement then it is not recommended to use synchronized keyword.
- synchronized method should have implementation, whereas abstract method don't have any implementation. Hence, abstract-synchronized keyword is illegal combination of modifiers for methods.

## NATIVE MODIFIER
- Native is the modifier applicable only for the methods. We can't apply it anywhere other than methods. It is method-specific modifier.
- The methods which are implemented in non-java (C/C++) are called native methods/ foreign methods.
- The main objectives of native keyword are 
    1. To improve performance of the system.
    2. To achieve machine/memory level communication.
    3. To use already existing legacy non-java code.
- Pseudocode to use native keyword in java
    1. Load native libraries.
    2. Declare a native method.
    3. Invoke a native method.

    ``` java
        class Native{
            static{
                System.loadLibrary("<native library path>")
            }
            public native void M1();
        }
        
        class Client{
            public static void main(String args[]){
                Native n = new Native();
                n.M1();
            }
        }
    ```
- For native methods implementation is already available in old languages like C,C++. We are not responsible for providingi implementation. So, it ends with ;. Otherwise, gives a compiler error : native methods cannot have a body.
- For native methods, implementation is already available in old languages, but for abstract methods implementation should'nt be available. Hence, we can't declare a native method as abstract (illegal combination for methods). 
- We can't declare native method as strictfp, because there is no guarantee that, old languages may follow IEEE 754 standard. Hence, native-strictfp is an illegal combination for methods.
- ADVANTAGE : improved performance
- DISADVANTAGE : It breaks platform independent nature of java.

## TRANSIENT MODIFIER
- Transient is a modifier applicable only for variables.
- We can use transient keyword in serialization context.
- At the time of serialization, if we don't want to save a value of particular variable to meet security constraint then we should declare that variable as transient. 
- At the time of serialization, JVM ignores original value of transient variables and saves default values. Hence, transient means not to serialize.

![alt text](image-1.png)

## VOLATILE MODIFIER
- Volatile is a modifier applicable only for variables.
- If a value of a variable keeps on changing by multiple threads, then there may be a chance of Data inconsistency problem. We can solve this using volatile modifier.
- If a variable declared as volatile, then for every thread JVM will create a separate local copy. 
- Every modification performed by the thread will take place in locak copy. So that there is no effect on remaining threads.
- The main advantage of volatile keyoword is we can overcome data inconsistency problem.
- The main disadvantage of volatile keyword is creating and maintaining a separate copy for every thread, increases complexity of programming and creates performance problems. Hence, if there is no specific requirement then it is not recommended to use volatile keyword.
- Final variable means the value never changes, whereas volatile variable means it keeps on changing. Hence, volatile-final is illegal combination for variables.
#### CHATGPT 
- volatile is applicable only for variables.
- It provides visibility guarantee between threads.
- Changes to a volatile variable by one thread are immediately visible to other threads.
- It does not provide atomicity.
- It is mainly used for status flags and simple state sharing.
- For compound operations, synchronization or atomic classes should be used.

### SUMMARY TABLE
![alt text](image-2.png)
