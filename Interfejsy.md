### Interfejsy - informacje ogólne
## Czym jest interfejs
W Javie, interfejs jest typem abstrakcyjnym zawierającym metody i stałe zmienne.

```
<modyfikator-dostępu> interface <nazwa-interfejsu> {
    //Stałe i metody
}
```

## Nagłówki funkcji
Pierwszym rodzajem typów jakie mogą się znaleźć w interfejsach, są nagłówki metod. Wymuszają one na klasie która implementuje dany interfejs ich implementacje.
```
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

```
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


## Domyślna implementacja funkcji
Jeśli w interfejsie metodę oznaczymy słowem statycznym **default** to jej implementacja w klasie która implementuje dany interfejs jest możliwa, ale nie wymagana. Jeżeli klasa nadpisze metodę domyślną to będzie ona możliwa do wywołania w klasie która ją nadpisała, jeżeli nie to wywołana będzie domyślna implementacja zawarta w interfejsie.

```
```