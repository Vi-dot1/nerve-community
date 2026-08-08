# Leyendo desde terminal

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
