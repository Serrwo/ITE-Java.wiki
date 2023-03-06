W skrócie zmienne typów prymitywnych przechowują proste dane. Mamy typy takie jak:

- `byte`
- `char`
- `short`
- `int`
- `long`
- `float`
- `double`
- `boolean` (`true` albo `false`)

Jedyną nieznaczną nowością w stosunku języka C++ jest `byte` (aczkolwiek w C++ mamy typ `uint8_t` więc trochę bez różnicy) oraz to że typ logiczny nazywa się `boolean` a nie `bool`

```java
byte bajt = 0x69;  
char znak = 'a';  
short malaLiczbaCalkowita = 420;  
int liczbaCalkowita = 69420;  
long wiekszaLiczbaCalkowita = 692137420l;  
float zmiennoprzecinkowa = 123.456f;  // trzeba dodać na końcu f aby zaznaczyć, że to float a nie double  
double podwojnaPrecyzja = 123.456;  
boolean prawda = true;  
boolean falsz = false;
```

Na tych typach operacje przeprowadzamy tak jak w języku C++

W Javie mamy również klasy, które stanowią opakowanie (*wrapper*) dla typów prymitywnych dodając im obiektowej funkcjonalności. Przykładowo wrapperem dla typu `int` jest klasa `Integer`. Tych klas należy używać w przypadku typów generycznych, takich jak *kolekcje*

> Warto zajrzeć na stronę [W3Schools - Java Wrapper Classes](https://www.w3schools.com/java/java_wrapper_classes.asp)