1) Mamy projekt maven

2) mvn eclipse:eclipse

3) Wczytanie projektu w eclipse jako General project (nie jako projekt Maven)

4) Budowanie źródeł z poziomu konsoli
  mvn clean install -Dmaven.test.skip=true

uwaga: jezeli projekt ma ustawione wczesniej(dla mavena) .settings, .project należy je usunać z katalogow/podkatalogow
