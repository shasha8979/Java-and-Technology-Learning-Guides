# Java con Spring Boot: Sesión 2

**Fundamentos de Java: variables, métodos, clases y objetos** · Tecnólogo en Análisis y Desarrollo de Software, 5.º trimestre

En esta sesión aprendí el Java que hay debajo de Spring Boot: variables, condicionales, ciclos y métodos. Después creé mis primeras clases y objetos y los usé en una API que devuelve JSON. Estos son mis apuntes.

## Tabla de contenido

1. [Qué aprendí](#1-qué-aprendí)
2. [Conceptos técnicos](#2-conceptos-técnicos)
3. [Cómo creé el proyecto](#3-cómo-creé-el-proyecto)
4. [Fundamentos de Java en la práctica](#4-fundamentos-de-java-en-la-práctica)
5. [Clases y objetos](#5-clases-y-objetos)
6. [Integración con Spring Boot](#6-integración-con-spring-boot)
7. [Ejercicios que desarrollé](#7-ejercicios-que-desarrollé)
8. [Errores frecuentes que tengo presentes](#8-errores-frecuentes-que-tengo-presentes)
9. [Conclusiones](#9-conclusiones)

---

## 1. Qué aprendí

- Declarar variables y elegir el tipo de dato correcto.
- Tomar decisiones con `if / else if / else` y operadores.
- Repetir acciones con los ciclos `for` y `while`.
- Crear y reutilizar métodos con parámetros y valor de retorno.
- Crear clases con atributos, constructor, getters y métodos propios.
- Crear objetos con `new` y entender la encapsulación.
- Devolver un objeto o una lista de objetos como JSON desde un endpoint.
- Combinar objetos, métodos y condicionales dentro de un endpoint.

## 2. Conceptos técnicos

| Concepto | Lo que entendí |
|---|---|
| **Variable** | Una caja con nombre donde se guarda un dato. `int stock = 10;` guarda el 10 en una caja llamada `stock`. |
| **Tipo de dato** | Dice qué clase de dato guarda la variable: `int`, `double`, `String`, `boolean`, `char`. |
| **Condicional (`if`)** | Una bifurcación: «si pasa esto, haz aquello; si no, haz otra cosa». |
| **Ciclo (`for`, `while`)** | Repite una acción varias veces sin escribir el código varias veces. |
| **Método** | Bloque de código con nombre que realiza una tarea y se puede reutilizar. Recibe parámetros y entrega un valor de retorno. |
| **Clase** | El molde o plano de algo. Define sus datos (atributos) y sus acciones (métodos). |
| **Objeto** | Una unidad concreta creada a partir de una clase, con sus propios datos. |
| **Atributo** | Variable que pertenece a una clase (por ejemplo, el nombre de un producto). |
| **Constructor** | Método especial que se ejecuta al crear un objeto con `new` y le da sus valores iniciales. |
| **Getter** | Método que permite leer un atributo privado. Spring lo usa para convertir el objeto en JSON. |
| **Encapsulación** | Proteger los datos con `private` y acceder a ellos de forma controlada. |
| **`this`** | Se refiere al objeto actual. |
| **`static`** | Por ahora, así se escriben los métodos de la clase que tiene el `main`. |
| **`void`** | Se declara así un método que no devuelve nada. |
| **Jackson** | Librería que convierte un objeto en JSON usando sus getters. |

> **Analogía que me ayudó:** la clase es el molde de galletas y los objetos son las galletas. Con un mismo molde hago muchas galletas, cada una con su propio sabor (sus datos), pero todas con la misma forma (los mismos atributos y métodos).

## 3. Cómo creé el proyecto

Generé un proyecto nuevo en [start.spring.io](https://start.spring.io):

| Campo | Valor |
|---|---|
| Project | Maven |
| Language | Java |
| Spring Boot | 4.2.0 |
| Group | `com.example` |
| Artifact | `tienda` |
| Java | 21 |
| Dependencia | Spring Web |

### Estructura de mi proyecto

```text
tienda/
├── pom.xml
├── mvnw, mvnw.cmd
├── .gitignore, .gitattributes
└── src/
    ├── main/
    │   ├── java/com/example/tienda/
    │   │   ├── TiendaApplication.java   ← arranca la API
    │   │   ├── TiendaController.java    ← endpoints
    │   │   ├── Producto.java            ← clase Producto
    │   │   ├── Cliente.java             ← clase Cliente (ejercicios)
    │   │   └── Practica.java            ← programa de Java puro con main
    │   └── resources/
    │       └── application.properties
    └── test/java/com/example/tienda/
        └── TiendaApplicationTests.java
```

### Dos formas de ejecutar

| Clase | Qué hace | Cuándo la uso |
|---|---|---|
| `Practica` | Ejecuta solo el código de su `main` y termina. No levanta ningún servidor. | Para practicar Java puro en la consola. |
| `TiendaApplication` | Levanta la API con Tomcat en el puerto 8080. | Para probar los endpoints. |

Un error que debo evitar: pulsar ▶ en `TiendaApplication` cuando quiero ver el resultado de `Practica`.

## 4. Fundamentos de Java en la práctica

Estos ejemplos los practiqué en el `main` de `Practica`, sin servidor.

### 4.1 Clase con `main`

```java
package com.example.tienda;

public class Practica {
    public static void main(String[] args) {
        System.out.println("Hola desde Java puro");
    }
}
```

| Código | Qué hace |
|---|---|
| `public class Practica` | Declara una clase. El nombre debe coincidir con el del archivo (`Practica.java`). |
| `public static void main(String[] args)` | Punto de entrada: lo primero que Java ejecuta. |
| `System.out.println(...)` | Imprime un texto en la consola y salta de línea. |

### 4.2 Variables y tipos de datos

```java
String nombre = "Camiseta";
int stock = 10;
double precio = 45000.0;
boolean disponible = true;

System.out.println("Producto: " + nombre);
System.out.println("Stock: " + stock);
```

| Tipo | Qué guarda | Ejemplo |
|---|---|---|
| `int` | Números enteros | `10`, `-3`, `2500` |
| `double` | Números con decimales | `45000.5`, `3.14` |
| `String` | Texto (comillas dobles) | `"Camiseta"` |
| `boolean` | Verdadero o falso | `true`, `false` |
| `char` | Un solo carácter (comillas simples) | `'A'` |

- **Declarar:** tipo + nombre + `=` + valor + `;`.
- **El operador `+` con texto** une (concatena) textos y valores.
- **Convención:** los nombres de variables empiezan en minúscula y usan camelCase (`precioFinal`).

### 4.3 Operadores y condicionales

```java
if (stock == 0) {
    System.out.println("Agotado");
} else if (stock < 5) {
    System.out.println("Quedan pocas unidades");
} else {
    System.out.println("Stock suficiente");
}

double precioConIva = precio * 1.19;
```

| Operador | Significado |
|---|---|
| `+  -  *  /` | Suma, resta, multiplicación, división |
| `==  !=` | Igual a, distinto de |
| `<  >  <=  >=` | Menor, mayor, menor o igual, mayor o igual |
| `&&  \|\|  !` | Y lógico, O lógico, negación |

> **Error muy común:** un solo `=` **asigna** (`stock = 5`) y dos `==` **comparan** (`stock == 5`). Para comparar textos no uso `==`, uso `equals`: `nombre.equals("Camiseta")`.

### 4.4 Ciclos

```java
// for: repetir 5 veces
for (int i = 1; i <= 5; i++) {
    System.out.println("Unidad " + i);
}

// while: cuenta regresiva
int contador = 3;
while (contador > 0) {
    System.out.println(contador);
    contador--;
}
System.out.println("¡Listo!");
```

| Parte del `for` | Significado |
|---|---|
| `int i = 1` | Inicio: variable contadora que arranca en 1. |
| `i <= 5` | Condición: el ciclo continúa mientras sea verdadera. |
| `i++` | Incremento: suma 1 a `i` en cada vuelta (equivale a `i = i + 1`). |

Uso `for` cuando sé cuántas veces repetir y `while` cuando depende de una condición.

> **Cuidado:** si en un `while` la condición nunca deja de cumplirse (por ejemplo, olvido `contador--`), el programa queda en un ciclo infinito. Se detiene con el cuadrado rojo ■ del IDE.

### 4.5 Métodos

Estos son los métodos que escribí en `Practica`, fuera del `main`:

```java
public static double calcularIva(double precio) {
    return precio * 0.19;
}

public static double calcularDescuento(double precio, double porcentaje) {
    return precio * porcentaje / 100;
}
```

| Parte | Significado |
|---|---|
| `public static` | Por ahora se escribe así en los métodos de la clase con `main`. |
| `double` (antes del nombre) | Tipo de dato que devuelve el método. |
| `calcularIva` | Nombre del método (verbo en camelCase). |
| `(double precio)` | Parámetro: dato que recibe para trabajar. |
| `return ...` | Valor que entrega al terminar. |

Los métodos con `@GetMapping` de la Sesión 1 ya eran métodos: ahora entiendo de dónde vienen su tipo de retorno y sus parámetros.

## 5. Clases y objetos

Con variables sueltas (`nombre`, `precio`, `stock`) manejar 100 productos sería inmanejable. Una clase agrupa los datos y las acciones de un producto en un solo lugar.

### 5.1 La clase `Producto`

```java
package com.example.tienda;

public class Producto {

    // Atributos
    private String nombre;
    private double precio;
    private int stock;

    // Constructor
    public Producto(String nombre, double precio, int stock) {
        this.nombre = nombre;
        this.precio = precio;
        this.stock = stock;
    }

    // Getters
    public String getNombre() {
        return nombre;
    }

    public double getPrecio() {
        return precio;
    }

    public int getStock() {
        return stock;
    }

    // Métodos propios
    public double precioConIva() {
        return precio * 1.19;
    }

    public boolean hayStock(int cantidad) {
        return cantidad <= stock;
    }
}
```

| Elemento | Explicación |
|---|---|
| `private String nombre;` | Atributo. `private` significa que solo se accede desde dentro de la clase. |
| `public Producto(...)` | Constructor: mismo nombre de la clase y sin tipo de retorno. Se ejecuta al crear el objeto. |
| `this.nombre = nombre;` | «El atributo `nombre` de este objeto recibe el parámetro `nombre`». |
| `getNombre()` | Getter: método público para leer el atributo privado. |
| `precioConIva()` | Método propio: calcula algo con los datos del objeto, sin recibir el precio como parámetro. |
| `hayStock(int cantidad)` | Devuelve `true` o `false` según el stock del objeto. |

> **Tip:** en IntelliJ se pueden generar el constructor y los getters con `Alt+Insert`. Esta vez los escribí a mano para entenderlos.

### 5.2 Crear y usar objetos

Un objeto se crea con `new`, llamando al constructor. Este es el `main` de mi `Practica`:

```java
public static void main(String[] args) {
    Producto p1 = new Producto("Camiseta", 45000, 10);
    Producto p2 = new Producto("Gorra", 25000, 0);

    System.out.println(p1.getNombre() + " con IVA: $" + p1.precioConIva());
    System.out.println(p2.getNombre() + " con IVA: $" + p2.precioConIva());

    System.out.println("¿Hay 3 camisetas? " + p1.hayStock(3));
    System.out.println("¿Hay 3 gorras? " + p2.hayStock(3));

    // Ejercicio 3 (reto): tabla de multiplicar del 7
    imprimirTabla(7);
}
```

- `Producto p1` declara una variable cuyo tipo es la clase `Producto`.
- `new Producto(...)` crea el objeto con sus valores iniciales.
- `p1.precioConIva()`: el punto sirve para usar un método de ese objeto concreto.
- `p1` y `p2` son **independientes**: el stock de uno no afecta al otro. Con los datos de mi código, `hayStock(3)` da `true` para la camiseta (stock 10) y `false` para la gorra (stock 0).

### 5.3 Encapsulación

Si en el `main` intento escribir `p1.stock = 5`, el IDE marca error porque `stock` es `private`. Eso es la encapsulación: los datos se protegen y solo se acceden de forma controlada (con getters y métodos).

## 6. Integración con Spring Boot

Ahora uso los objetos en la API para devolver datos en JSON. Mi `TiendaController` tiene estos endpoints de la guía:

```java
package com.example.tienda;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RestController;
import java.util.List;

@RestController
public class TiendaController {

    // Devolver un objeto como JSON
    @GetMapping("/producto")
    public Producto producto() {
        return new Producto("Camiseta", 45000, 10);
    }

    // Devolver una lista de objetos
    @GetMapping("/productos")
    public List<Producto> productos() {
        return List.of(
            new Producto("Camiseta", 45000, 10),
            new Producto("Gorra", 25000, 0),
            new Producto("Zapatos", 120000, 4)
        );
    }

    // Lógica con condicionales en un endpoint
    @GetMapping("/comprar/{cantidad}")
    public String comprar(@PathVariable int cantidad) {
        Producto p = new Producto("Camiseta", 45000, 10);

        if (p.hayStock(cantidad)) {
            double total = p.getPrecio() * cantidad;
            return "Compra exitosa. Total: $" + total;
        } else {
            return "Stock insuficiente. Disponibles: " + p.getStock();
        }
    }
}
```

### 6.1 Objeto como JSON: `/producto`

Al ejecutar `TiendaApplication` y abrir `http://localhost:8080/producto`, la guía indica esta respuesta:

```json
{"nombre":"Camiseta","precio":45000.0,"stock":10}
```

- **Jackson** convierte el objeto en JSON usando sus getters: `getNombre()` produce la clave `"nombre"`.
- `precioConIva()` **no aparece** porque no es un getter (no empieza con `get`). Si se llamara `getPrecioConIva()`, sí aparecería como clave.
- Según la guía, si se comentan los getters la API responde con un error 500, porque Jackson no encuentra propiedades que leer. Eso muestra para qué sirven.

### 6.2 Lista de objetos: `/productos`

`http://localhost:8080/productos` devuelve un arreglo JSON con tres objetos. `List` es una colección ordenada de elementos; la estudiaré a fondo en la Sesión 3. Por ahora sé que sirve para devolver varios objetos a la vez.

### 6.3 Lógica en un endpoint: `/comprar/{cantidad}`

Este endpoint combina todo lo de la sesión: un objeto, un constructor, un método propio (`hayStock`), un getter, un condicional y una variable local. Respuestas esperadas según la guía:

| Petición | Respuesta esperada |
|---|---|
| `/comprar/3` | `Compra exitosa. Total: $135000.0` |
| `/comprar/10` | `Compra exitosa. Total: $450000.0` |
| `/comprar/11` | `Stock insuficiente. Disponibles: 10` |

## 7. Ejercicios que desarrollé

| Nivel | N.º | Qué hice | Dónde |
|---|:---:|---|---|
| Básico | 1 | Clase `Cliente` y endpoint `/cliente` | `Cliente.java`, `TiendaController` |
| Intermedio | 2 | Método `esMayorDeEdad()` y endpoint `/cliente/estado` | `Cliente.java`, `TiendaController` |
| Reto | 3 | Método `imprimirTabla(int numero)` llamado con el 7 | `Practica.java` |

### Ejercicio 1: clase `Cliente` y `/cliente`

```java
public class Cliente {

    private String nombre;
    private String correo;
    private int edad;

    public Cliente(String nombre, String correo, int edad) {
        this.nombre = nombre;
        this.correo = correo;
        this.edad = edad;
    }

    public String getNombre() { return nombre; }
    public String getCorreo() { return correo; }
    public int getEdad() { return edad; }
}
```

Endpoint en `TiendaController`:

```java
@GetMapping("/cliente")
public Cliente cliente() {
    return new Cliente("Ana Gómez", "ana@correo.com", 25);
}
```

Practiqué crear una clase con constructor y getters. Gracias a los getters, Jackson genera el JSON con las claves `nombre`, `correo` y `edad`.

### Ejercicio 2: `esMayorDeEdad()` y `/cliente/estado`

Método agregado a `Cliente`:

```java
public boolean esMayorDeEdad() {
    return edad >= 18;
}
```

Endpoint en `TiendaController`:

```java
@GetMapping("/cliente/estado")
public String estadoCliente() {
    Cliente c = new Cliente("Ana Gómez", "ana@correo.com", 25);

    if (c.esMayorDeEdad()) {
        return "Cliente mayor de edad";
    } else {
        return "Cliente menor de edad";
    }
}
```

Practiqué los métodos propios y los condicionales dentro de un endpoint. Con la edad 25 de mi código, el endpoint responde `Cliente mayor de edad`. Cambiando la edad a menos de 18, respondería `Cliente menor de edad`.

### Ejercicio 3: `imprimirTabla(int numero)`

```java
public static void imprimirTabla(int numero) {
    for (int i = 1; i <= 10; i++) {
        System.out.println(numero + " x " + i + " = " + (numero * i));
    }
}
```

Lo llamo desde el `main` con `imprimirTabla(7);`. Practiqué un método estático con parámetro y un ciclo `for`: imprime las líneas desde `7 x 1 = 7` hasta `7 x 10 = 70`.

## 8. Errores frecuentes que tengo presentes

| Síntoma | Causa probable | Solución |
|---|---|---|
| `cannot find symbol` | Variable o método mal escrito, o falta un `import` | Revisar mayúsculas y minúsculas; usar `Alt+Enter` para importar |
| `incompatible types: possible lossy conversion` | Asignar un `double` a un `int` | Cambiar el tipo a `double` o calcular con decimales |
| `missing return statement` | Método con tipo de retorno pero sin `return` en todos los caminos | Asegurar que cada rama de `if/else` devuelva un valor |
| `Producto` no tiene constructor sin argumentos | Se llamó `new Producto()` sin parámetros | Pasar los tres argumentos que pide el constructor |
| Error 500 al devolver el objeto | La clase no tiene getters | Agregar los getters de cada atributo |
|
