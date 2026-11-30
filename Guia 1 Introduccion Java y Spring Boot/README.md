# Java con Spring Boot: Sesión 1

**Introducción y primera API REST** · Tecnólogo en Análisis y Desarrollo de Software, 5.º trimestre

En esta sesión preparé mi entorno de desarrollo y construí mi primera API REST con Spring Boot. Estos son mis apuntes sobre lo que aprendí y lo que desarrollé.

## Tabla de contenido

1. [Qué aprendí](#1-qué-aprendí)
2. [Conceptos técnicos](#2-conceptos-técnicos)
3. [Cómo preparé el entorno](#3-cómo-preparé-el-entorno)
4. [Cómo creé el proyecto](#4-cómo-creé-el-proyecto)
5. [Mi primera API](#5-mi-primera-api)
6. [Ejercicios que desarrollé](#6-ejercicios-que-desarrollé)
7. [Pruebas y configuración](#7-pruebas-y-configuración)
8. [Errores frecuentes que tengo presentes](#8-errores-frecuentes-que-tengo-presentes)
9. [Conclusiones](#9-conclusiones)

---

## 1. Qué aprendí

- Entender cómo se relacionan Java, la JVM, el JDK y Spring Boot.
- Instalar el JDK 21 y verificarlo desde la terminal.
- Generar un proyecto con Spring Initializr y reconocer su estructura.
- Ejecutar la aplicación y leer los mensajes de arranque.
- Crear endpoints con `@RestController`, `@GetMapping` y `@PathVariable`.
- Devolver datos en formato JSON.
- Probar la API y entender los códigos 200, 404 y 500.
- Cambiar la configuración desde `application.properties`.

## 2. Conceptos técnicos

| Concepto | Lo que entendí |
|---|---|
| **Java** | Lenguaje orientado a objetos. Se compila a *bytecode*, por eso funciona en Windows, Mac o Linux. |
| **Bytecode** | Código intermedio que ejecuta la JVM, no el procesador directamente. |
| **JVM** | Motor que ejecuta los programas Java. |
| **JRE** | La JVM más las librerías necesarias para ejecutar programas. |
| **JDK** | El JRE más el compilador (`javac`) y herramientas. Es lo que necesito para desarrollar. |
| **Spring Boot** | Framework que simplifica crear aplicaciones Java: configuración automática, servidor embebido y dependencias compatibles. |
| **API REST** | Un cliente envía una petición HTTP y el servidor responde con datos, normalmente en JSON. |
| **Maven / `pom.xml`** | Descarga las dependencias y construye el proyecto. |
| **Maven Wrapper (`mvnw`)** | Scripts incluidos en el proyecto para ejecutar Maven sin instalarlo aparte. |
| **Starter** | Paquete que agrupa lo necesario para una función. En mi proyecto, `spring-boot-starter-webmvc`. |
| **Spring Initializr** | Web oficial ([start.spring.io](https://start.spring.io)) que genera la estructura base del proyecto. |
| **Tomcat embebido** | Servidor web que va dentro de la aplicación, sin instalar nada aparte. Usa el puerto 8080 por defecto. |
| **`PATH` y `JAVA_HOME`** | `PATH` permite ejecutar `java` desde cualquier carpeta; `JAVA_HOME` le indica a Maven dónde está Java. |
| **IDE** | Editor donde escribo y ejecuto el código, con autocompletado y detección de errores. |
| **JSON** | Formato de datos clave-valor. Spring lo genera automáticamente con la librería **Jackson**. |

### Anotaciones de Spring

| Anotación | Qué hace |
|---|---|
| `@SpringBootApplication` | Activa la configuración automática y el escaneo de componentes. |
| `@RestController` | Marca una clase que atiende peticiones web y devuelve datos directamente. |
| `@GetMapping("/ruta")` | Ejecuta el método cuando llega una petición GET a esa ruta. |
| `@PathVariable` | Toma un valor de la URL (por ejemplo `{nombre}`) y lo entrega al método. |
| `@SpringBootTest` | Levanta la aplicación dentro de una prueba automática. |

## 3. Cómo preparé el entorno

1. Descargué el **JDK 21 (LTS)** de [adoptium.net](https://adoptium.net) y, en Windows, activé *Set JAVA_HOME variable* y *Add to PATH*.
2. Verifiqué la instalación en la terminal:

   ```bash
   java -version
   javac -version
   ```

   Ambos deben mostrar algo como `openjdk version "21.0.x"`. Si `java` funciona pero `javac` no, tengo solo el JRE y debo instalar el JDK.
3. Instalé el IDE: **IntelliJ IDEA Community** (alternativa: VS Code con *Extension Pack for Java* y *Spring Boot Extension Pack*).

## 4. Cómo creé el proyecto

En [start.spring.io](https://start.spring.io) configuré:

| Campo | Valor |
|---|---|
| Project | Maven |
| Language | Java |
| Spring Boot | 4.2.0 |
| Group | `com.example` |
| Artifact | `demo` |
| Packaging | Jar |
| Java | 21 (debe coincidir con el JDK instalado) |
| Dependencia | Spring Web |

Descomprimí el `.zip` y abrí la carpeta `demo` (la que contiene `pom.xml`) en el IDE. Esperé a que terminara de descargar las dependencias antes de ejecutar.

### Estructura de mi proyecto

```text
demo/
├── .mvn/wrapper/maven-wrapper.properties  ← configuración del Maven Wrapper
├── mvnw, mvnw.cmd                         ← scripts para ejecutar Maven
├── .gitignore, .gitattributes             ← archivos de configuración de Git
├── HELP.md                                ← ayuda generada por Initializr
├── pom.xml                                ← dependencias y configuración de Maven
└── src/
    ├── main/
    │   ├── java/com/example/demo/
    │   │   ├── DemoApplication.java       ← punto de entrada de la aplicación
    │   │   ├── HolaController.java        ← endpoints de la guía
    │   │   ├── Ejercicio1Controller.java  ← ejercicio 1
    │   │   ├── Ejercicio2Controller.java  ← ejercicio 2
    │   │   └── Ejercicio3Controller.java  ← ejercicio 3
    │   └── resources/
    │       └── application.properties     ← configuración (nombre y puerto)
    └── test/java/com/example/demo/
        └── DemoApplicationTests.java      ← prueba automática de arranque
```

> Al compilar, Maven también genera una carpeta `target/` con los archivos compilados. No la subo al repositorio.

### `pom.xml`: lo más importante

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>4.2.0</version>
</parent>

<properties>
    <java.version>21</java.version>
</properties>

<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-webmvc</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-webmvc-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

- `spring-boot-starter-parent` fija la versión de Spring Boot y de las dependencias compatibles.
- `java.version` debe coincidir con el JDK instalado.
- El starter `webmvc` aporta lo necesario para crear la API y el servidor Tomcat embebido.
- El starter de pruebas (`scope` `test`) solo se usa al probar.

### Clase principal

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

- `main` es el método que Java ejecuta primero.
- `SpringApplication.run` arranca Spring y el servidor web.

### Prueba automática incluida

```java
@SpringBootTest
class DemoApplicationTests {

    @Test
    void contextLoads() {
    }
}
```

Esta prueba, generada por Initializr, comprueba que la aplicación de Spring puede arrancar.

### Primera ejecución

Al ejecutar `DemoApplication` busqué estas líneas en la consola:

```text
Tomcat started on port 8080 (http)
Started DemoApplication in 1.5 seconds
```

Aún no había endpoints, así que `localhost:8080` mostraba un error **404**. Es normal: demuestra que el servidor está vivo.

## 5. Mi primera API

Creé la clase `HolaController` con tres endpoints de práctica:

```java
package com.example.demo;

import java.util.Map;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HolaController {

    @GetMapping("/hola")
    public String saludar() {
        return "¡Hola desde Spring Boot!";
    }

    @GetMapping("/saludo/{nombre}")
    public String saludoPersonalizado(@PathVariable String nombre) {
        return "Hola, " + nombre + "!";
    }

    @GetMapping("/info")
    public Map<String, Object> info() {
        return Map.of(
            "curso", "Java con Spring Boot",
            "sesion", 1,
            "activo", true
        );
    }
}
```

**Qué pasa cuando visito `http://localhost:9090/hola`:**

```text
Navegador → petición GET /hola → Tomcat → HolaController.saludar() → respuesta → Navegador
```

- `{nombre}` es una variable dentro de la ruta y `@PathVariable` la entrega al método.
- `Map` guarda pares clave-valor y Jackson lo convierte a JSON, por ejemplo en `/info`:

  ```json
  {"curso":"Java con Spring Boot","sesion":1,"activo":true}
  ```

## 6. Ejercicios que desarrollé

Cada ejercicio quedó en su propio controlador, dentro del mismo paquete `com.example.demo` para que Spring los encuentre.

| Ejercicio | Ruta | Devuelve | Tipo |
|---|---|---|---|
| 1 (básico) | `/despedida/{nombre}` | `Hasta Luego, {nombre}!` | Texto |
| 2 (intermedio) | `/perfil` | JSON con `nombre`, `ciudad` y `lenguajefavorito` | JSON |
| 3 (reto) | `/suma/{a}/{b}` | JSON con `a`, `b` y `resultado` | JSON |

### Ejercicio 1: `/despedida/{nombre}`

```java
@RestController
public class Ejercicio1Controller {

    @GetMapping("/despedida/{nombre}")
    public String saludoPersonalizado(@PathVariable String nombre) {
        return "Hasta Luego, " + nombre + "!";
    }
}
```

Practiqué el uso de `@PathVariable` con otro mensaje, igual que en `/saludo/{nombre}`.

### Ejercicio 2: `/perfil`

```java
@RestController
public class Ejercicio2Controller {

    @GetMapping("/perfil")
    public Map<String, Object> info() {
        return Map.of(
            "nombre", "Fernando",
            "ciudad", "Medellin",
            "lenguajefavorito", "ingles"
        );
    }
}
```

Practiqué devolver JSON con un `Map<String, Object>` de tres claves. Como `Map.of` no garantiza el orden, las claves pueden aparecer en cualquier orden en el JSON.

### Ejercicio 3: `/suma/{a}/{b}`

```java
@RestController
public class Ejercicio3Controller {

    @GetMapping("/suma/{a}/{b}")
    public Map<String, Object> suma(@PathVariable int a, @PathVariable int b) {
        return Map.of(
            "a", a,
            "b", b,
            "resultado", a + b
        );
    }
}
```

Practiqué recibir dos parámetros de ruta de tipo `int`: Spring convierte el texto de la URL a número automáticamente. En lugar de devolver solo el número, decidí devolver un JSON con los dos operandos y el resultado, para que la respuesta sea más clara.

## 7. Pruebas y configuración

Probé la API con una herramienta dedicada (Postman, Thunder Client o Insomnia), porque el navegador solo hace peticiones GET. Con ella veo el cuerpo JSON, el código de estado y las cabeceras (`Content-Type: application/json`).

| Código | Significado |
|:---:|---|
| **200** | OK: la petición fue exitosa. |
| **404** | Not Found: la ruta no existe. |
| **500** | Internal Server Error: falló algo en el servidor. |

Mi `src/main/resources/application.properties` quedó así:

```properties
spring.application.name=demo
server.port=9090
```

- `spring.application.name` es el nombre de la aplicación, generado por Initializr.
- `server.port=9090` cambia el puerto, así que mis endpoints responden en `http://localhost:9090/...`.

`application.properties` centraliza la configuración sin tocar el código.

## 8. Errores frecuentes que tengo presentes

| Síntoma | Causa probable | Solución |
|---|---|---|
| `Port 8080 was already in use` | Otra aplicación usa el puerto | Cerrarla o usar `server.port=9090` |
| `release version 21 not supported` | JDK menor al del proyecto | Instalar JDK 21 o regenerar el proyecto |
| 404 en `/hola` | Controlador fuera del paquete base | Moverlo a `com.example.demo` |
| *Whitelabel Error Page* | La ruta no existe | Revisar la URL y el `@GetMapping` |
| Maven no descarga dependencias | Sin internet o firewall | Verificar conexión y recargar el proyecto Maven |
| Los cambios no se reflejan | La app sigue con el código viejo | Detener y volver a ejecutar |
| El proyecto no compila | Un carácter suelto o falta un `import` | Leer el mensaje de error del IDE y revisar esa línea |

## 9. Conclusiones

- Java compila a bytecode que ejecuta la JVM; el JDK es lo necesario para desarrollar.
- Spring Boot me ahorra configuración gracias a su servidor embebido y a los *starters*.
- Un controlador conecta rutas HTTP con métodos Java mediante anotaciones.
- Con `@PathVariable` la respuesta puede depender de lo que envía el cliente.
- Spring convierte automáticamente un `Map` en JSON.
- Separar cada ejercicio en su propio controlador mantiene el código ordenado.
- Lo que sigue: repasar variables, tipos de datos, `if/else` y ciclos, y leer qué es una clase y un objeto para la Sesión 2.

---

*Fuente: guía «Java con Spring Boot, Sesión 1» (Centro de Servicios Financieros).*
