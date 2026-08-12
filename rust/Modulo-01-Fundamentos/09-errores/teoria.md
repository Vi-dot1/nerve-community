# Manejo basico de errores

Como ultimo tema para este explicaremos un poco mejor como funcionan los errores en Rust. 

Ya vimos antes la necesidad de agregar `unwrap` o `expect` despues de ciertas operaciones en caso de que fallen.

```Rust
let mut string:String = String::new();
io::stdin().read_line(&mut input).expect("Error al leer");
```

Operaciones que nos den un valor de vuelta lo devolveran de forma "empaquetada", 