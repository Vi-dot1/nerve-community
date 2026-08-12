# Teoría: 
Una computadora al final del día no es mas que una maquina, la cual necesita instrucciones **claras** para saber que hacer. 

Esto significa que para hacer que la computadora nos *"hable"*, tenemos que especificar támbien que queremos que nos diga exactamente y cómo.
### Empezando con Rust
Antes de empezar a escribir codigo necesitamos ver donde vamos a escribirlo, para Rust es necesita instalar el lenguaje y sus utilidades, que puedes obtener [desde su pagina oficial](https://rust-lang.org/tools/install/)
Una vez configurado todo, puedes escribir lo siguiente en terminal para crear un proyecto

```bash
cargo new <nombre-de-proyecto>
```

Esto creara una carpeta con el nombre del proyecto, con una carpeta `src` que contiene un archivo `main.rs` donde podemos empezar a escribir nuestro programa. 

Para ejecutar podemos desde la terminal entrar a la carpeta y escribir `cargo run`
```
cd <nombre-de-proyecto>
cargo run
```

### Entendiendo `main`
`main` no es mas que el punto de inicio de nuestro programa, la computadora siempre empezara a leer instrucciones desde `main`.
```Rust
fn main {
    /* Tu codigo aqui*/
}
```
La expresion `fn` y los parentesis nos indican que `main` es una funcion, es posible hacer otras funciones pero por ahora nos limitaremos solo a escribir instrucciones.

### Imprimiendo en Pantalla
Para que la computadora se comunique, usaremos `println!()` para hacer que la computadora nos devuelva un mensaje.
#### Que es `println!`?
Es el analogo en rust a la funcion `print()` usada para escribir directamente en terminal *(tecnicamente no es una funcion como tal, pero por simplicidad la trataremos como una)*

Habras notado que en `main` hay una linea usandola, podemos denotar un par de cosas:

* Lo que esta dentro de los parentesis *`()`* es lo que se va a imprimir con `println!`.
* las comillas *`""`* sirven para indicar el texto que queremos imprimir.
* Se usa punto y coma `;` al final de la instruccion.

Juega con el programa un rato, cambia el texto que se imprime, escribe otro `println!` arriba o abajo del que ya esta, sientete comodo escribiendo codigo.

```Rust
fn main {
    // OJO: Todo lo marcado en verde no se ejecuta
    /*
        Estos son comentarios, nos permiten hacer notas
        en nuestros programas sin modificar sintaxis
    */
    println!("Hola mundo");
    println!("Quiero cafe");
}
```

Si este da error asegurate de escribir bien *"println!"* y que esta cumpla los puntos que marcamos arriba. Una vez te sientas cómodo, puedes pasar al archivo `reto.md`
