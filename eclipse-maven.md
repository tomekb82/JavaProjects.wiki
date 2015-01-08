1) Mamy projekt maven

2) mvn eclipse:eclipse

3) Wczytanie projektu w eclipse jako General project (nie jako projekt Maven)

4) Budowanie źródeł z poziomu konsoli

  mvn clean install -Dmaven.test.skip=true

4 a) offline + settings uzytkownika

mvn clean install -Dmaven.test.skip=true -o -s /home/tomekb/Desktop/ASSECO/settings.xml

settings.xml:

`<settings>`

`<usePluginRegistry>false</usePluginRegistry>`

`<localRepository>/home/tomekb/Desktop/ASSECO/mvn_repo</localRepository>`


uwaga: jezeli projekt ma ustawione wczesniej(dla mavena) .settings, .project należy je usunać z katalogow/podkatalogow
