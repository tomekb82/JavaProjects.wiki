## Dziedziczenie prototypowe

### podstawy

- tylko funkcje mają prototyp

        function Person(){};

        Person.prototype

        {
            constructor: function Person(){}
        }

- każda funkcje posiada obiekt prototype

Array.prorotype = {}

- przeszukiwanie: sprawdzanie czy na obiekcie jest metoda, jeżeli nie to sprawdzamy czy jest w prototype

- łańcuch prototypów: Object.prototype -> Array, Number, String, Function,Boolean,Date,RegExp

- sprawdz obiekt arr 

        dir(arr), dir(Array.prototype), dir(Object.prototype) 

- arr.consructor === Array, metoda contructor wyszukiwana w prototypue (tutaj w Array), wowołujemy na konretnym utworzonym obiekcie arr a nie np. na obiekcie Array

- Array.prototype - dostepne na funkcjch, na konstruktorze, 

- ([]).__proto__ - jeżeli chcemy do prototypu odwołać się na utworzonym już obiekcie instancji

        ([]).__proto__ === Array.prototype === ([]).constructor.prototype === Object.getPrototypeOf(arr)


- sprawdzenie czy obiekt jest prototypem innego obiektu

        Array.prototype.isPrototypeOf(arr)

### tworzenie własnych konstruktorów

- funkcje używane jako konstruktory/klasy piszemy z wielkiej litery

**tylko na funkcji możesz użyć operatora 'new'**

**po wywołaniu operatora new na funkcji zawsze zwracany jest 'object'**

        function Person(){   // funkcja, tylko na funkcji możesz użyć operatora new
        }
        
        var person1 = new Person(); // typeof person1  -> object

- zapis właściwości do obiektu

        function Person(imie, nazwisko){
            this.imie = imie;
            this.nazwisko = nazwisko;
        }

        var person1 = new Person("Jan", "Kowalski");

- sprawdzenie typu obiektu

        person1 instanceof Person
        [] instanceof Array


### korzystanie z prototypu

- warto wynosić wspólne funkcje do prototypu aby oszczędzać zajętość miejsca dla obiektów

- przypisanie metody do prototypu, tylko raz definiujemy funkcję w pamięci

        Person.prototype.sayHello(){
          return this.firstName;
        }


### dziedziczenie wielokrotne





