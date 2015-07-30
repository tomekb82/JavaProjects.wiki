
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