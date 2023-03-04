* Autor: [Dominik Pokrzywa](https://github.com/Serrwo)
* Ostatnia data aktualizacji: 04.03.2023
* Materiały pomocnicze
   - https://www.baeldung.com/java-inheritance

## Spis treści
* [Czym jest dziedziczenie](#czym-jest-dziedziczenie)
* [Konstruktor](#konstruktor)

## Czym jest dziedziczenie
Dziedziczenie jest z jednym podstawowym pojęciem jeżeli chodzi o programowania obiektowe, pozwala ono na ponowne użycie istniejącego kodu oraz rozbudowanie istniejących już typów o nowe pola i metody.

W Javie **nie** występuje dziedziczenie wielokrotne, oznacza to, że pojedyncza klasa może dziedziczyć tylko po jednej klasie. 
Aby określić jakaś klasa dziedziczy po innej musimy użyć słowa kluczowego `extends`
```java
<modyfikator-dostępu> class <nazwa-klasy-dziedziczącej> extends <nazwa-klasy-bazowej> {
}
```

W momencie w którym klasa `a` dziedziczy po klasie `b` ma ona dostęp do wszystkich pól oraz metod które klasa bazowa (klasa `b`) zawiera.
W takim przypadku klasa `a` jest klasą dziedziczącą, klasa `b` jest natomiast klasą bazową 

Aby w klasie dziedziczącej odnieść się do pola lub metody znajdującej się w klasie bazowej musimy użyć słowa kluczowego `super` (nie jest ono wymagane)
```java
super.name;
```
Oznacza to również że wszystkie pola oznaczone w klasie bazowej jako `public` będą też dostępne z poziomu klasy dziedziczącej.
```java
public class Car {
    public String name;
    public String color;
    public void describe() {
        System.out.println("Car " + name + "is " + color);
    }
}

public class SportCar extends Car {
    public void drive() {
        System.out.println("Driving " + super.name);
    }
}

public void run() {
    SportCar sportCar = new SportCar();
    sportCar.name = "Ferrari SF90";
    sportCar.color = "red";

    sportCar.describe(); //Output: Car Ferrari SF90 is red
    sportCar.drive();
}
```

## Konstruktor
Jeżeli klasa bazowa posiada konstruktor który przyjmuje przynajmniej jeden argument to klasa która po nim dziedziczy musi posiadać konstruktor który przekaże parametry do klasy bazowej, możemy to osiągnąć również słowem kluczowym `super`
```java
public class SuperClass {
    private final String name;
    private final int age;

    public SuperClass(String name, int age) {
        this.name = name;
        this.age = age;
    }
}
public class ChildClass extends SuperClass {

    public ChildClass(String name, int age) {
        super(name, age);
    }

    public ChildClass() {
        super("Adam", 31);   
    }
}
```

## Nadpisywanie metod
Czasami może wystąpić sytuacja w której będziemy chcieli rozszerzyć lub nawet całkowicie zmienić logikę metody z klasy bazowej. Jest to możliwe dla metod zadeklarowanych jako publiczne (public) lub chronionych (protected). Należy przy tym pamiętać że nie możemy zmienić przy tym nazwy ani listy argumentów przyjmowanych przez tą metodę. Aby nadpisać metodę z klasy bazowej wystarczy że metodę o tej samej nazwie i z tymi samymi parametrami należy oznaczyć adnotacją `@Override`

```java
public class SuperClass {

    protected int sum;

    public void printHelloWorld() {
        System.out.println("Hello world.");
    }

    public void addValues(int a, int b) {
        sum = a + b;
    }
}

public class ExtendedClass extends SuperClass {

    @Override
    public void printHelloWorld() {
        System.out.println("This is overridden hello world.");
    }

    @Override
    public void addValues(int a, int b) {
        super.addValues(a, b);
        System.out.println("Addition result is: " + super.sum);
    }
}

public void run() {
    SuperClass superClass = new SuperClass();
    ExtendedClass extendedClass = new ExtendedClass();

    superClass.printHelloWorld(); //Output: Hello world.
    extendedClass.printHelloWorld(); //Output: This is overridden hello world.

    extendedClass.addValues(1,3); //Output: Addition result is: 4
}
```