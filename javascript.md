
### podstawy

- zawsze dodawaj **var** przed nazwa zmiennej (inaczej globalna)

- porównywanie wartości oraz **typu**: '==="

- **typeof** imie

### pętle

- for-in

`for(var key in person){`

`  console.log(key + ": " + person[key]);`

`}`

### obiekty

- odwołania: `person.lastname` lub `person[lastname]`

- przypisanie `person.lastname = "ee";`

- usuwanie właściwości obiektów:  `delete person.age;`

- przekazywanie obiektów przez referencje: `var person2 = person; person2.age = changed_value;`

- funkcje obiektów: `var person = { sayHello : function(){ this.age}};`

- porównywanie referencji do obiektów: `if(person === person2)`

### tablice

