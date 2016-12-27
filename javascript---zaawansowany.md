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

- **nie odwołuj się do właściwości obiektu zaczynających się od "_" - to właściwości prywatne**

        this._name = "";

- metoda **reduce** na tablicy - obliczenie sumy wartości

        arr.reduce(function(preVal, val){
            return preVal + val;
        })

- przykład dziedziczenia - "pożyczenie konstruktora"

        function Rectangle(sideLengths){
          Shape.call(this, [sideLengths[0], sideLengths[1], sideLengths[0], sideLengths[1]]; // przekaż tablicę do obiektu Shape, this wskazuje na Rectangle
        }

- dodanie dziedziczenia metod - tworzymy nowy obiekt

        Rectangle.prototype = Object.create(Shape.prototype); 

### metoda .toString()

- każdy obiekt w js ma metode toString()

        ([1,2]).toString()

- implementacja

        Shape.prototypr.toString = function(){
            return "[object + " this._name + "]";
        }


### rozszerzania wbudowanych obiektów

- generalnie nie powinniśm rozszerzać wbudowanych obiektów, bo możemy zaskoczyć innych ze dodaliśmy nową funkcjonalność do bazówki

        Nodelist.prototype.forEach = function(callback){
            for(var i=0; i < this.length; i++){
                callback(this[i]);
            }
        }
       
        var elems = document.querySelector("li");
        elems.forEach(function(elem){
            elem.style.color = '#ff0000'
        });

### operator 'in' oraz meroda 'hasOwnProperty'

- sprawdzenie czy w jakimś obiekcie istnieje jakaś właściwość/metoda

        if("firstName" in person){...}

- jeżeli właściwości obiektu są oznaczone jako **nonenumerable** - nie są wyśwetlane w pętli for-in po właściwościach obiektu

        for(var key in person){}

- metoda zwraca tylko własne obiekty bez tych z prototypu

        if(person.hasOwnProperty(key)){}


### problemy z THIS

- zabezpieczenie przed brakiem 'new'

        function Shape(params){
            if(!(this instanceof Shape){
                return new Shape(params);
            }
        }


### metody .call oraz .apply

- metody dostępne na każdej funkcji (zdefiniowane w Function)

- call - możemy 'pożyczać' funkcje dostępne gdzieś indziej

- wywołanie call() bez parametrów wywołuje na obiekcie globalnym

        sayHello() === sayHello.call();

- wywołanie call() - nie trzeba definiowac metody w obiekcie, mozna ja wywolac przez call() na tym obiekcie

        function sayHello(text){
            return text + this.firstName;
        }

        var person = {
            firstName = "ala;

        }
    
        sayHello.call(person, "witaj");
       
- pożyczamy metodę forEach z Array na pseudo-tablicy, wykonujemy na obiekcie elems, funkcja forEach przyjmuje jako parametr funkcje wiec ja przekazujemy

        Array.prototype.forEach.call(elems, function(elem){
            elem.styl.color = red;
        });     

lub krócej ale trochę mnie wydajnie

        [].forEach.call(elems, function(elem){
            elem.styl.color = red;
        });   

- funkcja apply() - różni się od call() tym, że 2 i kolejnymi parametrami nie są parametry ale ich tablica, przyjmuje this oraz tablicę z parametrami

        sum.apply(this, [2,3,4])  <---> sum.call(this, 2,3,4)

- call i apply wykonują funkcje

### metoda .bind

- dostępna dla funkcji, podobnie jak dla call jako pierwszy parametr przekazujemy this

- nie wykonuje od razu funkcji jak call/apply ale zwraca nową kopię funkcji przypisanę do hello,
której możemy przypisać paramtery

        var hello = sayHello.bind(person, "witaj")

i wywołanie:

        hello();

lub 
        var hello = sayHello.bind(person);

i wywołanie - można w ten sposób przekazać parametr

        hello("witaj");

- można samemu napisać funckę bind: ma zwracać funkcję, po jej wywołaniu wywołuje funkcję podaną jako parametr, jako parametry podajemy tez obiekt i parametry wywołania funkcji

        function bind(fn, obj){

            var args = Array.prototype.slice.call(arguments, 2); // pożyczamy metodę slice z Array

            return function(){

                fn.apply(obj, args);
            };        
        }

        var hello2 = bind(sayHello, person, "witaj");


## Domknięcia (closures)

- funkcje mają dostęp do zmiennych tam gdzie zostały zdefiniowane, a nie tam gdzie są wywoływane

- przykład: nie ma dostępu do zmiennej counter poza funkcją fireXTimes

        function fireXtimes(fn, x){

            var counter = 0;

            if(++counter > x){
                throw new Error("Przekroczono max liczbe wywolan");
            }else{
                fn(counter);
            }
        }

        var fire3times = fireXtimes(function(c){
            console.log("Wywołan po raz " + c);
        }, 3);

        fire3times();
        fire3times();
        fire3times();
        fire3times();

### prywatność w js

- realizowana przez domknięcie - zamknięcie sekcji w funkcji anonimowej

        var person = (function(){
             var _firstName = "tomek" // zmienna prywatne, lokalne

            return {  // zwracamy obiekt z funkcji (wzorzec MODEL)
                getName: function(){
                    return _firstName;
                },
                setName: function(firstName){
                    _firstName = firstName || _firstName;
                }
            }
        })();

- kolejny przykład tylko z obiektem - nie można tutaj zastosować metody w prototypie bo trzeba by użyć THIS do odwołania się do właściwości obiektu (prototyp nie ma dostępu do zmiennych!)


**metoda musi być zapisana na stałe w obiekcie a nie w prototypie (ograniczenie w js jeśli chodzi o hermetyzacje w js)**

        function Person(firstName, lastName){
            var _firstName = firstName,    // zmienne bez THIS
                _lastName = lastName;

            this.getName = function(){
                return _firstName + " " + _lastName;
            }; 
        }


## JSON

- zmiana na JSON (wysyłamy na serwer)

        var personJson = JSON.stringify(person)

- formatowanie - dodaj ilość wcięć

        var personJson = JSON.stringify(person, null, 4)

- **json nie przenosi funkcji**

- konwersja do obiektu JS

        var person2 = JSON.parse(personJson)

### serializacja/deseralizacja obiektów

- definicja funkcji okreslającej co i jak chcemy serializowac

        JSON.stringify(person, function(k,v){
             
            if(k[0] === "_"){ // nie chcemy serializowac zmiennych prywatnuch
                return undefined;
            }
            if(v instanceof RegExp){
               return v.source;
            }
            return v;
        })}

- dodanie do prototypu metody toJSON

        RegExp.prototype.toJSON = function(){
          return this.source;
        }

- parsowanie daty

        JSON.parse(personJson, function(k,v){
            if(k="birthday"){
               return new Date(Data.parse(v));
            }
            if(k="zip"){
                return new RegExp(v);
             }
            return v;
        });


## AJAX

### HTTP

 - statusy :

1xxx -informacyjne

2xxx - statusy operacji

3xxx - przekierowania 

4xxx błędy po stronie klienta

5xxx - błędy po stronie serwera


### Ajax

- obiekt w przeglądarce pozwalający ASYNCHRONICZNIE wysyłać i odbierać żądania do serwera

- asynchronicznie - nie blokuje serwera od wykonywania innych operacji

- zalety: 

nie trzeba przeładowywać całej strony, wysyłamy doserwera tylko konkretnych informacji - oszczędzamy pasmo sieciowe

wczytujemy dane tylko wtedy gdy są potrzebne (lazy-loading), np. załadowanie zakładek tylko jeżeli potrzebne


### Same origin policy && Cors

- **Same origin policy** - reguła tego samego pochodzenie (protokół + host + port), blokuje witryny z innego pochodzenia

w iframe osadzamy inne strony (link do fb, youtube) - strona z innego serwera

        <iframe id="fb">

        fb.contentWindow
        fb.contentDocument

nie pozwala wysłać AJAX do innych domen

- **CORS** - technika pozwalajaca obejsc mechanizm 'Same origin policy', dzieki czemu możemy wysyłac zapytania AJAX do innych domen, osadzać fonty przez @font-face

-- serwer odsyła nagłówek 'Access-Control-Allow-Origin: *'

- zmieniamy na iframie

        document.domain = "domena.com";

### wysyłanie żądania

        var xhr = new XMLHyypRequest();
        
        xhr.readyState // 0 - unsent, 1 - opened, 2 - headers received, 3 - loading, 4 - done

        xhr.open("GET", "o-nas.html", true); // otwarcie połączenia

        xhr.send(null);

        xhr.response

### obsluga zdarzeń  

- rejestrujemy między xhr open i send

        xhr.onreadystatechange = function(e){
            
            if(this.readyState === 4 && this.status === 200){
                console.log(this.reponse);
            }
        }

- inne zdarzenia

        xhr.onloadstart
        xhr.onprogress
        xhr.onabort
        xhr.onerror
        xkr.onload
        xhr.ontimeout
        xhr.onloadend


### wysyłanie danych

- żądanie POST

        <form action = "" method = "POST">

do xhr trzeba dodać nagłówki

        xhr.setRequestHeader("Content-Type", "application/x-www-form-urlencoded); // nie wolno ustawiac jezeli korzystasz z FormData
        xhr.send("firstName=Ala&lastname=Kowalska");    //lepiej przez FormData

- obiekt FormData - dodajemy dane

        var data = new FormData();
        data.append("firstName", "jan");
        data.append("lastName", "kowalski");
        xhr.send(data);

** NIE TRZEBA wyedy dodawac nagłowka Content-Type **


### śledzenie postępu      

- html
        <progress id="download" max="100" value="0"> </progress>

- zdarzenie  - interesują nas 2 właściwości: loaded/ total

śledzenie pobierania

        xhr.onprogress = function(e){
            if(e.lengthComputable){
                var percent = (e.loaded/ e.total) * 100;

                dprogress.value = percent;
            }
        }


lub śledzenie wysyłania

        xhr.upload.onprogress = function(e){
             if(e.lengthComputable){
                var percent = (e.loaded/ e.total) * 100;

                uprogress.value = percent;
             }
        } 

### biblioteka Ajax


## Ciasteczka (cookies)

- to male pliki tekstowe przechowywane po stronie klienta i wysylane do serwera z kazdym zadaniem HTTP

- powstale bo HTTP jest bezstanowy - serwer nie moze okreslic czy kolejne zadania pochodza z tej samej przegladarki

- naglowek: Set-Cookie - ustawiany przez serwer, przegladarka wie ze ma ustawic sobie cookie

- limit rozmiaru: 4kB

- mechanizm ciasteczek wykorzystywany glownie do weryfikacji zalogowania uzytkownika w systemie (serwer wie czy user zostal zalogowany, przechowuje ciastko w bazie danych o powiazuje z uzytkownikiem)

- serwer zwykle ustawia ciasteczka (czasami tylko klient), serwer ustawia nagłówek 'Set-Cookie'

- pobieranie ciasteczek z js

        document.cookie

- ustawianie ciasteczek

        function setCookie(name, value, days, path, domain, secure){
            if(!navigator.cookieEnabled) return;
            
            var e = encodeURIComponent;

            var cookie = e(name) + "=" + e(value);

            if(typeof days === "number"){
                var date = new Date();

                date.setTime(date.getTime() + days*1000*60*60*24);

                cookie += "; expires=" + date.toGMTString();
            }
            if(path){
               cookie += = "; path=" + path;
            }
            if(domain){
               cookie += = "; domain=" + domain;
            }
            if(secure){
               cookie += = "; secure;";
            }


            return cookie;
        }

        setCookie("fistName", "Jan");


- odczytywanie ciasteczek

        function getCookie(name){
            if(!document.cookie) return null;

            var arr = document.cookie.split(/; */),
                cookies = {};

           arr.forEach(function(cookie){
               cookie = cookie.split("=");
               cookies[cookie[0]] = decodeURIComponent(cookie[1]);
           });

           return cookies[name] || null;
        }

- local storage - lepszy sposob na zapis danych klienta (po stronie klienta), jezeli nie ma potrzeby wyslac ich za kazdym razem do serwera


## Strict mode

- użycie

         "use strict";

- uruchomienie innych reguł poprawności kodu js, dodaje większe bezpieczeństwo kodu js

- nie są przypisywane domyślnie zmienne do window, 
        
## Minifikacja i konkatenacja skryptów

- www: jscompress.com

- automatycznie: grunt

## Lintery

- testowanie zgodności poprawności kodu js

- www: www.jslint.com

- lepsze narzędzie: jshint.com  - nie jest tak restrykcyjne jak jslint

## Delegacja zdarzeń DOM

-  dodanie zdarzenia do artykułu (el.nadrzędnego) zamiast do paragrafów(dzieci), bo będzie problem z podpinaniem zdarzeń bo element paragrafu nie został jeszcze dodany - dlatego ważne jest delegowanie zdarzeń 

- obiekt musi istnieć w momencie przypisywania zdarzeń 

- delegowanie zdarzen: 

1) optymalizacja (nie trzeba dodawac zdarazen dla wszystkich elementow) , 

2)wykonywanie zdarzenia do elementów nieisntiejacych w momencie przypisywanie zdarzenia:


## Triki

### największy element tablicy

        var max = Math.max.apply(this, numbers);

### konwersja obiektów tablico-podobnych na tablice

        var args = Array.prototype.slice.call(arguments, 0);

### sprawdzenie czy jakiś element znajduje się w innym elemencie w drzewie DOM

        div.constains(p)

### ładowanie obrazków w tle

// todo: przepisac przyklad

### wyłączanie arkusza stylów

- dodanie id'ka do 

        <link .... id="theme">

        var theme = document.query...
        button.onclick = function(){
             theme.setAttribute("disabled", "disabled");
             // theme.setAttribute("media", "none");
        };


### Wysyłanie informacji bez użycia AJAX 

- przesyłanie danych przez obrazek - żądanie GET do serwera

        var resolution = windom.screen.width + "x" + window.screen.height


### wyświetlanie powiadomień w tytule strony

### tworzenie kopii obiektu

        var personCopy = JSON.parse(JSON.stringify(person));

### kodowanie base64

- uzycie

        var encoded = window.btoa(str);
        var decoded = window.atob(encoded);

**jezeli dodajemy jakies parametry w stringu url zawszeu uzywaj funkcji encodeURIComponent()**

### usuwanie elementu tablicy

- uzycie - modyfikuje, nie zwraca zmodyfikowanej tablicy

        arr.splice(1,1)

        function removeElem(arr,i){
            arr.aplice(i,1);
        }

        removeElem(arr,2)
        
        


