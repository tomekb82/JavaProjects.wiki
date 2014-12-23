 Jest to mechanizm, który pozwala nam na dostęp do metod i pól dowolnych obiektów do których posiadamy referencje [lub klas jeśli chodzi o metody i pola statyczne], oraz na używanie obiektów których definicji nie znamy w momencie pisania naszego kodu.

Pozwala to na zmianę zachowania funkcji lub metod, które są już zdefiniowane, w trakcie działania. Ponadto umożliwia pozyskanie informacji o klasach podczas wykonywania programu.

Wszystkie zabawy z odbiciami odbywają się przez metody klasy **Class**.
Chcąc załadować definicję klasy, która jest na ścieżce ClassLoadera, a której typu nie znamy w momencie tworzenia kodu używamy metody **forName**(String). Najbardziej znanym przypadkiem gdy używamy tej metody jest ładowanie **_sterowników JDBC_**, które wygląda zwykle tak:

    Class.forName("com.mysql.jdbc.Driver");

dla String:

    Class clasz1 = Class.forName("java.lang.String"); // ładujemy przy pomocy forName
    Class clasz2 = String.class; // używamy pola class
    Class clasz3 = "Test".getClass();

Pełny przykład:

    Constructor c = String.class.getConstructor(String.class);
    Object obj = c.newInstance("Toster"); // nie znamy typu więc używamy Object System.out.println(obj);
    Method m = obj.getClass().getMethod("compareTo", String.class);
    Object result = m.invoke(obj,"parametr");
    System.out.println(result);




