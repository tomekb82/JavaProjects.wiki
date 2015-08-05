
# Prezentacja AngularJS, 29.07.2015

- **IONIC** - narzedzie do szybkiego tworzenia mobilnych aplikacji
- **TypeScript** -  wolny i otwartoźródłowy język programowania zaproponowany przez firmę Microsoft jako nadzbiór języka JavaScript. 
Umożliwia on opcjonalne statyczne typowanie oraz programowanie zorientowane obiektowo oparte na klasach. 
TypeScript jest nadzbiorem JavaScript, a więc potencjalnie każdy program napisany w języku JavaScript jest poprawnym programem TypeScript. 
Aplikacje napisane w TypeScript kompilują się bezpośrednio do języka JavaScript zapewniając kompatybilność wsteczną.

## I. UI-Router 
- **Single Page Application[SPA]** (aplikacja webowa na 1 stronie, wszystko pobierane podczas jednego ładowania)
- **Routing** - służy do przeładowywania szablonów, ułatwia modularyzację
- **ngRoute** - standardowy routing, wiąże szablon z kontrolerem, wykorzystuje:
	+ serwis **$routeProvider**
	+ dyrektywę **ngView** (wykorzystuje serwis $route)
- **UI-Router** - zewnętrzna biblioteka AngularJS
	+ wiąże podstrony za pomocą **STANTÓW**(states), a nie jak w ngRoute przez ścieżki url
	+ zrywamy więź między widokami i ścieżkami, może być 1 url i kilka różnych podstron
	+ na 1 stronie można zdefiniować kilka routingów
	+ wymagane komponenty: **[ui.router]**, wstrzykiwany przez DI (dependency injection)
        + serwis **$stateProvider**: zawiera metodę **state** (nazwa, obiekt:{url,szablon,kontroler})
        + przełączanie między stanami z użyciem dyrektywy **[ui-sref]**
        + znacznik **[ui-view]** do wyświetlenia widoku
        + zagnieżdzony routing(podstrony): stosuj max.3 zagdnieżdzenia(user-friendly), dziedziczenie (np.home.nowaPodstrona, home.nowaPostrona.nowaPodPodstrona)
        + **multi-routing**: kilka dyrektyw [ui-view] ), obiekt state(url, obiekty views)
- **GoogleCrawler** - wspomaga indeksowanie strony (Google Boot indeksuje)
- **html5Mode=true** jeżeli chcemy usunąć ze ścieżki **'#'**
- trzymanie **historii** przeglądania stron - trzeba zrealizować serwis zapamietujący stany -> wtedy można zrealizować cofanie (warunek, że każda podstrona musi mieć zdefiniowany szablon)
- **animacje** - płynne przełączanie. z wykorzystaniem [**ng-enter, ng-leave**]
- prerender - generuje htmla
- ksiażka: _"AngularJS - pierwsze kroki"_

## II. AngularJS + Boostrap
- struktura:
+ head: bootstrap.css
+ body: 1)jquery.js 2) angular.js 3) boostrap.js 4) puginy + dodatki js - kolejność ma znaczenie (!)
- animacje: **animate.css** - lepszy niż jquery dla większych aplikacji
- czas ładowania bootstrapa: ok.150ms
- bootstrap - oparty na klasach np. class="row animated fadeInLeft"
- klucz do sukcesu: NIE ODŚWIEŻAJ

## III. AngularJS + The Reactive Manifesto v.2.0
- firma: **EvoJam**
- **TypeScript** - kontrola typów, pozwala wychwycić błędy
- **ReactiveManifesto** - aplikacja powinna być reaktywna, spełniać wszystkie poniższe 4 cechy jednocześnie
+ Responsive - szybka odpowiedź (w 100ms)
+ Resilient
+ Elastic - skalowanie, replikacja
+ Message Driven - komunikowanie systemów przez wiadomości
- dodawaj obsługę błędów na frontendzie
- nie wszystkie dane są potrzebne i muszą się załadować
- separacja dyrektyw, podzielenie projektu na kilka wydzielonych części
- strona: **http://triangular.io**

===========================================================================================
AngularJS UI Router Arek Kalbarczyk

Czym jest SPA?

•Dzięki SPA wzrasta responsywność.

•Mamy wrażenie zbliżone do aplikacji desktopowej.

Routing

Routing służy do przeładowywania widoków i szablonów.
 Ułatwia modularyzację.
Dzięki routingowi można połączyć szablon i kontroler, nie trzeba wiązać dyrektywy. 

ngRoute

W wersji AngularJS 1.2 został wyodrębniony. 
To on łączy URL i szablony, czyli aplikacja wie, że ma przeładowywać szablony. 

To on wie, do jakiejś ścieżki podłączyć dany moduł oraz wspiera, co się ma dziać kiedy, ścieżka nie jest odnaleziona. 

UI Router - zewnętrzna biblioteka do AngularJS

Istotna zmiana względem ngRoute, który wiąże ze sobą ścieżki. W UI Router Wszystkie ścieżki są połączone poprzez stany. Jest to lepsze, bo można zmienić URLa. 

Można zrobić incepcję ;) 

W ngRoute nie mamy możliwości dziedziczenia szablonów. w UI Router można zrobić stany dziedziczące. 

Możemy na jednej stronie załączyć kilka niezależnych routingów. 

Co trzeba zrobić jeśli chcemy skorzystać z UI Router? 

•trzeba wstrzyknąć moduł za pomocą dependency injection

•konfiguracja - za pomocą serwisu - providera w fazie konfiguracji ładowania

•nie musimy konfigurować w jednym pliku

•jak przełączać się pomiędzy stanami - za pomocą ui-sref

•ui-view wyświetla nasz szablony - może on być w dowolnym fragmencie body

Zagnieżdżony routing

•do szablonu można załadować kolejny widok - czyli jest to zagnieżdżenie

•nie warto przesadzać i robić 3 "podstanów"

•wg UX nie powinniśmy robić więcej niż 3 podstanów, bo typowy użytkownik powinien doklikać się do celu w max 3 kliknięciach

Multi routing

•definiujemy tyle dyrektyw ile chcemy

•przypisujemy wartości: view-1, view-2, ...

•konfiguracja!

◦stan rodzica

◦przekazujemy informację dot. zagnieżdżonych stanów (nazwa rodzica stanów)


Struktura aplikacji

.
├── app
│   ├── app.js
│   └── modules
│       ├── home
│       │   ├── directives
│       │   ├── homeController.js
│       │   ├── homeView.html
│       │   └── services
│       ├── module2
│       └── modules3
├── assets
│   ├── images
│   └── styles
├── index.html
└── scripts

UI Router SEO

•23 maj 2014 roku - Googlebot parsuje JavaScript!

•czyli wchodząc na naszą stronę, jest w stanie zrozumieć naszą stronę i ją zindeksować

•robots.txt może blokować crawlery

•jeżeli chcemy osiągnąć prawdziwe wyniki to trzeba odwołać się do stałych metod

•przed hash znajduje się wykrzyknik - escaped fragments

•biblioteka prerender.io - pomaga nam przerenderować template po stronie serwera

•ciekawe udogodnienie ale nie rozwiązanie ost

Warto wiedzieć

•htmlMode na true

•base href na /

•obsługa historii: ◦możemy zaimplementować po stronie serwera, który będzie zapamiętywał stany na których byliśmy

◦jeden wyjątek: każdy stan musi zawierać swoją unikalną ścieżkę

◦oraz kilka innych kroków

•jeśli chcemy uatrakcyjnić: 

◦ng-enter

◦ng-leave


Podsumowanie

•Strona projektu UI Router: https://github.com/angular-ui/ui-router

Slajdy: http://pro.ispringcloud.com/acc/Hgk7GNIxMjQ4/view/1248-hbbYD-3MyQB-hJwuz

Demo: https://github.com/akalbarczyk/Prelekcje

Czas trwania prelekcji: 18:35 - 19:01 


AngularJS + Bootstrap - duet internetowej przyszłości Tomasz Żarnowiec


Czym jest bootstrap?

•jest frameworkiem CSS

•ma predefiniowane klasy CSS

Koncepcja

•wszystkie elementy które są zdefiniowane opierają się na klasach nie na ID

•id jest złe - jeśli wykorzystamy ID to odnosimy się do jednego

•klasy są re-używalne, nie tak jak ID

•głowna zasada - mobile first

•w Bootstrap mamy media-queries

•boot dopasowuje tylko do szerokości - nigdy dla wysokości ekranu

•co ciekawe tabele - mogą być skalowalne! - z nie responsywnego elementu mamy responsywny

Jak użyć?

•podłączamy CSS w head

•podłączamy JS w body na dole 

◦jQuery

◦AngularJS

◦Bootstrap

◦następnie pluginy i dodatki JS-owe

•ładujemy z CDN-a ◦bo nie mamy miejsca na serwerze

◦definicja poprzez //cdnjs.com/bootstrap.js to strona ustala protokół po jakim ściągnie liba


Grid (siatka) czyli podstawowy element bootstrapa

•każda kolumna ma prefix ◦col-[xs-sm-md-lg]-[1-12] - odnosi się do szerokości wyświetlacza

•najpierw skalujemy mały ekran, a potem do tych większych

•div.row - dla desktop będzie wysokości 2 div-ów, ale po zmniejszeniu np. mobile to będzie zawierał 2 kontenery (1 pod drugim)

Animacje!

•jQuery ma w sobie animacje, ale są one już w CSS

•jQuery i tak modyfikuje CSS

•jQuery opóźnia

•jeśli mamy mały element do animacji to jQuery

•jeśli duży content trzeba animować to tylko CSS

•lib: Animate.css - zawiera zdefiniowanych kilkadziesiąt animacji ◦dodajemy po bootstrapie do index.html
◦bardzo lekka biblioteka: 20KB


Mój klucz do frontowego sukcesu: nie przeładowujemy - nie odświeżaj 

Slajdy: http://pro.ispringcloud.com/acc/I9z1QnkxMjU1/view/1255-R4pEa-5qwp8-iZQsK
Demo: https://github.com/tomaszzarnowiec/SPATemplate
Czas trwania prelekcji: 19:35 - 20:06 


AngularJS - The Reactive Manifesto (v2.0) Marek Tuchalski


Reactive Manifesto (v2.0)

•użytkownicy żądają responsywności rzędu 100ms

•w dużej mierze jest to marketingowy zabieg ◦aby sam typ programowania spopularyzować

•istnieją 4 punkty: 1.responsive - obsługa błędów, np pojawiła się 504, trzeba poinformować usera

2.resilient - odporność ◾architektura serwisowa

◾nie dotyczy frontendu - bardziej backendu

◾slack i gmail - przykładowe aplikacje, z których można korzystać kiedy połączenie z internetem zanika

3.elastic - backend-owa rzecz ◾skalowanie ◾automatyzacja mikroserwisów

◾replikacja danych

◾dodawania maszyn (manualna)


4.message driven ◾systemy komunikują się poprzez wiadomości

◾gdzie na frontendzie można użyć message driven? 

◾systemy muszą działa async, aby nie blokować zasobów, kiedy tego nie potrzebujemy


Project share by role

Reactive manifesto reklamuje Typesafe. Ludzie myślą, że to dotyczy tylko backend-ów Nieprawda! Aby aplikacja spełniała wymogi użytkowników to frontend musi być responsywny! 

Demo of 1-page HR Hiring & Idea Sharing platform

•platforma, która ma zmieniać świat!

•handlujmy szybko

•obsługujmy błędy

•wpinajmy błędy, bo jak faktycznie klient zobaczy to abyśmy mogli się przed typ zabezpieczyć

DDoS - jak z tym żyć?

Co jeśli przyjdzie nam przeżyć "Wykop Efekt" albo "Reddit Effect"? 

Poprawnie to się nazywa Efekt Slashdot-a. Więcej do poczytania na ten temat https://pl.wikipedia.org/wiki/Efekt_Slashdota 

•Co powinna zrobić reaktywna apka?

•Pokazać 504 gateway timeout!

•bo lepiej jest pokazać aplikację dla części użytkowników, niż wcale

Facebook 

•continuous deployment

Netflix 

•zabija swoje serwery

•gdzie się podnoszą następne

Bądź gotowy na fail!

Założenie: 

•że zawsze dostanę odpowiedź jest bardzo złym założeniem

•to że dostaniemy 404 też jest złym założeniem

•obsługujemy grupy błędów (4xx, 5xx)

Jak to osiągnąć? Odpowiedź: Separation of concerns!

•oddzielić modele od widoku

•nie przekazywać danych przez scope-a

•izolować html od css

•styleguide dla kontrolerów - więcej na http://triangular.io/blog/styleguide-controllers/
