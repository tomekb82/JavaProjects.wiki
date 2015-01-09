SOAP UI: narzedzie do testowania (pobrac _SoapUI-x64-5.0.0.sh_)


`@WebService(name = "WyszukaniePracownikow", targetNamespace = "http://www.com.biznes.pl/A/B/ogolne")`

`public interface WyszukaniePracownikowUsluga {`

    `/**`
     `* Wyszukuje pracownikow.`
     `* `
     `* @param wynikiWyszukiwaniaPracownikow`
     `* @param kryteria`
     `* @param kontekstZwracany`
     `* @throws Blad`
     `*/`
    `@WebMethod(action = "wyszukajPracownikow")`

    `@RequestWrapper(localName = "wyszukajPracownikow", targetNamespace = "http://www.com.biznes.pl/A/B/ogolne/wyszukaniepracownikowusluga", className = "com.biznes.pl.A.B.ogolne.wyszukaniepracownikowusluga.WyszukajPracownikow")`
    `@ResponseWrapper(localName = "wyszukajPracownikowResponse", targetNamespace = "http://www.com.biznes.pl/A/B/ogolne/wyszukaniepracownikowusluga", className = "com.biznes.pl.A.B.ogolne.wyszukaniepracownikowusluga.WyszukajPracownikowResponse")`
    `public void wyszukajPracownikow(`
        `@WebParam(name = "kryteria", targetNamespace = "")`

        `KryteriaWyszukiwaniaPracownikow kryteria,`

        `@WebParam(name = "wynikiWyszukiwaniaPracownikow", targetNamespace = "", mode = WebParam.Mode.OUT)`

        `Holder<WynikiWyszukiwaniaPracownikow> wynikiWyszukiwaniaPracownikow,`

        `@WebParam(name = "kontekstZwracany", targetNamespace = "", mode = WebParam.Mode.OUT)`

        `Holder<KontekstZwracany> kontekstZwracany)`

        `throws Blad`

    `;`

`}`

***

`public class WynikiWyszukiwaniaPracownikow {`

    `protected List<WynikiWyszukiwaniaPracownikow> tablicaStalych;`

    `public List<WynikiWyszukiwaniaPracownikow> getTablicaStalych() {`

        `if (tablicaStalych == null) {`

            `tablicaStalych = new ArrayList<WynikiWyszukiwaniaPracownikow>();`
        `}`

        `return this.tablicaStalych;`
    `}`

`}`

***

`@XmlAccessorType(XmlAccessType.FIELD)`

`@XmlType(name = "KryteriaWyszukiwaniaPracownikow", propOrder = {`

    `"nazwa"`

`})`


***

`public class KryteriaWyszukiwaniaPracownikow {`

    `@XmlJavaTypeAdapter(Adapter8 .class)`

    `protected String nazwa;`

`public String getNazwa() {`

        `return nazwa;`

    `}`

    `public void setNazwa(String value) {`

        `this.nazwa = value;`

    `}`

`}`

***

`@XmlAccessorType(XmlAccessType.FIELD)`

`@XmlType(name = "KontekstZwracany", propOrder = {`

    `"a",`

    `"b"`

`})`

`public class KontekstZwracany {`

    `protected List<A> a;`

    `protected List<B> b;`

    `public List<A> getA() {`

        `if (a == null) {`

            `a = new ArrayList<A>();`

        `}`

        `return this.a;`

    `}`

    `public List<B> getB() {`

        `if (b == null) {`

            `b = new ArrayList<B>();`

        `}`

        `return this.b;`

    `}`

`}`