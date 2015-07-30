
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
- **TypeScript **- kontrola typów, pozwala wychwycić błędy
- **ReactiveManifesto **- aplikacja powinna być reaktywna, spełniać wszystkie poniższe 4 cechy jednocześnie
+ Responsive - szybka odpowiedź (w 100ms)
+ Resilient
+ Elastic - skalowanie, replikacja
+ Message Driven - komunikowanie systemów przez wiadomości
- dodawaj obsługę błędów na frontendzie
- nie wszystkie dane są potrzebne i muszą się załadować
- separacja dyrektyw, podzielenie projektu na kilka wydzielonych części
- strona: **http://triangular.io**