## dokumentacja

https://developer.mozilla.org/pl/docs/Web/JavaScript/Referencje/Obiekty/Array

## podstawy

- zawsze dodawaj **var** przed nazwa zmiennej (inaczej globalna)

- porównywanie wartości oraz **typu**: '==="

- **typeof** imie

## pętle

- for-in

`for(var key in person){`

`  console.log(key + ": " + person[key]);`

`}`

## obiekty

- odwołania: `person.lastname` lub `person[lastname]`

- przypisanie `person.lastname = "ee";`

- usuwanie właściwości obiektów:  `delete person.age;`

- przekazywanie obiektów przez referencje: `var person2 = person; person2.age = changed_value;`

- funkcje obiektów: `var person = { sayHello : function(){ this.age}};`

- porównywanie referencji do obiektów: `if(person === person2)`

## tablice

- arr.length

- var arr= [{name:"test"} ,2, 2];

- dodawanie: arr.**push**("dodaj na końcu tablicy"); arr.**unshift**("dodaj na początku tablicy");

- usuwanie: 

arr.length = 2; - przycięcie tablicy
 
arr.length =0; - wyczyszczenie całej tablicy

**delete** numbers[2] - ustawienie 'undefined' pod indeksem w tablicy

arr.**pop()**  - usuń ostatni element i zwraca ostatni element

arr.**shift()** - usuń pierwszy element z tablicy i zwraca pierwszy element listy

arr.**splice(1,1)**, arr.splice(-2, 2), arr.splice(-2,2,"t1", "t2") - usuń od-do oraz inne

- sortowanie

arr.**sort()** - sortowanie alfabetycznie

arr.sort(function(a, b){ return a-b }); - sortowanie numeryczne

do funkcji sort przekazujemy metody, która może porównywać właściwości obiektów


- przydatne metody: 

**slice**: var half = arr.slice(0, 3);  - przytnij tabele

**join**: arr.join(", ") - łączy wszystkie elementy tablicy poprzez podany ciąg

**indexOf**: arr.indexOf(3) !==-1 - zwraca elementu o wartosci "3", sprawdzamy czy element istnieje

**concat**: arr.concat(half) - łączenie tablic, nie modyfikujemy oryginalnej tablicy

**forEach**: arr.forEach(function(value,index,array){ console.log(value)});

**filter**: arr.filter(function(value){ return value > 10});

**map**: arr.map(function(value){return value*-1;});

## funkcje

- **hoisting** - wynoszenie na górę zakresu gdzie zostałą zadeklarowana (dotyczy funkcji a nie zmiennych)

- funkcja hoistingowa: function sayHello(){}

- funkcje NIE-hoistingowa: var sayHello = function(){}

- obiekty są przekazywane przez referencje

function sayHello(obj){

obj ={} // nie zmieni obiektu, nadpisywana tylko lokalna zmienna

obj.firstName = "inne imie" // funkcja zmieni właściwosc obiektu, odwołanie przez referencje (!)

}

- funkcje tworzą nowy zakres zmiennych

- function(a,b){ console.log(arguments);}

- funkcja **anonimowa**: 

function(){} - mozemy przekazywac jako parametry

(function(){})()  - samowywołujaca się funkcja anonimowa, nazwy zmiennych widoczne tylko w zasiegu tej funkcji anonimowej

- globalne funkcje:

isNaN()

parseFloat(), parseInt()

## wbudowane obiekty javascript

### String

var n1 = new String("tekst") - zwrócony obiekt

var n2 = String(23) - zwrócona wartość prymitywna (podobnie jak n2 = "")

n.length, 

n[1], 

n.charAt(1), 

n.indexOf("r"), 

n.replace("z", "na"), 

n.slice(0,1),

n.substr(0,1), 

n.split(" "),

n.toLowerCase()

### Number

Number("23)

Number.MAX_VALUE, Number.MIN_VALUE, 

n.toString(16) - podajemy podstawę do jakiego konwertujemy liczbę

n.toFixed(2) - dwa miejsca po przecinku

### Boolean

var b = new Boolean([1,2]);

b.valueOf() - pobiera wartość prymitywną z obiektu

### Array

var arr = []; - obiekt, zalecany

var arr = new Array(); - obiekt, nie jest zalecany

new Array(10) - tworzy pustą tablicę o 10 elementach

new Array(1,2) - tworzona jest normalna tablice [1,2]

### Function

new Function ("par1", "par2", "return par1 + ' ' par2");

- funkcja jest obiektem

 f.length

### Math

- biblioteka matematyczna

- metody: abs(), round(), ceil(), floor(), max(), min(), random()

### Date

- pobieranie aktualnej daty

var d = new Date();

new Date(322232323323) - liczba ms od 1970

new Date(2015, 0) - 1 stycznia 2015

var d = Date();

- metody: getFullYear(), getMonth(), getDate(), getHours(), getMinutes(), , getMiliseconds(), getDay(), getTime()

- są odpowiadajace im settery

- toString(), toLocalString()

- formatowanie daty: łączymy gettery

- parsowanie daty: new Date("01-01-2012")

### RegExp

var regex = /a+/gi;

n.replace(regex, "p");

regex.test("kolejka");


- obiekt:

var regex = new RehExp("a+", "ig");

var regex2 = RehExp("a+", "ig");


### pozostałe obiekty

dokumentacja strona mozilla 


## Obsługa wyjątków

try {
   
  searchDb();

} catch (error){

 console.dir(e); 

 console.log(e.message();

} finally {
 
}


throw {

  message: "brak danych" 
}

throw new Error("brak danych");


## DOM

var doc = document.querySelector("div");

DOM API - umożliwia maniupulowanie drzewem DOM

XMLHttpRequest API - umożliwia wysyłanie żądań do serwera

Audio & Video API- umożliwia odtwarzanie audio i video bez pluginów

Canvas API - umożliwia rysowanie grafiki 2d/3d

File API - umożliwia odczytanie treści wybranych plików

Geolocalization API - umożliwia pobieranie współrzędnych GPS urządzenia

## obiekt window

### globalny obiekt window

- globalny, najwyższy w hierarchi obiektów js

- zmienna bez *var* zostanie przypisana do window.zmienna

- *confirm()* - czy użytkownik wyraża zgodę

- *prompt("Jakie imię", "Podaj imię")* 

### obiekt navigator

- navigator lub window.navigator

-  var isChrome = navigator.userAgent.match(/chrome/i);

- appName, appVersion, platform, language, onLine

### obiekt screen

- przechowuje informacje o rozdzielczości ekranu

- height, availHeight, 

### obiekt location

- window.location.host

- window.location.href
 
- window.location.reload() - odświeżenie strony

- window.location.protocol - sprawdzenie protokołu (HTTP/HTTPS)

- window.location.hash - przeskoczenie do elementu na stronie

### setTimeout, setInterval 

- var timeout = setTimeout(function(){}, 2000); - parametry: funkcja, czas w ms - po 2 sek wykona danę funkcję, zwraca uchwyt którą można przekazać do clearTimeout, wykonuje funkcję 1 raz

- clearTimeout(timeout); - reset timeoutu

- var interval = setInterval(function(){}, 1000ms) - pozwala wykonywać funkcję co pewien interwał czasowy - f.wykona się 
co 1 sek., wielokrotnie

- clearInterval(interval);

- preferowane używanie setTimeout od setInterval - brak ryzyka zapełnienia kolejki(pamięci) w przypadku czasochłonnych operacji w funkcji obsługi

## Wyszukiwanie elementów na stronie

- **document** - najwyższy obiekt w obiektowym modelu danych

- var container = document.**getElementById**("container");

- document.**getElementsByName**("firstName") - zwraca obiekt tablicopodobny, ale nie tablicę

- document.**getElementsByTagName**("p") - zwraca obiekt tablicopodobny

- document.**getElementsByClassName**("text")

- document.**querySelector**("h1") - zwraca tylko 1 element, podajemy selektory css

- var form = document.**querySelector**("#myForm")

- var submit = form.querySelector("button[type='submit']");

- document.**querySelectorAll**("a");

- document.all - zwraca wyszystkie elementy na stronie 

- document.forms - zwraca wyszystkie formularze na stronie ,  pierwszy formularz: document.forms[0]

- document.images - zwraca wyszystkie obrazki na stronie, 

- document.links - zwraca wyszystkie linkina stronie


## Tworzenie nowych elementów HTML

### tworzenie elementów 

- utworzenie div

var div = document.createElement("div"); - zwraca referencje do obiektu

- utworzenie obrazka

var img = new Image();

- dodawanie węzłów tekstowych

var text = document.createTextNode("treść");

### wstawianie elementów

var lista = document.querySelector("#lista");

var li = document.createElement("li"), text = document.createTextNode("Treść");

li.**appendChild**(text); - dodanie tekstu do elementu li

lista.appendChild(li); - dodanie elementu do listy

lista.**insertBefore**(li, lista.querySelector("li:nth-child(2)")) - wstawienie elementu li przed drugi element

lista.appendChild(lista.querySelector("li:first-child")) - przerzucenie pierwszego elementu na koniec


### usuwanie elementów

lista.**removeChild**(lista.querySelector(":last-child")) - usuniecie ostatniego elementu

lista.**replaceChild**(li, lista.querySelector(":last-child")) - zamiana ostatniego elementu


### tworzenie fragmentu dokumentu

- jeżeli chcemy dodawać kilka elementów w pętli na stronie - dodawaj przez dodanie fragmentu, wtedy będzie efektywniej/wydajniej z punktu widzenia przeglądarki

var dc = document.createDocumentFragment(); - obiekt do którego mozemy dodawać obiekty w pętli

for(...){

  var li = document.createElement("li");
 
  li.appendChild(...);

  dc.appendChild(li);

}

list.appendChild(dc); 


### relacje między elementami

- pobieranie dzieci

var children = list.childNodes;

var elemetChildren = list.children; 

- pobieranie piewszego elementu

list.firstChild;

list.firstElementChild;


- pobieranie ostatniego elementu

list.lastChild;

list.lastElementChild;

- pobieranie rodzeństwa

firstElement.nextSibling

firstElement.nextElementSibling;

firstElement.previuosSibling

firstElement.previousElementSibling;


- odwołanie do rodzica

secondElement.parentNode;

secondElement.parentNode.removeChild(second);

### zmiana atrybutu elementów

var link = document.querySelector(".link");

var href = link.**getAttribute**("href") - pobranie atrybutu href

link.**setAttribute**("href", "http://onet.pl")

link.**removeAttribute**("class");

button.setAtttribute("disabled", true);

button.removeAttribute("disabled");


var im = document.createElement("img");

img.src = "http://onet.pl";

document.body.appendChild(img);

var attrs = img.**attributes**;


### zmiana klas CSS

- dodawanie klas do elementów

- link.**className** - zwrócenie nazw klas elementu

- link.**classList.add**("red", "green");

- link.classList.**remove**("red");

- link.classList.**toggle**("green")

- link.classList.**contains**("red")


### inne właściwości elementów/węzłów

- list.nodeType : 1- element, 3 - text, 8 -comment, 9 - document,11-fragment

- list.nodeName : "UL", "LI"

- element.nodeValue : 


## Praca z treścią na stronie

### 

container.**innerHTML** - zwraca zawartość tekstową kodu HTML

para.**textContent** - pobiera tylko zawartość tekstową, bez znacznikow HTML

para.innerHTML = "<b>Nowa</b>"; 

para.textContent = "nowa treść"

container.**outerHTML** - zwraca cały element HTML

container.outerHTML = "<div> dfd</div>";

### formularze

- odwołania do pól

var form = document.querySelector("#myForm");

form.firstName.value - zwraca wartość pola, typu String

- ustawianie wartosci

form.firstName.value = "Jacek"

form.firstName.defaultValue

- elementy **select**

<select name="subject">

<option value="test">test</option>

...

form.subject.value

- element checkbox

form.remember.checked - sprawdzenie czy element wybrany

- guzik

form.querySelector("input[type='submit']").value - ustawiamy tekst na przycisku

## Manipulacja stylami CSS elementów

var h1 = document.querySelector("h1"), containter = document.querySelector("#container"), p=container.quetSelectorAll("p"), link.querySekector("a");

h1.style.color = "#ff0000";

h1.style.fontSize = "20px";  // ["font-size"]

container.style.cssText "width:6--px; margin: 0 auto;";

- style dla każdego paragrafu w pętli

for(var i=0; i < p.length; i++){

 p[i].style.lineHeight = "30px";

}

- resetowanie stylu

link.style.display = "block";

link.style.display = "";

parseInt(container.style.width)

- pokaż wszystkie style wyliczone przez przeglądarkę

window.getComputedStyle(h1).display 


## Geometria elementów HTML

- element.offsetTop, element.offsetLeft - względem rodzica (który ma position relative)

- element.offsetParent

- element.getBoundingClientRect() - zwraca obiekt ze współrzednymi

- document.elementFromPoint(400, 200) - sprawdzenie co jest w danym miejscu

- element.offsetWidth, element.offsetHeight

- element.getBoundingClientRect().width(), element.getBoundingClientRect().height() - podaje wartosci po przeskalowaniu (transform:scale(0.5))

- conainter.clientWidth, conainter.clientHeight - padding dodany ale border juz nie

- window.innerWidth, window.innerHeight - pobiera szerokość/wysokość okna przeglądarki

- element.scrollWidth, element.scrollHeight


- zmiana pozycji suwaków

element.scrollTop - ile od góry zescrollowaliśmy

element.scrollLeft - ile od lewej zescrollowaliśmy

wartości te można ustawiać


window.scrollTo(0, 200) - przeskalowanie

window.scrollBt(0,-100) - przeskalowanie o 100 do góry (względne)


## Zdarzenia DOM


### typy zdarzeń

- UI events

load - cała treść pobrane na stronie, 

unload - wyjście ze strony, 

resize - zmiana rozmiaru strony,

scroll - scrollowanie okna

- document events

readystatechange

DOMContentLoaded

- form events - zdarzenia na formularzach

change

select

submit - wyslij formularz

reset - reset pola formaularz przycicksiem

- focus events

blur

focus

- mouse events

click

dbclick

mousedown

mouse up

mouseenter

mouseleave

mouseover

mousemove

- keyboard event

keydown

keyup


- informacje o zdarzeniu

target

współrzędne myszy

wciśnięty klaswisz

ilość pobranych danych

poprzednia wartość


### Przypisywanie i usuwanie zdarzeń

- przypisywanie **NIEZALECANE** - mieszamy zapis js z HTML

<button id="btn" onClick="sayHello();">Kliknij mnie </button>

- mniej zalecane, ale lepsze niż powyższe: można przypisać tylko jedno zdarzenie, nie można kilku zdarzeń przypiswaćdo jednego elementu 

btn2.onclick = sayHello;

- ZALECANE: można przypisać kilka funkcji do przycisku tego samego typu

btn3.**addEventListener**("click", sayHello, false) - przypisywanie do przycisku zdarzenia click, wywołanie sayHello

btn3.**addEventListener**("click", sayHello2, false) 


- usuwanie zdarzen

btn2.click = null

btn3.removeEventListener("click", sayHello, false) - usunięcie jednego zdarzenia, aby móc usunąć musimy mieć referencje do funkcji (dla anonimowych nie zadziała

### obiekt event i target

btn.onclick = function(event){

  console.log(event.target);

  event.target.setAttribute("disabled", true);

}

- element.target - odwołanie do elementu, przycisku

### bubbling

- występuje kiedy przypisujemy zdarzenia

- jezeli zarejestrujemy zdareniu na przycisku oraz jego rodzicu to zostanie ono dla obu wywołane

- jak się przed tym zabezpieczyć: dodajemy w guziku ponizszy kod

e.stopPropatation(); - ni chcemy aby jakieś zdarzenia na rodzicach były wykonywane


**stopPropagation()** - zabezpiecza tylko dla rodziców

**stopImmediatePropagation()** - zabezpiecza wszelkie wywołania przez wykonaniem, również inne przypisane na guziku, nie wywoła się na tym samym przycisku

- nie każde zdarzenia bąbelkują do góry

- bubbling idzie w górę w strukturze

### capturing

- trzeci parametr w addEventListener: true/false

- **capturing** - najpierw zdarzenie idzie od góry **w dół** i z powrotem w górę (bubbling)

- wymuszamy od razu wywołanie od rodzica w dół

- po kliknięciu mamy fazę capturing, później bubbling

- event.eventPhase: 1- capturing, 2 - on target, 3- bubbling


### zapobieganie domyślnej akcji przeglądarki

- dodajemy w obsłudze zdarzenia

event.preventDefault()

- przykładowo na polu formaularza:

form.addEventListener("submit", function(e) {


if(this.firstName.value === ""){

   e.preventDefault();

   alert("Wpisz swoje imie);
}

}, false);


- zabezpieczenie przed wpisaniem w polu litery 'a'

form.querySelector("#firstName").addEventSelector("keypress", function(e){

  if(String.fromCharCode(e.charCode) === "a"){
  
    e.preventDefault();

  }


}, false);


- pokaz ukryta wiadomosc

link.onClick = function(e) {

  e.preventDefault();

  var message = document.querySelector(e.target.hash);

  message.styl.display = "block";

  return false;

}


### zdarzenie DomContentLoaded i load

- jeżeli dołączamy skrypty w head (nienajlepsza praktyka) wtedy w momencie pobrania skryptu
wywołuje go i cześć rzeczy może jeszcze nie istnieć: 2 rozwiązania - przy

- przypisanie zdarzenia DomContentLoaded - wykona się po załadowaniu struktury strony, ale nie czekamy na pobranie arkuszy i obrazków

document.addEventListener("DomContentLoaded", function(e){

  console.log(h1.textContent);

, false);

- zdarzenie load na obiekcie window - czeka na załadowanie wszystkiego na stronie (łącznie z obrazkami)

window.addEventListener("load", function(e){

   var img = document.querySelector("img");

   console.log(img.offsetWidth);

}, false);


## Debugowanie kodu

### typy błędów

- Error - ogólna klasa błędu: throw new Error()

- EvalError - błąd zwracany z eval, której nie używaj

- RangeError - podany liczbowy parametr poza poprawnym zakresem

- ReferenceError - próbujemy podstawić nieistniejącą referencję

- SyntaxError - błąd składniowy js

- TypeError - użycie zmiennej/parametru nieodpowiedniego typu

- URIError - zły argument funkcji encodeURI, decodeURI

### debugowanie

$$("h1") to samo co document.querySelector("h1")

$0 - referencje to samo co document.querySelector() po zaznaczeniu w firebugu

clear() - czysci konsole


## Triki

### konwersja prawda/fałsz

- bang bang - konwersja dowolnej wartosci na prawde lub falsz

var txt = ""

if (!!txt === false){

}

### warunkowe przypisanie wyrażen

zamiast

name = name ? name : "nieznajomy"

można krócej

name = name || "Nieznajomy"

### generowanie powtarzajacego ciagu znakow

- zmiast robienia w petli mozna lepiej:

var text = (new Array(101)).join("-");

### odwrócenie tekstu

text.split("").reverse().join("")

### warunkowe wywołanie funkcji

window.sayHello && sayHello()

### zwracanie wiele wartości z funkcji

function getValues(){

var obj = {

}

var id = 2342;

return [obj, id];

}

var values = getValues(), data = values[0], id = values[1];

### etykietowanie pętli

mainLoop: for(){}

break mainloop; // przerwie główną pętle, mimo że break w wewnętrznej pętli

### losowe tasowanie tablicy

arr.sort(function(a,b){
 
  var random1 = Math.round(Math.random()*(10-1) + 1),
    
      random2 = Math.round(Math.random()*(10-1) + 1);

   return random1 - random2;
}

### powiększenie pierwsze litery tekstu

function capitalize(text){

return text.chatAt(0).toUpperCase() + text.slice(1);

}


### porównanie dwóch dat

var date1 = new Date(2015 ,3 ,23), date2 = new Date();

date1.getTime() === date2.getTime()



































