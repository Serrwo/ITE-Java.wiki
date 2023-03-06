Tablice pozwalają na przechowywanie wielu elementów tego samego typu (tak jak w C++ czy innych językach programowania). Deklaracja tablicy może wyglądać tak:

```java
int[] numbers = {1, 2, 3, 4};  
int[] numbers2 = new int[]{1, 2 ,3, 4};  
int[] numbers3 = new int[4];
```

Tak jak w przypadku tablic w wielu innych językach programowania, w tym C++ tablice indeksujemy od `0`.

Poniżej zostało przedstawione podstawowe *przejście* po elementach tablicy:

```java
int[] liczby = {1, 2, 3, 4};  // deklaracja i inicjalizacja tablicy
  
for(int i = 0; i < liczby.length; i++) {  
    System.out.println(liczby[i]);  
}  
  
for(int liczba : liczby) {  // pętla for each
    System.out.println(liczba);  
}  
```

Tablicę w *ładny* sposób można też wypisać używając metody `Arrays.toString`, jednak najpierw należy ją zaimportować do programu:

```java
import java.util.Arrays;
```

Przykładowe użycie wygląda tak:

```java
System.out.println(Arrays.toString(liczby));  // [1, 2, 3, 4]
```

Warto sobie przejrzeć jaką jeszcze inną pomocną funkcjonalność związaną z tablicami zawiera moduł `Arrays`.