# Wyrazenia regularne

- www: www.regexr.com

- przykłady:

        / /ig - ignore case + global

        [lro] - jeden z 3 znaków, [] - tworzy grupe
        . - jeden dowolny znak (oprócz nowego wiersza)
        \w - dowolny znak alfanumeryczny (litery, cyfry, podreśliniki)
        \W - odwrotność \w : spacje 
        \d - liczba
        \D - odwrotność  - niecyfry
        \s - białe znaki (tab, spacja, enter)
        \S - odwrotność \s 
        [^ore] - żaden znak z zestawu nie moze być dopasowany
        [a-z]  [a-zA-Z] - wszystkie litery od a-z, małe lub duże litery

        /\./ig - escape'owanie kropki
        [.] - w grupie kropka nie oznacza już specjalnego znaku 

## kwantyfikatory

        * - 0 lub więcej wystąpień, dotyczy poprzedzajacego znaku       /; */g
        + - 1 lub więcej wystąpień
        {2,4} - od 2 do 4 znakow, \w{2,4} - od 2-4 znakow alfanumerycznych
        \d{2}-\d{3} - 2 cyfry- 3 cyfry
         ? - optional:   /https?:\/\/\w+.\w{2,4}/ig
        | - alternation :  /(http|https)?:\/\/\w+.\w{2,4}/ig

## gready vs non-gready

       *? - lazy, no gready

## kotwice

        ^    /^https?.+/igm - wazne 'm' - multiline, inaczej '^' nie oznacza poczatku stringa ale poczatku linii
        $    na koncu musi cos sie znalezc   /\.pdf$/igm
        \b   word boundary  /\b\w+@\w+\.\w{2,4}\b/igm
        \B - zaprzeczenie \b

## grupowanie

        ()  /^.+\.(docx?|pdf|xls?)$/igm

         (www\.) ?    - www. moze byc ale nie musi

kwantyfikatory odwoluja sie do grupy

## lookahead











