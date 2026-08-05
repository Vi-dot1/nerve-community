# Teoría: Variables
> Se esta omitiendo escribir `main` por simplicidad, 
> Si estas copiando los ejemplos asegurate de escribirlos ahi para que funcionen

Variable nos permiten guardar datos, para crear una variable en Rust usamos `let` seguido por el nombre que le queremos dar a la variable, seguido de asignarles un valor.
```Rust
let variable = 5;
```

Podemos nombrar una variable como queramos siempre y cuando sea valido, un nombre es valido si cumple las sisguientes condiciones:
-  Deben empiezar con una letra  o `_`.
- Solo pueden contener letras, números y `_`.
- No debe usar palabras reservadas por el lenguaje. *(por ejemplo: `let`)*

Podemos usar `println!` imprimir el valor de una variable, puedes anexarlas dentro un mensaje dentro de llaves `{}`, sea dentro del propio mensaje o como parametro adicional
```Rust
let variable = 5;

// Directamente en el mensaje
println!("variable = {variable}");

// Como parametros extra
println!("variable = {}", variable);
```

Incluso podemos imprimir varias variables en un solo mensaje. 
```Rust
let a = 1;
let b = String::from("2");
let c = 3.0;

// Directamente en el mensaje
println!("{a}-{b}-{c}");

// Como parametros extra
println!("{}>{}>{}", a, b, c);
```

Por ahora imprimir variables sera nuestra forma principal de usarlas y comprobar que valor contienen.

## Particularidades de Rust
Rust cuenta con una serie de peculiaridades sobre otros lenguajes, mayormente debido a su enfoque en seguridad de datos.

Por los momentos no tienes que molestarte en entender completamente el porque de estos comportamiento, pero tomalos en cuenta a la hora de escribir variables.

### Modificar variables
En Rust variables son "*inmutables*" por defecto; es decir, que no podemos modificar su valor, en orden de poder modificar una variable debemos marcarla como `mut` en su declaracion
```Rust
let mut n1 = 1;
n1 = n1 + 1;

let n2 = 2;
n2 = n2 + 1; // Error! n2 no es mutable
```

### Asignar variables
Otra particularidad importante es como al asignar una variable dentro de otra, la variable original queda invalidada. 
```Rust
fn main() {
    let n1 = String::from("palabra");
    let n2 = n1;

    println!("{}", s2);
    println!("{}", s1); // Error! s1 ya no es válido
}
```
Esto sucedo con ciertos datos que se consideran demasiado grandes para copiarse, veremos un poco mas sobre cuales son y los tipos de variables en el siguiente nivel.

## Leyendo desde terminal

Un concepto mas que vamos a añadir para que puedas experimentar mas con variables es como leer datos desde la terminal guardarlo en una variable.
```Rust
use std::io; // <-- Import

fn main() {
    let mut input = String::new();
    io::stdin().read_line(&mut input).expect("Error al leer");
    let input = input.trim();

    println!("Leído: {}", input);
}
```
La primera linea importa el modulo estandar para input `std::io`, el cual nos da acceso a funciones para leer texto directamente a la terminal

Lo mas importante aqui es la 4ta y 5ta linea:
```Rust
    io::stdin().read_line(&mut input).expect("Error al leer");
```

Aqui puedes ver una serie de funciones escritas una despues de la siguiente, que es muy común en ell leguaje, cada funcion aqui funciona como un paso en una linea de ensamblaje:

1. `io::stdin()` obtiene la entrada estándar.

2. `.read_line(&mut input)` mete lo que escribiste en la cadena `input`.
3. `.expect("Error al leer")` hace que el programa falle con ese mensaje si ocurre un error, puedes poner el mensaje que te apetezca.
4. `input.trim()` limpia espacios que pueda haber antes o despues del texto leido (`"  Hola Mundo    "` -> `"Hola Mundo"`)

El `&mut` antes de `input` indica una referencia mutable, que la función necesita modificarla. Se explicara mejor que es una referencia y como se usar mas adelante en este curso.

Lo mostrado aqui es un poco avanzado comparado a lo que hemos hablado hasta ahora, recomiendo particularmente que pruebes esto por tu cuenta y experimentes.