# Plan działań:

- opisanie struktury dokumentu (section, header, div, p, a, hgroup, nav, figure)

- dodaj **reset.css** (@import)

- dodaj **grid**(grdlovers.net) i **fonty**(google fonts)

- css: używaj rem

- www: http://css3generator.com/

` html: font-size=62.5%; font-family`


- css: dodaj kolory

- tło: **background-color: rgba()**

- dodaj paddingi,marginesy

- ostyluj elementy przez **display:inline, inline-block**(el.liniowy zachowuje sie jak blokowy przy zmianie rozmiaru okna)

- stylowanie tekstu: font-size, line-height, font-weight, 

- "kropka" : **border-radius: 1 rem**

- zaokrąglanie menu: *border-top-left-radius: 2 rem*

- przekeślenie tekstu: **text-decoration: line-through**

- usunięcie podklreślenie w linkach: **text-decoration: none**

- osadzanie tła: warto dodac w znaczniku 'html' w css 

`background: #ff0 url(a.jpg) fixed no-repeat; `
`background-size: contain;`
`//height: 100vh; (opcjonalne)`


- "hamburger": 

`background: ulr(a.jpg) right no-repeat;`
`height=3.2rem;`
`display:block;`

- pozycjonowanie i marginesy:

- przyciąganie artykułu do prawej

`width: 50%`
`min-width: 600px;`
`max-width: 850px;`
`position:ablsolute`
`right: 5%;`

- ujemnt marginesy - "nachodzenie naglowka"

- kontekst pozycjonujacy position:realtive
element pozycjonowany: position:absolute,

mozna wtedy na el.pozycjonowanym ustawiac: right:0/bottom=5%

- przyklejanie: display: inline-block - wymuszanie liniowosci na elementcie blokowym


- stylowanie figure - wciąganie obrazka przez flaot

`float: left; `


- dodawanie/podział akapitów w tekście: dodajemy klasy

`column-count: 2; `

`margin`

`padding `


- nieruchomy hamgurgera

`position:fixed; // staje obiektem inline, trzeba dodac width`

`right: 0`

`z-index:9999;`

- footer:

`position:fixed`

`bottpm:0`

`right:0;`

`padding:1rem;`

`background: #fff;`


- dodanie ramki: http://csswizardry.com/2010/12/simplified-page-borders-in-pure-css/

oraz @import w pliku css

- pseduokolasy: 

`html:before  - dodaj cos w html przed elementem, `

`html:after - dodaj cos w html zaelementem`


- RWD: strona powinna wyglądac dobrze na kazdej rozdzielczości

przez @media queries

`@media all and (max width: 1280px){`  

   `html{`

     `background: #ff0; // wyłączamy tło`

   `}`

   `section{`

     `width: 75%`

   `}`

   `.bg{`

     `background: ulr(obrazek.jpg) fixed no-repeat;`

     `height: 300px;`

   `}`

`}`

`@media all and (max width: 768px){` 

   `hgroup{`

    `margin-left:0;`

   `}`

  `figure{`

   `dislay:none;`

  `}`

  `section{`
    
  `}`

`}`


 - media Query - pixel ratio

@media all and (-webkit-min-device-pixel-ratio: 2){

}

- menu:

`float: right;`

`float: left;`

`text-align: right`

// dodanie strzalki

`list-style-image: ulr(strzelka.jpg);`

lub
`backgorund: url(strzalka.jpg) right no-repeat;`

`padding-right: 4rem;`

`line-height: 1reml`

`margin: 3 rem;`


- dodanie formularza w menu

`<form action="/mail" method="post"`

`</form>`

- stylowanie formularza

input, textarea {

  width:35rem

background: none

border:2px #d1d1d3 solid

margin:: .5rem

padding: 1 rem

color: #fff

font-size: 1.7rem;
}


- style buttona: dodanie kursora przez *cursor*

button{

backgrund: #d1d1d3

border: none;

passding: 2 rem 6 rem

font-size: 1.5rem;

font-weight:bold;

float:right;

cursor: pointer;

margin-top: -1.5rem;

margin-right: -3reml

}


- wyświetlanie/ukrywanie menu - dodajmey osobny div

.hoverme:hover header {

  display:block;

}



****
# Good practises and useful informations

* używaj dobrego edytora tekstu: brackets/ sublimeText podwiadającego składnię
* używaj pliku reset.css

* style w plikach css, używaj @import dla bazowych css

* w bazowych css używaj jednostek px/dp, 

* w podrzędnych css używaj względnych jednostek: %, @rem

* korzystaj ze strony 'http://caniuse.com/' w celu sprawdzenia zgdoności

* uważaj na marginesy - nakładają się (wyjątkiem są float-y gdzie nie nakładaja się i sumuja sie)

* używaj 'box-sizing' - ustawia wys/szer taką jak chcemy (z width/height + padding + border, bez marginesów)

* używaj prostych nazw selektorów

* nie używaj identyfikatorów w css

* pamiętaj jak obliczać wartości css (id=10^2, klasa=10^1, tag=10^0), elementy sumują się w ramach tym samych kategorii

* dokumentacja: strona MDN (lepsza) lub W3C

* kolory CSS: https://color.adobe.com/pl/create/color-wheel/

* stylowanie: https://www.gridlover.net/try

* przydatne css:

** line-height

- fonty: @font-face

- fonty www: https://www.fontsquirrel.com/, www.dafont.com, https://typekit.com/fonts (płatne, ale super)

- fonty pobierane z google: https://fonts.google.com/   + zaznacz Latin Extended w sekcji Language(polskie znaki)

- nie stosujemy text-align (ew."left")

- tło: background-image /background-repeat=no-repeat/ background-position=center center /background-size=cover/contain

- grafika: używaj SVG

- grafika www:https://www.pexels.com

- ikony www: http://iconmonstr.com/  , www.iconfinder.com,  http://tympanus.net

- ikony : https://css-tricks.com/flat-icons-icon-fonts/

- weryfikacja HTML + CSS

- CSS3

.rodzic p

.rodzic > p - wez tylko .rodzic p (dokładnie, bez innych elementów głębiej)

div + pL wez kolejny,pojedynczy element po div p

div ~ p - wez kolejne nastepne po div p

http://jsfiddle.net/



- testowanie

**Adobe Shadow** - umożliwia w trybie live podgląd strony na różnych sprzętowych urzadzeniach, robienie screenshootow ze sparowanych urzadzen, podlaczenie do konkrentego urzadzenia i podglad stylow/debug


- skalowalne guziki - robimy w CSS zamiast przez wklejanie bitmap,gdzie po powiekszeniu stracimy na jakości

- osadzanie pliku SVG na stronie

<embed src="obraz.svg" width="62" height"76" type="image/svg+xml">
<object data= ...>
<iframe src=  ..>

## frameworki HTML-CSS

https://html5boilerplate.com/

http://phonegap.com/ - rejestracja na build.phonegap.com - budowanie aplikacji z HTML na natywną aplikację

http://jquerymobile.com/ - korzystaj z narzędzia ThemeRoller

https://www.sencha.com/

http://responsejs.com/


- strony responsive grid layout:

getskeleton.com

designinfluences.com

cssgrid.net

lessframework.com

tinyfluidgrid.com

csswizardry.com/fluid-grids

- przeliczanie: pxtoem.com

- debug media queries:

johanbrook.com