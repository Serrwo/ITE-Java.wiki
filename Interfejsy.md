Po dokładniejsze wyjaśnienia odwiedź źródło: [Baeldung - interfejsy](https://www.baeldung.com/java-interfaces)

## Czym jest interfejs
W Javie, interfejs jest typem abstrakcyjnym mogącym zawierać: 
* nagłówki metod
* metody statyczne
* domyślną implementacje metod
* zmienne stałe

Są one używane do osiągnięcia abstrakcji i polimorfizmu a także 

```java
<modyfikator-dostępu> interface <nazwa-interfejsu> {
    //Stałe i metody
}
```

Jedna klasa może implementować wiele interfejsów
```java
public interface Engine {
    
}
public interface Wheel {
    
}

public class Car implements Engine, Wheel {
    
}
```

Za pomocą interfejsu możemy zainicjować instancję klasy która go implementuje. W takim przypadku z klasy będziemy mogli wywołać tylko metody zadeklarowane w interfejsie.

```java
public interface SampleInterface {
    void printHelloWorld();
}

public class SampleClass implements SampleInterface {

    @Override
    public void printHelloWorld() {
        System.out.println("Hello world");
    }

    public void printGoodbyeWorld() {
        System.out.println("Goodbye world");
    }
}

public void run() {
    SampleInterface sampleClass = new SampleClass();
    
    sampleClass.printHelloWorld(); //Output: Hello world 
    sampleClass.printGoodbyeWorld(); // Output: error: Cannot resolve method 'printGoodbyeWorld' in 'SampleInterface'
}
```

## Rozszerzenie interfejsu
Interfejs może dziedziczyć po innym interfejsie, wystarczy że na końcu deklaracji interfejsu dodamy słowo kluczowe **extends**. W takim przypadku wszystkie metody z interfejsu dziedzicznego będą dostępne w interfejsie dziedziczącym.
```java
public interface Tire {
    void rip();
}
public interface Wheel extends Tire {
    void spin();
}

public class Car implements Wheel {

    @Override
    public void rip() {
        System.out.println("Oops...");
    }
    @Override
    public void spin() {
        System.out.println("Spinning...");
    }
}
```

## Nagłówki funkcji
Pierwszym rodzajem typów jakie mogą się znaleźć w interfejsach, są nagłówki metod. Wymuszają one na klasie która implementuje dany interfejs ich implementacje.
```java
public interface Engine {
    void drive();
}

public class Car implements Engine {

    @Override
    public void drive() {
        System.out.println("Driving");
    }
}
```

## Funkcje statyczne
Jeśli w interfejsie metodę oznaczymy słowem statycznym **static** to jej stanie się ona niemożliwa do nadpisanie przez klasy które implementują interfejs w którym się znajduje. Metoda statyczna musi zawierać ciało i może być wywołana bezpośrednio z interfejsu.

```java
public interface Valid {

    static void isTrue (boolean condition) {
        if(condition) {
            System.out.println("Condition is true");
        } else {
            System.out.println("Condition is false");
        }
    }
}

public void main(String[] args) {
    Valid.isTrue(true);
}
```

## Stałe zmienne
Wszystkie zmienne zadeklarowane w interfejsie są stałe i nie da się ich zmienić.
```java
public interface Car {
    int maxSpeed = 100;
}
public void run() {
    int maxSpeed = Car.maxSpeed;
    System.out.println("Max speed is " + maxSpeed + "km/h"); //Output: Max speed is 100 km/h 
}
```

## Domyślna implementacja funkcji
Jeśli w interfejsie metodę oznaczymy słowem statycznym **default** to jej implementacja w klasie która implementuje dany interfejs jest możliwa, ale nie wymagana. Jeżeli klasa nadpisze metodę domyślną to będzie ona wywołana, jeżeli nie, to wywołana będzie domyślna implementacja zawarta w interfejsie.

```java
public interface Printer {
    default void print() {
        System.out.println("Printing...");
    }
}

public class HpPrinter implements Printer {
}

public class CanonPrinter implements Printer {
    @Override
    public void print() {
        System.out.println("Custom printing...");
    }
}

public void run() {
    HpPrinter hpPrinter = new HpPrinter();
    CanonPrinter canonPrinter = new CanonPrinter();

    hpPrinter.print(); //Output: Printing...
    canonPrinter.print(); //Output: Custom printing...
}
```