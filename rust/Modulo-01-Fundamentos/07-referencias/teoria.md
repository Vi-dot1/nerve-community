# Referencias

Crear una referencia es una forma de obtener acceso a una variable sin copiarla o pasarla. Esencialmente es pedir *prestado* acceso a esta:
```Rust
let var = String::from("Palabra");;
let var_ref = &var;

// Tenemos acceso a var, sin usar var
println!("{var_ref}");
```
Es el equivalente a tener el numero contacto de una variable, nos permite acceder a ella sin necesariamente este presente.

## Reglas de Prestamo
Rust pone limitaciones en como se pueden usar referencias conocidas como reglas de prestamo. 

Esencialmente existen dos formas de manejar referencias a una variable: 

* *Multiples* referencias **no mutables**
* *Una* referencia **mutable**

En terminos practicos, significa que si creamos una referencia con `mut` no podemos mas, pero si hacemos una referencia sin `mut` podemos crear mas referencias siempre y cuando ninguna sea `mut`.

Ten en cuenta que esto no suele crear errores hasta que se usa la referencia.
```Rust
let mut var = 24;
let mut var_ref1 = &mut var;

let var_ref2 = &var;

println!("{var_ref1}"); // Error!
```
Las referencias se volveras una herramienta de extrema importancia mas adelante en este curso.