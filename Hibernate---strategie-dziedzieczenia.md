http://mskorka.cba.pl/?p=393

http://marekel.blogspot.com/2009/03/hibernate-reprezentacja-dziedziczenia.html

### 1. Single table per class hierarchy

    @Inheritance(strategy=InheritanceType.SINGLE_TABLE)

Widzimy połączone dwie klasy w jedną tabelę.
Tabela teraz przy dodawaniu danych będzie zawierała “null”. Ta tabela nie wygląda może dobrze, ale jest najbardziej polecana przy nie rozbudowanych problemach.

### 2. Table per class hierarchy

    @Inheritance(strategy=InheritanceType.TABLE_PER_CLASS)

Wadą tej metody jest to iż kolumna klasy nadrzędnej narzuca nazwy kolumn klasie podrzędnej. Identyfikator nie może być automatycznie generowany.

### 3. Joined subclass

    @Inheritance(strategy=InheritanceType.JOINED)

Najbardziej wierne odwzorowywanie. Jednakże wydobycie konkretnej informacji to nie jest trywialna rzecz.

