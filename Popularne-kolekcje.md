W najprostszym ujęciu kolekcje to obiekty, które pozwalają na grupowanie innych obiektów podobnie jak tablice. Jednak w odróżnieniu do tablic, kolekcje zapewniają więcej funkcjonalności i wygody.

Kolekcje dostępne w bibliotece standardowej Javy są tzw. *typami generycznymi*, które nie będą w tej sekcji omawiane dokładnie. W dużym skrócie, przy deklaracji zmiennej, która ma być kolekcją podajemy, jakiego typu obiekty owa kolekcja będzie zawierać:

```java
NazwaKolekcji<TypDanych> nazwaZmiennej = new NazwaKolekcji<>();
```

Typem zmiennej jest `NazwaKolekcji`, natomiast nawiasach trójkątnych `<>` podajemy, jakie obiekty kolekcja będzie zawierać.

Więcej o kolekcjach znajdziecie [**tutaj**](https://www.samouczekprogramisty.pl/kolekcje-w-jezyku-java/)

Przykład z życia:

```java
ArrayList<String> lista = new ArrayList<>();
```

## List

> [filmik](https://www.youtube.com/watch?v=oaaPjaeZcgs&list=PLcr3jxpNXo4Gh_WCkEK992cxERXaQp-57&index=15) o listach

Listy (`List<>`) na pierwszy rzut oka bardzo są podobne do tablic, jednak są dużo wygodniejsze w użyciu. Popularnym typem listy jest `ArrayList<>`, którego będę w dalszych przykładach używać:

```java
List<String> names = new ArrayList<>();  // deklaracja listy
```

### Dodawanie i usuwanie elementów

Listy nie posiadają stałego rozmiaru, tzn. mogą się *rozrastać* i *kurczyć* w zależności od potrzeb. Możemy do nich swobodnie dodawać i usuwać z nich elementy:

```java
// dodanie elementów do listy  
names.add("Mateusz");  
names.add("Paulina");  
names.add("Jakub");  
names.add("Gosia");  
names.add("Jakub");

// usuwanie elementów z listy  
names.remove("Jakub");
```

Listy można też bez dodatkowych kombinacji czy dodatkowych modułów wypisać na ekran

```java
System.out.println(names);
```

```
[Mateusz, Paulina, Jakub, Gosia, Jakub]
```

### Pobieranie elementów z listy

Podobnie jak w przypadku tablic, z list można pobierać elementy bazując na indeksach, również zaczynając od `0`. Służy do tego metoda `get()`:

```java
// pobieranie elementów z listy  
String firstName = names.get(0);  // tak jak w przypadaku tablic liczymy od 0  
String secondName = names.get(1);  
  
System.out.println("Pierwsze imie to " + firstName);  
System.out.println("Drugie imie to " + secondName);
```

### Sprawdzenie, czy element znajduje się w liście

Do sprawdzenie, czy podany obiekt znajduje sie w liście służy metoda `contains()`

```java
// sprawdzenie czy element znajduje się w liście  
boolean isZbyszek = names.contains("Zbyszek");  
boolean isGosia = names.contains("Gosia");  
  
System.out.println("Czy Zbyszek jest: " + isZbyszek);  
System.out.println("Czy Gosia jest: " + isGosia);  
  
String name = "Paulina";  
if (names.contains(name)) {  
    System.out.println(name + " znajduje sie na liscie");  
} else {  
    System.out.println(name + " nie znajduje sie na liscie");  
}
```

### Inne wybrane metody

Sortowanie listy:

```java
// sortowanie listy  
Collections.sort(names);
```

Czy lista jest pusta?

```java
// sprawdzenie czy lista jest pusta  
boolean czyPusta = names.isEmpty();  
System.out.println("Czy lista jest pusta? " + czyPusta);
```

Wyczyszczenie zawartości listy:

```java
// wyczyszczenie listy  
names.clear();
```

## Set

> [filmik](https://www.youtube.com/watch?v=wXWoKTeb0iQ&list=PLcr3jxpNXo4Gh_WCkEK992cxERXaQp-57&index=15) o `Set<>`

Inną popularną kolekcją jest `Set<>`. Set to dosłownie *zbiór*. W odróżnieniu od typu `List<>` jego elementy nie są indeksowane (brak metody `get()`). Można powiedzieć, że jest to taki luźny worek na dane. Ważną cechą zbioru jest to, że nie zawiera on powtórzeń - nie ma w nim dwóch takich samych elementów, co w liście było jak najbardziej dopuszczalne.

> Popularnym przykładem zmiennej typu `Set<>` jest `HashSet<>`

```java
Set<String> namesSet = new HashSet<>();  // deklaracja
  
System.out.println(namesSet);  // brak powtórzeń
```

### Dodawanie elementów do zbioru

Aby dodać element do zbioru, należy użyć metody `add()`:

```java
// dodawanie elementów do zbioru  
namesSet.add("Paulina");  
namesSet.add("Mateusz");  
namesSet.add("Jakub");  
namesSet.add("Gosia");  
namesSet.add("Jakub");  // to powtórzenie zostanie zignorowane, będzie tylko 1 Jakub
namesSet.add("Domminik");

System.out.println(namesSet);  // brak powtórzeń
```

```
[Jakub, Domminik, Paulina, Mateusz, Gosia]
```

### Usuwanie elementów ze zbioru

Do usuwania elementów ze zbioru służy - a jakże by inaczej - metoda `remove()`:

```java
// usuwanie elementów ze zbioru  
namesSet.remove("Mateusz");  
```

### Inne wybrane metody

Czy zbiór zawiera dany obiekt?

```java
// sprawdzenie czy zbiór zawiera taki obiekt  
if (namesSet.contains("Jakub")) {  
    System.out.println("Jakub znajduje sie w zbiorze");  
} else {  
    System.out.println("Jakub nie znajduje sie w zbiorze");  
}
```

Czyszczenie zbioru

```java
// wyczyszczenie zbioru  
namesSet.clear();
```

## HashMap

> [filmik](https://www.youtube.com/watch?v=RVHaf-z7SbA&list=PLcr3jxpNXo4Gh_WCkEK992cxERXaQp-57&index=17) o `HashMap<>`

Typ `Map<>` (tutaj konkretnie `HashMap<>`) jest bardzo ciekawym i przydatnym typem danych. Elementy w mapie są przechowywane w postaci `klucz-wartość`. Ten typ jest zbliżony do słowników w języku Python. Do wartości nie odwołujemy się poprzez indeksy tak jak w przypadku listy, a poprzez *klucz* - podobnie jak do szafki czy do drzwi wejściowych. Klucze są unikatowe, ponieważ stanowią dostęp do danych, natomiast wartości mogą już się powtarzać.

Deklaracja mapy wygląda tak, jak poniżej. W nawiasach trójkątnych `<>` podajemy rozdzielone przecinkiem dwa typy: jeden dla klucza, drugi dla wartości.

```java
Map<String, String> whoWhatColor = new HashMap<>();
```

Można w ten sposób np. przyporządkować do osoby jego wiek, do adresu domu listę mieszkańców itp.

### Dodawanie elementów do mapy

Do dodawania danych do mapy służy metoda `put()`, której przekazujemy klucz oraz wartość dla tego klucza

```java
// dodawanie elementów do mapy  
whoWhatColor.put("Gosia", "różowy");  
whoWhatColor.put("Jakub", "niebieski");  
whoWhatColor.put("Mateusz", "fioletowy");  
whoWhatColor.put("Paulina", "czerwony");  
  
System.out.println(whoWhatColor);
```

Za pomocą tej metody można również zmienić wartość pod danym kluczem, np.:

```java
whoWhatColor.put("Paulina", "czarny");  

System.out.println(whoWhatColor);
```

### Pobieranie danych z mapy

#### Pobranie wartości

Mapy podobnie jak listy posiadają metodę `get()`, jednak nie przekazujemy jej indeksu tylko klucz. W ten sposób pobieramy wartość, która jest do niego przypiasna.

```java
String mateuszHasColor = whoWhatColor.get("Mateusz");
```

Istnieje także metoda `getOrDefault()`, przyjmująca dwie wartości: klucz i tzw. wartość domyślną. Działa następująco:

- jeśli w mapie istnieje element z danym kluczem - zwróci wartość przypisaną do tego klucza
- w przeciwnym wypadku doda do mapy element pod tym kluczem przypisując mu daną wartość domyślną, a następnie tę wartość zwraca

```java
var unknownPersonColor = whoWhatColor.getOrDefault("Andrzej", "szary");
```

#### Pobranie zbioru kluczy

Z mapy możemy wyodrębnić same klucze w postaci zbioru za pomocą metody `keySet()`:

```java
var keys = whoWhatColor.keySet();  
  
System.out.println("Keys: " + keys);
```

#### Pobranie wszystkich wartości

Z mapy możemy wyodrębnić same wartości w postaci zbioru za pomocą metody `values()`:

```java
var values = whoWhatColor.values();  
  
System.out.println("Values: " + values);
```

### Sprawdzanie, czy dany klucz istnieje

Aby sprawdzić, czy w mapie istnieje element z zadanym kluczem, należy użyć metody `containsKey()`:

```java
// czy mapa zawiera klucz?  
if (whoWhatColor.containsKey("Maciej")) {  
    System.out.println(whoWhatColor.get("Maciej"));  
} else {  
    whoWhatColor.put("Maciej", "zielony");  
}
```

### Iterowanie po mapie

```java
// iterowanie po mapie 
for (var person : whoWhatColor.keySet()) {  
    System.out.println(person + " lubi kolor " + whoWhatColor.get(person));  
}  

// lub

for (Map.Entry<String, String> personWithColor : whoWhatColor.entrySet()) {  
    System.out.println(personWithColor.getKey() + " lubi kolor " + personWithColor.getValue());  
}
```