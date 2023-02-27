Po dokładniejsze wyjaśnienia odwiedź źródło: [Baeldung - metody](https://www.baeldung.com/java-methods)

## Syntax
W Javie definicja metody składa się z:
* modyfikatora dostępu (opcjonalne)
* zwracana wartość (wymagane)
* nazwa (wymagane)
* lista parametrów (opcjonalne)
* lista wyrzucanych wyjątków (opcjonalne)
* ciało metody (opcjonalne)

```java
<modyfikator-dostępu> <zwracana-wartość> <nazwa> (<lista-parametrów>) throws <wyrzucane-wyjątki> {

}

//Przykładowa metoda
private String print(String content) throws RuntimeException {
    System.out.printIn(content);
}
```

## Wywoływanie metod
W Javie możemy wywołać funkcję ze stworzonej instancji chyba że jest ona zadeklarowana jako statyczna, wtedy istnieje możliwość wywołania jej z klasy bez jej uprzedniej instancjonowania 
```java
public class SampleClass {
    public void print(String value) {
        System.out.println(value);
    }

    public static void printHelloWorld() {
        System.out.println("Hello world");
    }
}

public void run() {
    SampleClass sampleClass = new SampleClass();
    sampleClass.print("Hello world.");
    
    SampleClass.printHelloWorld();
}
```

## Przeciążenie metod 
W Javie przeciążenia metod polega na tworzeniu wielu metod o tej samej nazwie różniącej się listą przekazywanych parametrów
```java
public void print(int value) {
    System.out.println(value);
}

public void print(String value) {
    System.out.println(value);
}
```