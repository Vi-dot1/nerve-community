# Tipos de Datos 2

En el nivel anterior hablamos de datos y dimos a entender los datos primitivos, pero si has visto los ejemplos te preguntaras ¿Y que pasa con los *string*?

```Rust
let string: String = String::from("String");
```

A diferencia de otros tipos de datos que hemos visto, `String` no es un dato primitivo sino *compuesto*, eso quiere decir que esta formado de multiples datos primitivos.

### Explorando `String`
Es un dato formado como una cadena de caracteres la cual puede incrementar su tamaño dinamicamente, la cual permite guardar y modificar texto.

```Rust
// Podemos crear un string de 2 formas:
let mut string1: String = String::from("Hola");
let string2: String = "cafe".to_string();

// Concadenar (agregar texto al final)
// debe ser mutable
string1 += " Mundo";

// Se puede imprimir directamente
println!("{string1}, quiero {string2}");
```

Tienen multiples usos y algunas variaciones que veremos mas adelante, por ahora es util que uses strings creados con `String::from()` y `"palabra".to_string()`.


## Datos Compuestos

Son tipos de datos mas complejos que los datos primitivos, siendo formados de multiples primitivos, algunos datos compuesto, esta complejidad viene con ciertas ventajas a la hora de lidiar con estos.

### Pertenencia o Ownership

Un compuesto al poder ser mucho mas complejo que un primitivo, la particularidad de Rust al asignar un data con otro que mencionamos en niveles anteriores se cumple.

A esto se le conoce como *Ownership*, y es un concepto inherente de Rust pero importante en este (tanto que veo necesario mencionarlo 3 veces).

## Creando tu propio dato

Puedes crear tus propios tipos de datos formados por otros tipos de datos, podemos declararlos usando `struct` seguido de un nombre y llaves;

```Rust
struct Persona {
    nombre: String,
    edad: i32
};

fn main() {
    let p = Persona{nombre: "Victor", edad: 20};
    
    // Debido al uso de punto, no podemos encadenarlas directamente
    println!("{} tiene {} años", p.nombre, p.edad)
}
```
Podemos crear cuantos de este nuevo dato como queramos, no solo limitados a primitivos, permitiendonos representar informacion mas compleja a traves de multiples datos.

Mismas reglas de mutabilidad aplican solo pudiendo modificarlo despues de creacion si lo declaramos `mut`.