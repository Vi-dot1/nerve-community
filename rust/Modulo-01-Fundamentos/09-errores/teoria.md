# Errores

Como ultimo tema para este explicaremos un poco mejor como funcionan los errores en Rust. En caso de encontrarse con un error nuestro programa *"entrara en panico"* y crasheara inmediatamente.

Ya vimos antes la necesidad de agregar `unwrap` o `expect` despues de ciertas operaciones en caso de que fallen.

```Rust
let mut string:String = String::new();
io::stdin().read_line(&mut input).expect("Error al leer");
```

Operaciones que nos den un valor de vuelta lo devolveran de forma "empaquetada", el cual tenemos que abrir para obtener el dato que queremos. Esto es en caso que la operacion falle.

En lugar de crashear inmediatamente, Rust simplemente empaca el resultado de lo que sea que querias y te deja a ti ver que haces con el.

Mas adelante veremos formas de tomar ventaja de esto.