## Dziedziczenie prototypowe

- każda funkcje posiada obiekt prototype

Array.prorotype = {}

- przeszukiwanie: sprawdzanie czy na obiekcie jest metoda, jeżeli nie to sprawdzamy czy jest w prototype

- łańcu h prototypów: Object.prototype -> Array, Number, String, Function,Boolean,Date,RegExp
