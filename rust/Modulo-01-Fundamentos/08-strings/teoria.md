# Mas sobre strings

Ya desde niveles anteriores nos hemos familiarizado con los strings, un tipo de data compuesto que podemos usar para guardar letras, simbolos y numeros.

Te habras dado cuenta que cada que creamos un strin a sido usando a traves de `String::from` o `to_string`, pero entonces ¿Que nos impide asignar un string directamente?

```Rust
let string = "Hola";
```

Vamos a salirnos un poco de las bases solo para mostrar porque no podemos crear un `String` de esta forma, la siguiente linea imprime el tipo de una variable.

```Rust
println!("{}", std::any::type_name_of_val(&var));
```

Entonces ¿Que sucede si imprimimos el tipo de `string`? Pues `String` ¿Verdad?
```Rust
let string = "Hola";
println!("string es de tipo: '{}'", std::any::type_name_of_val(&string));
```
¿Entonces que es esto? Notaras que el tipo dado por un string creado de forma suelta tiene un tipo de dato diferente. A diferencia de otros lenguajes Rust tiene mas de un tipo para representar strings.
```Bash
string es de tipo '&str'
```

## Entendiendo `&str`

Representa la forma mas literal y simple de un string, siendo solo un dato estatico que no puede ser modificado como un `String`.

```Rust
let string = "Hola";

string += " Mundo"; // Error!
```
La mayor ventaja que tiene `&str` a la hora de crear strings que no se necesitan modificar y al obtener referencias a `String`.


Podemos obtener obtener un `&str` desde la referencia de un `String`, siendo mas simple de manejar y mas practico cuando solo queremos leerlo.
```Rust
let string:String = "Hola".to_string();

let str_ref:&str = &string;
```
Esta funcionalidad nos resultara mas util en el siguiente modulo, por ahora se consciente al respecto.