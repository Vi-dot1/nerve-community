# Aritmetica de datos

Ahora que ya entendemos como operar con variables, pero en orden de poder crear programas con un uso real tenemos que poder realizar operaciones con variables.
```Rust
let n1:i32 = 2;
let n2:i32 = 2*n1;

let sum:i32 = n2/n1;
```
### Operadores aritmeticos

Podemos realizar las 4 operaciones matematicas basicas usando los siguientes simbolos, funcionan en cualquier dato que sea entero o flotante.
* **Suma** -> (`+`)  
* **Resta** -> (`-`) 
* **Multiplicacion** -> (`*`)  
* **Divicion** -> (`/`)

Una operacion siempre va a retornar un resultado, el cual podemos asignar directamente a una variable o para modificar el valor de una variable existente
```Rust
let sum = 2+2; // 4
let res = 2-2; // 0
let mul = 2*3; // 6
let div = 4/2; // 2
```
Tambien podemos agregar una igualdad (`=`) para modificar el valor de una variable sumando, restando, multiplicando o dividiendola por atro dato.
```Rust
// No esta demas decir que tiene que ser mutable
let mut n = 2;

// Sumar 2 a n
n += 2;
println!("{n}");

// Resta 1 a n 
n -= 1;
println!("{n}");

// Multiplicalo n por 4
n *= 4;
println!("{n}");

// Divide n entre 6
n /= 6;
println!("{n}");
```

### Operaciones Booleanas
Otro tipo de operaciones que muy comunes son aquellas que retornan un valor booleano:

|Operacion|Operador|Retorna `true` si|
|---|---|---|
**Igual que**|`==`| Ambos valores son iguales
**Diferente que**|`!=`| Ambos valores son diferentes
**Mayor que**|`>`| Valor a la izquierda es mayor que la derecha
**Menor que**|`<`| Valor a la izquierda es menor que la derecha
**Mayor o igual que**|`>=`| Valor a la izquierda es mayor o igual que la derecha
**Menor o igual que**|`<=`| Valor a la izquierda es menor o igual que la derecha

Se pueden usar para validar datos, comprobando si estas cumplen con ciertas condiciones.

```Rust
let a = 4;
let b = 2;

println!("a > b?");
println!("{}", a>b );

println!("a = b?");
println!("{}", a==b );
```

Tambien podemos encadenar operaciones usando *axiomas*, las dos mas importantes son son `&&`, `||` y `^`.

* `a && b` -> `true` si `a` y `b` son `true`
* `a || b` -> `true` si `a`, `b` o ambas son `true`
* `a ^ b`  -> `true` si `a` o `b` son `true`, pero no ambas

Esto nos permite evaluar varias condiciones en una sola operacion, puediendo ser mas especificos de lo que queremos validar
```Rust
let a = 4;
let b = 2;

println!("a > b y a = b?");
println!("{}", a>b && a==b );

println!("a > b o a = b?");
println!("{}", a>b || a==b );
```
