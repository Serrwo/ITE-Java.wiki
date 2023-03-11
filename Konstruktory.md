* Autor: [Jan Napieralski](https://github.com/R3VANEK)
* Ostatnia data aktualizacji: 11.03.2023
* Materiały pomocnicze
   - https://www.w3schools.com/java/java_constructors.asp
   - https://www.geeksforgeeks.org/constructors-in-java/
   - https://www.youtube.com/watch?v=pgBk8HC7jbU
   - https://www.youtube.com/watch?v=lhf8gaUx4yU

## Leniwy programista

Jeżeli czytaliście mój wpis o klasach, to pewnie ten kod wydaje wam się znajomy:
```Java

    class Student{
        String name;
        int index_number;
        int age;
        double grade;
    }


    Student st1 = new Student();
    Student st2 = new Student();

    st1.name = "Jan Kowalski";
    st1.index_number = 273036;
    st1.age = 20;
    st1.grade = 3.5;

    st1.name = "Agata Wolkowska";
    st1.index_number = 304509;
    st1.age = 19;
    st1.grade = 4.75;
```

Co my tutaj mamy? Na razie nic nowego, zapisujemy przepis na obiekty w formie klasy **Student** i tworzymy jej dwie instancje (czyli inaczej tworzymy obiekty, jeśli jeszcze nie przyzwyczailiście się do tego słówka)

Zauważcie, że tak naprawdę żeby powiedzieć coś konkretnego o obiekcie tej klasy, muszę ręcznie przypisać jej wszystkie atrybuty (zmienne w klasie ```name, index_number, age, grade```). Na dwa obiekty zajmuje mi to aż 8 linijek, a im dalej w nasz programik tym to się staje coraz bardziej upierdliwe. Dobry programista, to leniwy programista, zróbmy coś co ułatwi nam życie!

## Czym jest konstruktor

Z poprzedniej notatki o metodach, dowiedzieliście się, że klasy mogą mieć swoje własne funkcje, na przykład:

```Java
    class Student{
        String name;
        int index_number;
        int age;
        double grade;

        public void drinkBeer(String beerName){
            System.out.println("pije właśnie " + beerName);
        }
    }

    Student st1 = new Student();
    st1.drinkBeer("Żywiec Jasne");
```

takich funkcji używamy (przeważnie) na konkretnych obiektach tej klasy, w końcu to konkretny student pije piwo

**Konstruktor** jest właśnie taką specjalną metodą, którą możemy zadeklarować w naszej klasie. Oto jak wygląda:

```Java

 class Student{
        String name;
        int index_number;
        int age;
        double grade;

        public Student(String givenName){
            this.name = givenName;
        }
    }


    Student st1 = new Student("Ben Dover");
```

Konstruktor jest metodą, która wykona się zaraz przy tworzeniu obiektu naszej klasy. Możemy do niego podać takie parametry, jakie uważamy za niezbędne dla naszego obiektu. Dla powyższego przykładu, uznałem, że każdy student powinien mieć imię, więc wymuszam zaraz przy tworzeniu obiektu podanie ```String givenName```

Taki givenName przypisuje do naszego właśnie tworzonego obiektu słówkiem kluczowym ```this```

Zobaczcie, że zastąpiłem sobie zgrabnie takie linijki:
```Java
    Student st1 = new Student();
    st1.name = "Ben Dover"
```


tylko taką:
```Java
    Student st1 = new Student("Ben Dover");
```

Całkiem fajne, prawda? Pamiętajcie, jesteśmy leniwi, zaoszczędźmy jeszcze więcej pisania kodu. Powiedzmy konstruktorowi, że chcemy by każdy obiekt naszej klasy **Student** miał od razu podane imię, indeks, wiek i stopień:
```Java

 class Student{
        String name;
        int index_number;
        int age;
        double grade;

        public Student(String givenName, int index_number, int age, double grade){
            this.name = givenName;
            this.index_number = index_number;
            this.age = age;
            this.grade = grade;
        }
    }


    Student st1 = new Student("Ben Dover", 273036, 20, 3.5);
```


## Walidacja, walidacja i jeszcze raz walidacja

Jeżeli dokładnie przeczytaliście przykłady to możecie się w zasadzie zastanowić "No dobra, ale wszystko to, żeby tylko oszczędzić sobie pisania kodu? Nie ma jeszcze jakichś zastosowań"? Otóż są!

Na pewno się ze mną zgodzicie, że nie możemy podać dowolnej liczby jako średnią ocen studenta. Chciałbym zobaczyć kogoś takiego, kto ma średnią 53.5 lub -2.0. Kiedy piszemy długi program, możemy się ze zmęczenia pomylić i napisać takiego byka:
```Java
    Student st1 = new Student("Ben Dover", 273036123, 0, -3.5);
```

Możemy się przed tym uchronić właśnie w konstruktorze:
```Java

 class Student{
        String name;
        int index_number;
        int age;
        double grade;

        public Student(String givenName, int index_number, int age, double grade){
            this.name = givenName;
            this.index_number = index_number;

            if(age > 0){
                this.age = age;
            }
            else{
                System.out.println("Nie za młody jesteś?");
            }

            if(grade < 2.0){
                this.grade = 2.0;
            }
            else if (grade > 5.5){
                this.grade = 5.5;
            }
            else{
                this.grade = grade;
            }
        }
    }
```

Teraz mamy jakiś automatyczny sposób na walidację naszych nowych obiektów, uchroni nas to przed jakimiś głupotkami w kodzie

## Przeciążanie konstruktorów
Jak zwykłe metody w klasach, również konstrukory można przeciążać. Jeśli nie zapamiętaliście z poprzedniej notatki, czym jest przeciążanie, to pokażę to na przykładzie:
```Java
 class Student{
        String name;
        int index_number;
        int age;
        double grade;

        public void drinkBeer(String beerName){
            System.out.println("Pije właśnie " + beerName);
        }

        public void drinkBeer(String beerName, int beerNumber){
            Systemout.println("Wypiłem właśnie " + String.valueOf(beerNumber) + " sztuk " + beerName);
        }
    }

    Student st1 = new Student();
    st1.drinkBeer("Tyskie Jasne");
    st1.drinkBeer("Captain Jack", 3);
```

Pomimo, że mamy dwie tak samo nazywające się metody ```drinkBeer``` to przyjmują one różne parametry i printują nam też coś zupełnie innego. Można powiedzieć, że na podstawie podanych parametrów możemy zmeniać jej zachowanie!

To samo można zrobić z konstruktorami:
```Java 
    class Student{
        String name;
        int index_number;
        int age;
        double grade;

        public Student(String givenName, int index_number, int age, double grade){
            this.name = givenName;
            this.index_number = index_number;
            if(age > 0){
                this.age = age;
            }
            
            this.grade = grade;
        }

        public Student(String givenName){
            this.name = givenName;
        }
    }

    Student st1 = new Student("Ben Dover");
    Student st2 = new Student("Hugh Jass", 273037, 19, 3.0);
```

To jakie parametry podamy przy tworzeniu obiektu determinuje to, jakiego konstruktora użyjemy, tego prostego, czy z walidacją wieku



## Złote zasady do zapamiętania

Żeby konstruktor był konstruktorem trzeba:
1. Przejść do interesującej nas klasy :white_check_mark:
2. Dodać metodę o nazwie **dokładnie takiej samej, co klasa** :white_check_mark:
3. Powiedzieć, że jest ona ```public``` :white_check_mark:
4. Użyć słówka ```this``` do przypisywania właśnie  tworzonemu obiektowi wartości podanego argumentu konstruktora :white_check_mark:


```Java

    class SampleClass{
        int sampleAttribute;

        public SampleClass(int param){
            // twoja logika, walidacja etc.
            this.sampleAttribute = param;
        }
    }
```

## Słowniczek pojęć do notatki
- **Deklaracja**: zdefiniowanie, napisanie klasy lub struktury w której opisujemy jak będą wyglądały konkretne obiekty
- **Inicjalizacja**: utworzenie obiektu danej klasy, struktury
- **Atrybut**: zmienna w klasie/strukturze. Dla podanego przykładu ```Student``` posiada 4 atrybuty: ```name, index_number, age, grade```. Każdy obiekt o tym typie będzie miał w sobie i dla siebie unikalne wartości tych zmiennych
- **Metoda**: funkcja zadeklarowana w klasie, zwykle wywoływana, używana przez obiekt tej klasy