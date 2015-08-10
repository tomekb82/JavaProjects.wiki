
PROTACTOR  ->  SELENIUM  -> kod java script

- framework **jasmine**

- instalujemy **protactor** (pośrednik między przegladarką i selenium) - rozszerzenie do selenium drivera

npm install -g protractor

- instalujemy serwer

webdriver-manager update  - start server
webdriver-manager start

- konfiguracja: potrzebujemy 2 pliki konfiguracyjne

1) dla protactora

2) plik testow (jezyk jasmine)

- selectory dla angularJS: var guzik = element(by.name('guzik'));

- expect()

- btn.click()

- field.setKeys('ss')

- field.getAttribute('ss').toBe('ala')

- errors.count()


- **Elementor** - narzędzie do debugowania testów

- plugin Elementor do przeglądarki w chrome - pozwala wyciągać selectory/lokatory (generuje lokatory do protaktora)