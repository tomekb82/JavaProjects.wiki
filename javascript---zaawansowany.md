## Dziedziczenie prototypowe

- tylko funkcje mają prototyp

function Person(){};

Person.prototype

{

constructor: function Person(){}
}

- każda funkcje posiada obiekt prototype

Array.prorotype = {}

- przeszukiwanie: sprawdzanie czy na obiekcie jest metoda, jeżeli nie to sprawdzamy czy jest w prototype

- łańcu h prototypów: Object.prototype -> Array, Number, String, Function,Boolean,Date,RegExp
