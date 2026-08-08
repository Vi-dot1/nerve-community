# Tipos de Datos 1

Algo que habrás notado es que no todas las variables son iguales, algunas almacenan texto, otras valores enteros y otras numeros naturales, etc.

``` Rust
let n = 12;                     // Entero
let f = 4.8;                    // Flotante
let t = String::from("hola");   // String
let b = true;                   // Bool
```

El *tipo* de una variable se refiere al tipo de dato que almacena, algunos lenguajes son flexibles y permiten que cualquier variable almacene cualquier tipo de dato mientras que otros imponen reglas mas estrictas.

## Tipado de Variables 
Rust funciona de la segunda forma, cuando declaras una variable y le asignas un tipo, esta se considera del tipo del dato asignado, impidiendole almacenar otros tipos de datos.
```Rust
let n = 12;

n = false; // Error! mismatched types
```
Este se le llama *tipado estatico*, es importante tomarlo en cuenta al pasar de lenguajes con *tipado dinamico* como JavaScript o Python, donde una variable puede aceptar cualquier tipo de dato.

Tambien es posible especificar el tipo de una variable en su declaracion para que quede claro que tipo de dato se espera que contenga la variable.
```Rust
let n:i32 = 12;
```

## Datos Primitivos

Son los tipos de datos más basicos y simples que existen, se le dice primitivo por el tipo de informacion que almacenan, siendo un numero, una letra, etc...

A continuacion se presenta una tabla con todos los tipos de datos que se consideran primitivos.

| Tipo | Representaciones | Ejemplo | Descripcion |
|---|---|---|---|
| Entero | `i8`, `i16`, `i32`, `i64`, `i128`, `isize` | `let x: i32 = 5;` | numero entero |
| Entero sin signo | `u8`, `u16`, `u32`, `u64`, `u128`, `usize` | `let x: u32 = 5;` | numero entero que solo puede representar valores positivos |
| Flotante | `f32`, `f64` | `let x: f64 = 3.14;` | Numero natural, capaz de tener una parte decimal |
| Booleano | `bool` | `let x: bool = true;` | Valor dos posibles valores: Vedadero y Falso. Suele obtenerse de comparaciones logicas |
| Caracter | `char` | `let x: char = 'A';` | Capaz de guardar un solo simbolo, letra o incluso un emoji |
| Vacio o Nulo | `()` | `let x: () = ();` | Representa la falta de un valor |

Ahora, primero que todo no te asustes, si bien algunos tipos tienen varias representaciones realmente son lo mismo, lo que cambia realmente es su tamaño, pero eso actualmente no nos concierne.

Si quieres especificar el tipo de dato en enteros o flotantes su version de 32 bits (`i32`, `u32` y `f32`) suelen bastar para la mayoria de casos, comprenderas mejor la necesidad de tener diferentes tipos mas adelante.

### Asignacion con valores primitivos

Si recuerdas bien la seccion anterior, recordaras que hablamos de una particularidad donde una variable en Rust puede ser invalidada al asignarla a otra variable, esto no sucede con valores primitivos

```Rust
let n1 = 12;
let n2 = n1;
    
println!("{n1}"); // Ok!
```

Como se dijo, esto solo sucede con ciertos tipos de datos que se consideran demasiado grandes para copiarse, los tipos primitivos son por su naturaleza relativamente pequeños, lo que permite copiarlos sin problema.