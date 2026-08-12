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

Aqui puedes ver una serie de funciones escritas una despues de la siguiente, cada funcion aqui funciona como un paso en una linea de ensamblaje:

1. `io::stdin()` obtiene la entrada estándar.

2. `.read_line(&mut input)` mete lo que escribiste en la cadena `input`.

3. `.expect("Error al leer")` hace que el programa falle con ese mensaje si ocurre un error, puedes poner el mensaje que te apetezca.

4. `input.trim()` limpia espacios que pueda haber antes o despues del texto leido (`"  Hola Mundo    "` -> `"Hola Mundo"`)

5. El `&mut` antes de `input` indica una referencia mutable, que le permite a la función obtener y modificar la variable sin moverla. 

Se explicara mejor aspectos como **referencias** y como se usar mas adelante en este curso.

## Convertir `String` a otros tipos

Todo el input que pidamos desde `read_line` siempre sera como `String`, ya que no podemos estar seguros lo que el usuario va a ingresar.

```Rust
let mut input = String::new();

io::stdin().read_line(&mut input).expect("Error al leer");
let input = input.trim();
    
let n:i32 = input; // Error!
```

Podemos obtener otros tipos de datos desde un `String` parseandolo, posible gracias a la funcion `parse`, el `unwrap` cumple una funcion similar a `expect`, solo sin agregar un mensaje en caso de que ocurra un fallo.

```Rust
let n:i32 = input.parse().unwrap();
```

Rust puede inferir a que tipo de dato debe tratar de parsear el valor por el tipo de dato la varaible a la tratemos de asignarla

Tambien se puede especificar a que tipo de dato se debe parsear la variable, cambiando un poco la sintaxis.

```Rust
let n = input.parse::<i32>().unwrap();
```

Existen casos donde esta Rust no podra inferir el tipo de un valor, dando esta sintaxis puede ser necesaria.