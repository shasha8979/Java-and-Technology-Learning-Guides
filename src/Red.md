# Guía de estudio: el proyecto `tareas` (Sesiones 5 a 8)

**API REST con Spring Boot: MVC, MySQL, validación, seguridad, correos y carga masiva**

Esta guía sigue la evolución de un mismo proyecto, `tareas`, a lo largo de cuatro sesiones. Para cada tema explica **qué es, cómo se escribe y cómo funciona por dentro**.

## Cómo leer esta guía

- El contenido y el código sin marca provienen de las guías originales.
- Los bloques **Por dentro** y **Complemento** son explicaciones o código que añadí para entender mejor. No están en las guías.
- Donde las guías no coinciden entre sí, lo indico con **Ojo**.

## Tabla de contenido

1. [Visión general del proyecto](#1-visión-general-del-proyecto)
2. [Sesión 5: MVC e inyección de dependencias](#2-sesión-5-mvc-e-inyección-de-dependencias)
3. [Sesión 6: persistencia con MySQL y JPA](#3-sesión-6-persistencia-con-mysql-y-jpa)
4. [Sesión 7: validaciones, errores y seguridad](#4-sesión-7-validaciones-errores-y-seguridad)
5. [Sesión 8: correos y carga masiva](#5-sesión-8-correos-y-carga-masiva)
6. [Versión integrada del proyecto](#6-versión-integrada-del-proyecto)
7. [Glosario de anotaciones](#7-glosario-de-anotaciones)
8. [Errores frecuentes](#8-errores-frecuentes)
9. [Preguntas de repaso con respuesta](#9-preguntas-de-repaso-con-respuesta)

---

## 1. Visión general del proyecto

### 1.1 Cómo evoluciona

| Sesión | Qué se agrega | Qué NO cambia para quien usa la API |
|:---:|---|---|
| 4 (punto de partida) | CRUD completo, pero todo dentro del controlador y con datos en una lista | Las rutas `/tareas` y los códigos HTTP |
| **5** | Se reparte el trabajo: Controlador, Servicio y Repositorio (patrón MVC) | El comportamiento externo |
| **6** | Los datos pasan de una lista a MySQL con JPA | El contrato de la API |
| **7** | Validaciones, errores claros y seguridad con roles | Las rutas y los datos válidos |
| **8** | Correos automáticos y carga de tareas desde un CSV | Todo lo anterior |

La idea que une las cuatro sesiones: **se cambia el interior sin romper el exterior**.

### 1.2 Recorrido de una petición (estado final)

```text
Postman
  │  petición HTTP (con usuario y contraseña)
  ▼
Filtros de Spring Security ──► 401 (no autenticado) o 403 (sin permiso)
  │
  ▼
DispatcherServlet ──► TareaController
  │   Jackson convierte el JSON en objeto · @Valid valida los datos
  ▼
TareaService  ──► NotificacionService (@Async: envía el correo en otro hilo)
  │
  ▼
TareaRepository (Spring Data JPA)
  │
  ▼
Hibernate ──SQL──► MySQL

Si algo lanza una excepción ──► ManejadorErrores (@RestControllerAdvice) ──► JSON con el error
```

> **Por dentro (complemento):** Spring Boot arranca un Tomcat embebido. Toda petición pasa primero por una cadena de *filtros* (ahí vive Spring Security) y después llega al `DispatcherServlet`, que decide qué método del controlador la atiende. Por eso un 401 o un 403 ocurre **antes** de que el controlador llegue a ejecutarse.

### 1.3 Ruta de estudio sugerida

1. Entender el **problema** que resuelve cada sesión (primer párrafo de cada sección).
2. Leer el código y explicarlo línea por línea en voz alta.
3. Provocar a propósito cada error de la tabla de la sección 8, para aprender a leer los mensajes.
4. Responder las preguntas de la sección 9 sin mirar las respuestas.

---

## 2. Sesión 5: MVC e inyección de dependencias

### 2.1 El problema

En la sesión 4, el controlador hacía todo: recibía peticiones, guardaba datos en la lista, generaba ids, buscaba y decidía los códigos HTTP. Con pocos endpoints funciona; si mañana los datos pasan a una base de datos, hay que reescribir el controlador entero.

### 2.2 La solución: el patrón MVC

Cada clase tiene **una sola responsabilidad**:

| Componente | Clase | Hace | NO debe hacer |
|---|---|---|---|
| **Controlador** | `TareaController` (`@RestController`) | Recibir la petición, pedir al Modelo lo necesario y responder con el código HTTP | Aplicar reglas de negocio ni tocar los datos |
| **Modelo: reglas** | `TareaService` (`@Service`) | Validar, decidir, calcular | Conocer HTTP (no usa `ResponseEntity`) |
| **Modelo: datos** | `TareaRepository` (`@Repository`) | Guardar, buscar, eliminar | Aplicar reglas de negocio |
| **Modelo: información** | `Tarea` | Representar id, título y estado | Tener lógica de HTTP o de almacenamiento |
| **Vista** | El JSON de la respuesta | Mostrar la información al cliente | Nada se programa a mano: lo genera Spring con Jackson |

> **Analogía de la guía:** un restaurante. El mesero (Controlador) toma el pedido y lleva el plato, pero no cocina. En la cocina, el chef (Servicio) decide cómo prepararlo y la despensa (Repositorio) guarda los ingredientes. El plato servido es la Vista. Se puede cambiar la despensa sin reentrenar al mesero.

### 2.3 Inyección de dependencias

Una **dependencia** es un objeto que otra clase necesita: el controlador depende del servicio y el servicio depende del repositorio.

| Sin inyección (la clase los crea) | Con inyección (Spring los entrega) |
|---|---|
| `private TareaService servicio = new TareaService(new TareaRepository());` | `public TareaController(TareaService servicio) { this.servicio = servicio; }` |
| La clase decide la implementación y queda atada a ella | La clase solo declara qué necesita |
| Cada `new` crea una copia: los datos no se comparten | Spring crea un único objeto (*singleton*) y lo comparte |
| Difícil de cambiar o de probar | Fácil reemplazar el repositorio |

- **Bean:** objeto que Spring crea y administra. `@RestController`, `@Service` y `@Repository` le dicen «crea y gestiona un objeto de esta clase».
- **Contenedor de Spring:** el «almacén» donde viven los beans.
- **Inyección por constructor:** la forma recomendada. La dependencia es parámetro del constructor y se guarda en un atributo `final`.

> **Por dentro (complemento): qué hace Spring al arrancar**
>
> 1. Escanea el paquete de la clase principal y sus subpaquetes buscando clases con anotaciones de componente (`@RestController`, `@Service`, `@Repository`). Por eso una clase fuera de ese paquete no se encuentra.
> 2. Lee los constructores y arma el grafo de dependencias: `TareaController` → `TareaService` → `TareaRepository`.
> 3. Crea los objetos de adentro hacia afuera: primero el repositorio, luego el servicio (entregándole el repositorio) y por último el controlador (entregándole el servicio). Tú no escribes ningún `new`.
> 4. Guarda **una sola instancia** de cada uno. Por eso la lista del repositorio conserva los datos entre peticiones.

### 2.4 `Optional`: representar «puede que no exista»

Antes se devolvía `null` cuando algo no se encontraba, y olvidar comprobarlo causaba errores. `Optional` es una caja que contiene un valor o está vacía.

| Elemento | Qué hace |
|---|---|
| `Optional.of(valor)` | Crea una caja con el valor |
| `Optional.empty()` | Crea una caja vacía |
| `isPresent()` / `isEmpty()` | Indican si hay o no hay valor |
| `get()` | Saca el valor. Solo después de comprobar; si está vacía lanza `NoSuchElementException` |

### 2.5 El código

La clase `Tarea` no cambia respecto a la sesión 4 (id `int`, título, `completada`, constructor vacío, getters y setters).

#### Repositorio: solo guarda, busca y elimina

```java
package com.ejemplo.tareas;

import org.springframework.stereotype.Repository;
import java.util.ArrayList;
import java.util.List;
import java.util.Optional;

@Repository
public class TareaRepository {

    private final List<Tarea> tareas = new ArrayList<>();
    private int siguienteId = 1;

    public TareaRepository() {
        guardar(new Tarea(0, "Aprender Java", false));
        guardar(new Tarea(0, "Practicar Spring Boot", false));
        guardar(new Tarea(0, "Subir el proyecto a GitHub", true));
    }

    public List<Tarea> buscarTodas() {
        return tareas;
    }

    public Optional<Tarea> buscarPorId(int id) {
        for (Tarea t : tareas) {
            if (t.getId() == id) {
                return Optional.of(t);
            }
        }
        return Optional.empty();
    }

    // Guarda una tarea nueva (id 0) asignándole el siguiente id
    public Tarea guardar(Tarea tarea) {
        if (tarea.getId() == 0) {
            tarea.setId(siguienteId++);
            tareas.add(tarea);
        }
        return tarea;
    }

    public boolean eliminarPorId(int id) {
        Optional<Tarea> encontrada = buscarPorId(id);
        if (encontrada.isPresent()) {
            tareas.remove(encontrada.get());
            return true;
        }
        return false;
    }
}
```

| Elemento | Explicación |
|---|---|
| `@Repository` | Marca la clase como componente de acceso a datos: Spring crea un bean de ella |
| `private final List<Tarea>` | La lista pertenece al repositorio; `final` impide reasignar la referencia |
| `Optional<Tarea> buscarPorId` | Devuelve una caja con la tarea o vacía, ya no `null` |
| `guardar` | Un id `0` significa «tarea nueva». Así el cliente no decide el id |
| `eliminarPorId` | Devuelve `true` si eliminó y `false` si no existía |

> **Idea clave:** el repositorio no valida nada ni conoce HTTP. En la sesión 6 se reemplaza por una base de datos y el resto casi no cambia.

#### Servicio: las reglas del negocio

```java
package com.ejemplo.tareas;

import org.springframework.stereotype.Service;
import java.util.ArrayList;
import java.util.List;
import java.util.Optional;

@Service
public class TareaService {

    private final TareaRepository repositorio;

    // Spring entrega aquí el repositorio (inyección por constructor)
    public TareaService(TareaRepository repositorio) {
        this.repositorio = repositorio;
    }

    public List<Tarea> listar() {
        return repositorio.buscarTodas();
    }

    public Optional<Tarea> buscarPorId(int id) {
        return repositorio.buscarPorId(id);
    }

    // Regla de negocio de la guía (paso 7): el título debe tener al menos 3 caracteres
    public Optional<Tarea> crear(Tarea nueva) {
        if (nueva.getTitulo() == null || nueva.getTitulo().trim().length() < 3) {
            return Optional.empty();
        }
        nueva.setId(0);
        return Optional.of(repositorio.guardar(nueva));
    }
}
```

> **Complemento:** la guía muestra solo `listar`, `buscarPorId` y `crear`, pero el controlador también llama a `pendientes()`, `actualizar()` y `eliminar()`. Estas son mis versiones, con la misma lógica de la sesión 4 (agrégalas dentro de la clase):
>
> ```java
> public List<Tarea> pendientes() {
>     List<Tarea> resultado = new ArrayList<>();
>     for (Tarea t : repositorio.buscarTodas()) {
>         if (!t.isCompletada()) {
>             resultado.add(t);
>         }
>     }
>     return resultado;
> }
>
> public Optional<Tarea> actualizar(int id, Tarea datos) {
>     Optional<Tarea> encontrada = repositorio.buscarPorId(id);
>     if (encontrada.isEmpty()) {
>         return Optional.empty();
>     }
>     Tarea tarea = encontrada.get();
>     tarea.setTitulo(datos.getTitulo());
>     tarea.setCompletada(datos.isCompletada());
>     return Optional.of(tarea);
> }
>
> public boolean eliminar(int id) {
>     return repositorio.eliminarPorId(id);
> }
> ```

Por qué el servicio **no usa `ResponseEntity`**: no sabe si lo llama una API web, otra aplicación o una prueba. Informa con `Optional` y `boolean`; traducir eso a códigos HTTP es trabajo del controlador. Además, la validación del título vive solo aquí, no repartida por varios endpoints.

#### Controlador «delgado»

```java
package com.ejemplo.tareas;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import java.util.List;
import java.util.Optional;

@RestController
@RequestMapping("/tareas")
public class TareaController {

    private final TareaService servicio;

    public TareaController(TareaService servicio) {
        this.servicio = servicio;
    }

    @GetMapping
    public List<Tarea> listar() {
        return servicio.listar();
    }

    @GetMapping("/pendientes")
    public List<Tarea> pendientes() {
        return servicio.pendientes();
    }

    @GetMapping("/{id}")
    public ResponseEntity<Tarea> obtener(@PathVariable int id) {
        Optional<Tarea> tarea = servicio.buscarPorId(id);
        if (tarea.isEmpty()) {
            return ResponseEntity.notFound().build();
        }
        return ResponseEntity.ok(tarea.get());
    }

    @PostMapping
    public ResponseEntity<Tarea> crear(@RequestBody Tarea nueva) {
        Optional<Tarea> creada = servicio.crear(nueva);
        if (creada.isEmpty()) {
            return ResponseEntity.badRequest().build();
        }
        return ResponseEntity.status(HttpStatus.CREATED).body(creada.get());
    }

    @PutMapping("/{id}")
    public ResponseEntity<Tarea> actualizar(@PathVariable int id, @RequestBody Tarea datos) {
        Optional<Tarea> actualizada = servicio.actualizar(id, datos);
        if (actualizada.isEmpty()) {
            return ResponseEntity.notFound().build();
        }
        return ResponseEntity.ok(actualizada.get());
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> eliminar(@PathVariable int id) {
        if (servicio.eliminar(id)) {
            return ResponseEntity.noContent().build();
        }
        return ResponseEntity.notFound().build();
    }
}
```

- **Lo que desapareció del controlador:** la lista, `siguienteId`, `buscarPorId` y el constructor con datos iniciales. Pasaron al Modelo.
- **Lo que quedó:** rutas, anotaciones HTTP y la traducción de resultados a códigos (200, 201, 204, 400, 404).

### 2.6 Cómo viaja un `POST /tareas`

```text
1. Postman envía POST /tareas con {"titulo":"Estudiar MVC","completada":false}
2. TareaController.crear: @RequestBody convierte el JSON en un objeto Tarea
3. Llama a servicio.crear(nueva)
4. TareaService: ¿título válido? No → Optional.empty() · Sí → repositorio.guardar(nueva)
5. TareaRepository: le asigna el siguiente id y la agrega a la lista
6. El controlador traduce: Optional vacío → 400 · con valor → 201 + JSON de la tarea
```

### 2.7 Refactorización: probar antes y después

**Refactorizar** es reorganizar el código sin cambiar su comportamiento visible. La guía propone repetir en Postman la misma secuencia antes y después, para comprobar que nada se rompió:

| # | Petición | Cuerpo | Código esperado |
|:---:|---|---|:---:|
| 1 | GET `/tareas` | — | 200 (3 tareas) |
| 2 | POST `/tareas` | `{"titulo":"Estudiar MVC","completada":false}` | 201 (id 4) |
| 3 | POST `/tareas` | `{"titulo":"","completada":false}` | 400 |
| 4 | GET `/tareas/4` | — | 200 |
| 5 | PUT `/tareas/4` | `{"titulo":"Estudiar MVC","completada":true}` | 200 |
| 6 | GET `/tareas/pendientes` | — | 200 (2 tareas) |
| 7 | DELETE `/tareas/4` | — | 204 |
| 8 | GET `/tareas/4` | — | 404 |

### 2.8 Experimentos que enseñan

**Experimento 1: ¿qué pasa sin `@Service`?** Comenta `@Service` en `TareaService` y ejecuta. La app no arranca:

```text
APPLICATION FAILED TO START
Parameter 0 of constructor in TareaController required a bean of type
'com.ejemplo.tareas.TareaService' that could not be found.
```

Lectura: sin la anotación, Spring no crea el bean y el controlador no tiene de dónde obtener su dependencia. Es de los errores más frecuentes en Spring.

**Experimento 2: una regla nueva en un solo lugar.** Para exigir 3 caracteres mínimo solo se modifica `TareaService.crear`. El controlador y el repositorio no se tocan. Eso es lo que se gana al separar responsabilidades.

### 2.9 Ejercicios de la sesión

| Nivel | Enunciado | Conceptos necesarios |
|---|---|---|
| Básico | `GET /tareas/resumen` con el texto `"Total: 3, completadas: 1, pendientes: 2"`; el cálculo va en `TareaService.resumen()` | Lógica en el servicio, recorrer una lista |
| Intermedio | `GET /tareas/buscar/{texto}` por título, sin distinguir mayúsculas; la lógica va en el servicio | `toLowerCase()` y `contains()`, ruta literal vs `/{id}` |
| Reto | Clase `NotificadorService` (`@Service`) con `notificar(String)` que imprime `[NOTIFICACIÓN] mensaje`; se inyecta en `TareaService` (ahora con **dos** parámetros en el constructor) y se llama al crear una tarea | Inyección de varias dependencias |

---

## 3. Sesión 6: persistencia con MySQL y JPA

### 3.1 El problema

Los datos viven en una lista en memoria: al reiniciar la aplicación **se pierden**. Una base de datos los guarda en disco.

### 3.2 Conceptos

| Concepto | Descripción |
|---|---|
| **Base de datos relacional** | Guarda datos en tablas con filas y columnas. Cada fila se identifica con una clave primaria y se consulta con SQL |
| **MySQL** | Servidor de base de datos que corre como proceso independiente y guarda los datos en disco |
| **H2** | Base de datos ligera escrita en Java que puede vivir en memoria: útil para pruebas, no refleja un servidor real |
| **JPA** | Especificación para mapear objetos Java a tablas |
| **Hibernate** | La implementación de JPA que usa Spring Boot por defecto |
| **Spring Data JPA** | Genera la implementación del repositorio a partir de una interfaz |

### 3.3 Paso a paso

**Paso 1: levantar MySQL con Docker**

```bash
docker run --name mysql-tareas -e MYSQL_ROOT_PASSWORD=root \
  -e MYSQL_DATABASE=tareasdb -p 3306:3306 -d mysql:8
```

| Parte | Significado |
|---|---|
| `--name mysql-tareas` | Nombre del contenedor |
| `-e MYSQL_ROOT_PASSWORD=root` | Contraseña del usuario `root` |
| `-e MYSQL_DATABASE=tareasdb` | Crea la base de datos `tareasdb` al iniciar |
| `-p 3306:3306` | Conecta el puerto 3306 de tu máquina con el del contenedor |
| `-d mysql:8` | Ejecuta en segundo plano la imagen MySQL 8 |

Si el 3306 está ocupado, usa `-p 3307:3306` y ajusta la URL del paso 3.

**Paso 2: dependencias en `pom.xml`**

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <scope>runtime</scope>
</dependency>
```

La primera trae JPA, Hibernate y Spring Data. La segunda es el *driver* que permite hablar con MySQL; `runtime` significa que solo se necesita al ejecutar.

> **Ojo:** tus proyectos usan Spring Boot 4.x, y allí el starter web se llama `spring-boot-starter-webmvc`. Verifica estos nombres de starters contra tu `pom.xml` real.

**Paso 3: `application.properties`**

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/tareasdb?serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=root
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

| Propiedad | Qué hace |
|---|---|
| `spring.datasource.url` | Dirección de la base: `jdbc:mysql://servidor:puerto/base_de_datos?opciones` |
| `username` / `password` | Credenciales de MySQL |
| `ddl-auto=update` | Crea o ajusta las tablas automáticamente según las entidades. Cómodo para aprender; en producción se usan migraciones |
| `show-sql=true` | Muestra en consola el SQL que genera Hibernate |

**Paso 4: convertir `Tarea` en entidad**

```java
@Entity
@Table(name = "tareas")
public class Tarea {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String titulo;
    private boolean completada;

    // constructor vacío, constructor con campos, getters y setters
}
```

| Anotación | Qué hace |
|---|---|
| `@Entity` | Esta clase representa una tabla |
| `@Table(name = "tareas")` | Nombre de la tabla |
| `@Id` | Atributo que es la clave primaria |
| `@GeneratedValue(IDENTITY)` | El id lo genera MySQL (columna `AUTO_INCREMENT`) |

> **Complemento:** los imports de estas anotaciones son `jakarta.persistence.*`. JPA exige un **constructor sin argumentos**: Hibernate crea el objeto vacío y luego lo llena.

> **Por dentro (complemento): ¿por qué `Long` y no `int`?** Un `int` nunca es `null`, siempre vale al menos 0. Con `Long` (objeto) un `id == null` significa «esta tarea aún no existe en la base». Por eso el cargador de datos usa `new Tarea(null, "Estudiar JPA", false)`.

**Paso 5: el repositorio se vuelve una interfaz**

```java
@Repository
public interface TareaRepository extends JpaRepository<Tarea, Long> {
}
```

Se elimina la lista en memoria. Los métodos `findAll()`, `findById()`, `save()` y `deleteById()` ya vienen incluidos.

> **Por dentro (complemento):** `JpaRepository<Tarea, Long>` significa «repositorio de entidades `Tarea` cuya clave es `Long`». Al arrancar, Spring Data **genera automáticamente una clase** que implementa esa interfaz y la registra como bean. Tú no escribes la implementación. Esa clase traduce cada llamada a operaciones de Hibernate, que a su vez genera el SQL.

**Paso 6: ajustar el servicio**

```java
@Service
public class TareaService {

    private final TareaRepository repositorio;

    public TareaService(TareaRepository repositorio) {
        this.repositorio = repositorio;
    }

    public List<Tarea> listar() {
        return repositorio.findAll();
    }

    public Optional<Tarea> buscarPorId(Long id) {
        return repositorio.findById(id);
    }

    public Tarea guardar(Tarea tarea) {
        return repositorio.save(tarea);
    }

    public void eliminar(Long id) {
        repositorio.deleteById(id);
    }
}
```

Solo cambian las llamadas internas: el servicio sigue recibiendo el repositorio por constructor. Eso demuestra el valor de separar por capas.

> **Ojo:** esta versión de la guía usa `guardar` y `eliminar`, mientras que la sesión 5 usaba `crear`, `actualizar` y `eliminar` con `Optional` y `boolean`. La guía muestra solo los métodos que cambian. En la sección 6 hay una versión integrada que unifica todo.

**Paso 7: datos iniciales (opcional, recomendado)**

```java
@Bean
CommandLineRunner cargarDatos(TareaRepository repo) {
    return args -> {
        if (repo.count() == 0) {
            repo.save(new Tarea(null, "Estudiar JPA", false));
            repo.save(new Tarea(null, "Probar la API", false));
        }
    };
}
```

> **Por dentro (complemento):** un `CommandLineRunner` es un bean cuyo método `run` Spring ejecuta una vez, justo después de arrancar. Aquí recibe el repositorio por parámetro (inyección) y solo inserta datos si la tabla está vacía (`count() == 0`), para no duplicarlos en cada arranque. Puede declararse en la clase principal, porque `@SpringBootApplication` también funciona como clase de configuración.

**Paso 8: probar la persistencia**

1. `GET /tareas` y comparar con la «línea base» (el resultado anotado antes de modificar).
2. Crear una tarea con `POST /tareas`.
3. **Reiniciar la aplicación.**
4. `GET /tareas`: la tarea creada **debe seguir ahí**.
5. Revisar la tabla desde MySQL Workbench, DBeaver o la consola:

```bash
docker exec -it mysql-tareas mysql -uroot -proot tareasdb -e "SELECT * FROM tareas;"
```

### 3.4 Cómo funciona por dentro

> **Por dentro (complemento)**
>
> **`save()` sirve para crear y para actualizar.** Spring Data mira el id de la entidad:
>
> | Estado del id | Resultado |
> |---|---|
> | `null` (tarea nueva) | `INSERT` |
> | Con valor (tarea existente) | `UPDATE` |
>
> **`IDENTITY`:** es la propia base de datos la que genera el id (`AUTO_INCREMENT`), así que Hibernate tiene que hacer el `INSERT` y luego leer el id que MySQL asignó. Esto tiene una consecuencia en la sesión 8: limita el procesamiento por lotes.
>
> **Del objeto a la tabla:** con `ddl-auto=update`, Hibernate crea la tabla si no existe. El resultado es parecido a este (ilustrativo, el SQL exacto puede variar):
>
> ```sql
> create table tareas (
>     id bigint not null auto_increment,
>     completada bit not null,
>     titulo varchar(255),
>     primary key (id)
> ) engine=InnoDB;
> ```
>
> Con `show-sql=true` ves en consola cada `insert`, `select`, `update` y `delete` que Hibernate ejecuta. Si agregas un atributo a la entidad, al reiniciar verás un `alter table ... add column`.

### 3.5 Actividad de la guía: «Mi API ahora recuerda»

1. Completar la migración a MySQL.
2. Agregar a `Tarea` los campos `descripcion` (texto) y `fechaCreacion` (`LocalDateTime`, asignada al crear la tarea).
3. Reiniciar y observar en la consola cómo Hibernate agrega la columna nueva.
4. Crear tres tareas con POST, reiniciar y confirmar que siguen.
5. Escribir una consulta SQL que devuelva solo las tareas completadas.

> **Complemento (ideas para resolverla):**
>
> ```java
> // En Tarea
> private String descripcion;
> private LocalDateTime fechaCreacion;
>
> // Al crear una tarea nueva (por ejemplo, en el servicio)
> tarea.setFechaCreacion(LocalDateTime.now());
> ```
>
> ```sql
> SELECT * FROM tareas WHERE completada = true;
> ```

**Preguntas de reflexión de la guía:** respuestas en la [sección 9](#9-preguntas-de-repaso-con-respuesta).

### 3.6 Problemas frecuentes

| Síntoma | Causa | Solución |
|---|---|---|
| `Communications link failure` | MySQL no corre o el puerto es otro | `docker ps` y revisar el puerto en la URL |
| `Access denied for user` | Usuario o contraseña incorrectos | Revisar `application.properties` |
| `No default constructor for entity` | Falta el constructor vacío | Agregarlo a `Tarea` |
| Tildes con caracteres raros | Charset | Agregar `&useUnicode=true&characterEncoding=UTF-8` a la URL |
| `GET /tareas` devuelve lista vacía | La tabla está vacía | Cargar datos iniciales (paso 7) |

---

## 4. Sesión 7: validaciones, errores y seguridad

### 4.1 El problema

La API funciona con datos correctos, pero ¿qué pasa si alguien envía una tarea sin título, pide un id que no existe o cualquiera puede borrar datos? Hoy la API responde errores poco claros y no protege nada.

### 4.2 Conceptos

| Concepto | Descripción |
|---|---|
| **Bean Validation** | Anotaciones (`@NotBlank`, `@Size`, `@NotNull`) que declaran reglas sobre los datos |
| **`@Valid`** | Activa la validación sobre el objeto recibido en el controlador |
| **DTO** | Objeto que define exactamente qué datos entran y salen de la API, sin exponer la entidad |
| **`@RestControllerAdvice`** | Clase central que captura excepciones de todos los controladores y las convierte en respuestas HTTP |
| **Autenticación** | Comprobar **quién eres** |
| **Autorización** | Comprobar **qué puedes hacer** |
| **HTTP Basic** | El cliente envía usuario y contraseña en la cabecera `Authorization` en cada petición. Solo es seguro sobre HTTPS |
| **BCrypt** | Algoritmo para guardar contraseñas como *hash*, nunca en texto plano |

### 4.3 Validaciones

**Paso 1: dependencia**

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

**Paso 2: DTO de entrada con reglas**

```java
public class TareaRequest {

    @NotBlank(message = "El título es obligatorio")
    @Size(max = 100, message = "El título no puede superar 100 caracteres")
    private String titulo;

    @Size(max = 500, message = "La descripción no puede superar 500 caracteres")
    private String descripcion;

    // getters y setters
}
```

| Anotación | Rechaza |
|---|---|
| `@NotBlank` | `null`, vacío o solo espacios |
| `@Size(max = 100)` | Textos de más de 100 caracteres |
| `message` | Texto que se devuelve al cliente cuando la regla falla |

**Paso 3: usar el DTO en el controlador**

```java
@PostMapping
public ResponseEntity<Tarea> crear(@RequestBody TareaRequest request) {
    Optional<Tarea> creada = servicio.crear(request);
    if (creada.isEmpty()) {
        return ResponseEntity.badRequest().build();
    }
    return ResponseEntity.status(HttpStatus.CREATED).body(creada.get());
}

@PutMapping("/{id}")
public ResponseEntity<Tarea> actualizar(@PathVariable int id, @RequestBody TareaRequest request) {
    Optional<Tarea> actualizada = servicio.actualizar(id, request);
    if (actualizada.isEmpty()) {
        return ResponseEntity.notFound().build();
    }
    return ResponseEntity.ok(actualizada.get());
}
```

> **Ojo:** el texto de la guía dice «activar la validación», pero este código **no incluye `@Valid`**, y sin él las reglas del DTO no se ejecutan (es el problema «La validación no se ejecuta» de la tabla de errores). La forma correcta es:
>
> ```java
> public ResponseEntity<Tarea> crear(@Valid @RequestBody TareaRequest request)
> ```
>
> Con el import `jakarta.validation.Valid`.

**¿Por qué un DTO y no recibir la entidad `Tarea`?** Porque el DTO define solo lo que el cliente **puede** enviar. Con la entidad, el cliente podría mandar campos que no debe controlar (como el `id`), y las reglas de validación de la API quedarían mezcladas con el mapeo a la base de datos.

### 4.4 Excepciones propias y manejador global

**Paso 4: la excepción del dominio**

```java
public class TareaNoEncontradaException extends RuntimeException {
    public TareaNoEncontradaException(Long id) {
        super("No existe una tarea con id " + id);
    }
}
```

```java
public Tarea buscarPorId(Long id) {
    return repositorio.findById(id)
            .orElseThrow(() -> new TareaNoEncontradaException(id));
}
```

El servicio **lanza** la excepción, pero no usa `ResponseEntity`. Traducirla a HTTP es trabajo del manejador. `orElseThrow` abre el `Optional`: si hay valor lo devuelve, y si está vacío lanza la excepción.

**Paso 5: el manejador global**

```java
@RestControllerAdvice
public class ManejadorErrores {

    @ExceptionHandler(TareaNoEncontradaException.class)
    public ResponseEntity<Map<String, Object>> noEncontrada(TareaNoEncontradaException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                .body(Map.of("estado", 404, "mensaje", ex.getMessage()));
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, Object>> validacion(MethodArgumentNotValidException ex) {
        Map<String, String> errores = new HashMap<>();
        ex.getBindingResult().getFieldErrors()
                .forEach(e -> errores.put(e.getField(), e.getDefaultMessage()));
        return ResponseEntity.badRequest()
                .body(Map.of("estado", 400, "errores", errores));
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<Map<String, Object>> inesperado(Exception ex) {
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body(Map.of("estado", 500, "mensaje", "Error interno del servidor"));
    }
}
```

| Handler | Atrapa | Responde |
|---|---|---|
| `noEncontrada` | `TareaNoEncontradaException` | 404 con mensaje claro |
| `validacion` | `MethodArgumentNotValidException` (la lanza `@Valid` al fallar) | 400 con un mapa `campo → mensaje` |
| `inesperado` | Cualquier otra `Exception` | 500 con mensaje genérico |

El mensaje técnico del error 500 **no** se devuelve al cliente porque puede revelar detalles internos. Para depurar, la guía recomienda registrar la excepción en el log del servidor.

> **Complemento (registrar el error sin mostrarlo al cliente):**
>
> ```java
> private static final Logger log = LoggerFactory.getLogger(ManejadorErrores.class);
>
> // dentro del handler inesperado, antes del return:
> log.error("Error inesperado", ex);
> ```
>
> Con los imports `org.slf4j.Logger` y `org.slf4j.LoggerFactory`.

> **Por dentro (complemento): cómo elige Spring el handler.** Cuando el controlador (o el servicio) lanza una excepción, Spring la captura y busca, entre los métodos `@ExceptionHandler` de los `@RestControllerAdvice`, el que declare el tipo de excepción **más específico** que coincida. Por eso `TareaNoEncontradaException` llega a `noEncontrada` y no a `inesperado`, que atrapa todo lo demás.

### 4.5 Seguridad básica

**Paso 6: dependencia**

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

Al agregarla, **todas** las rutas quedan protegidas y la API responde 401. Es el comportamiento por defecto.

**Paso 7: configuración**

```java
@Configuration
@EnableWebSecurity
public class SeguridadConfig {

    @Bean
    public SecurityFilterChain filtros(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())
            .authorizeHttpRequests(auth -> auth
                .requestMatchers(HttpMethod.GET, "/tareas/**").hasAnyRole("USER", "ADMIN")
                .requestMatchers("/tareas/**").hasRole("ADMIN")
                .anyRequest().authenticated())
            .httpBasic(Customizer.withDefaults());
        return http.build();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Bean
    public UserDetailsService usuarios(PasswordEncoder encoder) {
        UserDetails usuario = User.withUsername("usuario")
                .password(encoder.encode("usuario123"))
                .roles("USER").build();
        UserDetails admin = User.withUsername("admin")
                .password(encoder.encode("admin123"))
                .roles("ADMIN").build();
        return new InMemoryUserDetailsManager(usuario, admin);
    }
}
```

> **Complemento (imports):** además de los que lista la guía, necesitas `org.springframework.security.config.annotation.web.configuration.EnableWebSecurity` y `org.springframework.context.annotation.Configuration`.

| Elemento | Qué hace |
|---|---|
| `@Configuration` | Esta clase declara beans de configuración |
| `SecurityFilterChain` | La «cadena de reglas» de seguridad |
| `csrf.disable()` | Desactiva la protección CSRF. En una API REST sin sesiones ni cookies no aplica y, si queda activa, los POST desde Postman dan 403 |
| `authorizeHttpRequests` | Define quién puede acceder a qué |
| `httpBasic(...)` | Activa la autenticación HTTP Basic |
| `PasswordEncoder` / `BCryptPasswordEncoder` | Cifra y compara contraseñas con BCrypt |
| `UserDetailsService` / `InMemoryUserDetailsManager` | Define los usuarios (aquí, en memoria, solo para aprender) |

**Las reglas de autorización, en lenguaje natural:**

| Regla | Significado |
|---|---|
| `GET /tareas/**` → `USER` o `ADMIN` | Cualquiera de los dos roles puede **leer** |
| Cualquier otro método en `/tareas/**` → `ADMIN` | Solo el administrador puede **escribir** (POST, PUT, DELETE) |
| `anyRequest().authenticated()` | Cualquier otra ruta exige estar autenticado |

> **Por dentro (complemento): cómo funciona**
>
> 1. **Orden de las reglas:** Spring evalúa de arriba hacia abajo y aplica **la primera que coincida**. Si la regla `"/tareas/**" → ADMIN` estuviera primero, los `GET` también exigirían ADMIN.
> 2. **HTTP Basic:** el cliente envía `Authorization: Basic <texto>`, donde el texto es `usuario:contraseña` codificado en **Base64**. Base64 **no es cifrado**: cualquiera puede decodificarlo. Por eso HTTP Basic solo es seguro sobre **HTTPS**.
> 3. **Verificación:** un filtro de Spring Security decodifica la cabecera, busca al usuario con el `UserDetailsService` y compara la contraseña con el *hash* usando el `PasswordEncoder`.
> 4. **BCrypt:** guarda un *hash* con una «sal» aleatoria; por eso `encode("admin123")` da un resultado distinto cada vez, y aun así `matches` puede verificarlo. La contraseña original no se puede recuperar a partir del hash.
> 5. **Roles:** `.roles("ADMIN")` guarda internamente la autoridad `ROLE_ADMIN`, y `hasRole("ADMIN")` la busca con ese prefijo.
> 6. **Cuándo se ejecuta todo esto:** en los filtros, **antes** de llegar al controlador. Por eso las peticiones rechazadas nunca ejecutan tu código.

**401 vs 403:**

| Código | Significa | Ejemplo |
|:---:|---|---|
| **401 Unauthorized** | No te has identificado (o las credenciales son incorrectas) | `GET /tareas` sin usuario |
| **403 Forbidden** | Estás identificado, pero **no tienes permiso** | Usuario con rol USER haciendo POST |

### 4.6 Credenciales fuera del código

**Paso 8:**

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/tareasdb?serverTimezone=UTC
spring.datasource.username=${DB_USER}
spring.datasource.password=${DB_PASSWORD}
```

`${DB_USER}` y `${DB_PASSWORD}` se definen como **variables de entorno** (o en la configuración de ejecución del IDE). Si no existen, el error es `Could not resolve placeholder 'DB_USER'`.

Además, en MySQL conviene crear un usuario propio con permisos mínimos, en lugar de usar `root`:

```sql
CREATE USER 'tareas_app'@'%' IDENTIFIED BY 'una_clave_segura';
GRANT SELECT, INSERT, UPDATE, DELETE ON tareasdb.* TO 'tareas_app'@'%';
```

Ese usuario solo puede leer y modificar datos de `tareasdb`: no puede borrar tablas ni tocar otras bases. Y si el proyecto se sube a un repositorio, hay que agregar al `.gitignore` cualquier archivo que contenga credenciales.

### 4.7 Tabla de pruebas en Postman

En Postman: pestaña **Authorization**, tipo **Basic Auth**.

| Prueba | Petición | Resultado esperado |
|---|---|---|
| Sin credenciales | GET `/tareas` | 401 Unauthorized |
| USER lee | GET `/tareas` con `usuario` | 200 OK |
| USER crea | POST `/tareas` con `usuario` | 403 Forbidden |
| ADMIN crea con datos válidos | POST `/tareas` con `admin` | 201 Created |
| ADMIN crea sin título | POST `/tareas` con `admin` y título vacío | 400 con detalle del campo |
| Id inexistente | GET `/tareas/9999` con `usuario` | 404 con mensaje claro |

### 4.8 Actividad de la guía: «Una API que se defiende»

1. Validar el título (obligatorio, máximo 100 caracteres).
2. Crear `TareaDuplicadaException` y mapearla a **409 Conflict**: no se puede registrar una tarea con un título que ya exista.
3. Implementar `PUT` y `DELETE` con 404 cuando el id no exista.
4. Dos usuarios (USER y ADMIN): lectura para ambos, escritura solo ADMIN.
5. Mover usuario y contraseña de MySQL a variables de entorno.
6. Ejecutar la tabla de pruebas y el caso 409.

> **Complemento (idea para el punto 2):** necesitas saber si ya existe un título. Spring Data permite declarar ese método **solo con su nombre**:
>
> ```java
> public interface TareaRepository extends JpaRepository<Tarea, Long> {
>     boolean existsByTitulo(String titulo);
> }
> ```
>
> Spring Data lee el nombre del método (`exists` + `By` + `Titulo`) y genera la consulta por ti. Se llama *consulta derivada*. Luego:
>
> ```java
> public class TareaDuplicadaException extends RuntimeException {
>     public TareaDuplicadaException(String titulo) {
>         super("Ya existe una tarea con el título: " + titulo);
>     }
> }
> ```
>
> ```java
> // En el servicio, antes de guardar:
> if (repositorio.existsByTitulo(request.getTitulo())) {
>     throw new TareaDuplicadaException(request.getTitulo());
> }
>
> // En ManejadorErrores:
> @ExceptionHandler(TareaDuplicadaException.class)
> public ResponseEntity<Map<String, Object>> duplicada(TareaDuplicadaException ex) {
>     return ResponseEntity.status(HttpStatus.CONFLICT)
>             .body(Map.of("estado", 409, "mensaje", ex.getMessage()));
> }
> ```

### 4.9 Problemas frecuentes

| Síntoma | Causa | Solución |
|---|---|---|
| POST devuelve 403 con credenciales correctas | CSRF activo | Desactivar CSRF en la cadena de filtros |
| La validación no se ejecuta | Falta `@Valid` o la dependencia | Revisar el controlador y el `pom.xml` |
| Siempre 401 | Cabecera `Authorization` mal enviada | Usar la pestaña Authorization de Postman (Basic Auth) |
| `Could not resolve placeholder 'DB_USER'` | Variable de entorno no definida | Definirla en el sistema o en el IDE |
| El manejador 500 oculta errores al depurar | Mensaje genérico | Registrar la excepción en el log del servidor |

---

## 5. Sesión 8: correos y carga masiva

### 5.1 El problema

Una API real no solo expone datos: también **avisa** a otros (correo) y recibe **grandes volúmenes** de información. Crear 5.000 tareas una por una con POST sería inviable.

### 5.2 Conceptos

| Concepto | Descripción |
|---|---|
| **SMTP** | Protocolo estándar para enviar correos |
| **MailHog / Mailtrap** | Servidores de prueba que capturan los correos sin enviarlos a nadie real |
| **`JavaMailSender`** | Componente de Spring para enviar correos |
| **`@Async`** | Ejecuta un método en otro hilo, para que la respuesta de la API no espere al correo |
| **`MultipartFile`** | Representación de un archivo recibido en una petición HTTP |
| **CSV** | Archivo de texto con valores separados por comas, una fila por registro |
| **`@Transactional`** | Conjunto de operaciones que se guardan **todas o ninguna** |
| **Procesamiento por lotes (*batch*)** | Agrupar muchas inserciones en menos viajes a la base de datos |

### 5.3 Envío de correos

**Paso 1: servidor SMTP de pruebas**

```bash
docker run --name mailhog -p 1025:1025 -p 8025:8025 -d mailhog/mailhog
```

El puerto `1025` recibe los correos y en <http://localhost:8025> se ve la bandeja de entrada de pruebas. No se envían correos reales durante el desarrollo.

**Paso 2: dependencia**

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-mail</artifactId>
</dependency>
```

**Paso 3: configuración**

```properties
spring.mail.host=localhost
spring.mail.port=1025
spring.mail.username=
spring.mail.password=
spring.mail.properties.mail.smtp.auth=false
app.correo.remitente=tareas@ejemplo.com
app.correo.destinatario=equipo@ejemplo.com
```

Las propiedades `spring.mail.*` configuran el `JavaMailSender` que Spring inyecta. Las `app.correo.*` son propias del proyecto: el nombre lo eliges tú. Para un correo real (por ejemplo Gmail) se necesita una contraseña de aplicación y credenciales en variables de entorno, nunca en el código.

**Paso 4: servicio de notificaciones**

```java
@Service
public class NotificacionService {

    private final JavaMailSender mailSender;

    @Value("${app.correo.remitente}")
    private String remitente;

    @Value("${app.correo.destinatario}")
    private String destinatario;

    public NotificacionService(JavaMailSender mailSender) {
        this.mailSender = mailSender;
    }

    @Async
    public void avisarTareaCreada(Tarea tarea) {
        SimpleMailMessage mensaje = new SimpleMailMessage();
        mensaje.setFrom(remitente);
        mensaje.setTo(destinatario);
        mensaje.setSubject("Nueva tarea: " + tarea.getTitulo());
        mensaje.setText("Se creó la tarea con id " + tarea.getId());
        mailSender.send(mensaje);
    }
}
```

| Elemento | Qué hace |
|---|---|
| `@Value("${app.correo.remitente}")` | Lee esa propiedad de `application.properties` y la guarda en el atributo |
| `JavaMailSender` (constructor) | Inyección de dependencias, igual que en la sesión 5 |
| `SimpleMailMessage` | Un correo de texto simple: remitente, destinatario, asunto y cuerpo |
| `@Async` | El envío ocurre en otro hilo |

Para que `@Async` funcione hay que agregar **`@EnableAsync`** a la clase principal o a una clase de configuración:

```java
@SpringBootApplication
@EnableAsync
public class TareasApplication {
    public static void main(String[] args) {
        SpringApplication.run(TareasApplication.class, args);
    }
}
```

**Paso 5: usarlo desde el servicio de tareas**

```java
public Tarea crear(TareaRequest request) {
    Tarea guardada = repositorio.save(convertir(request));
    notificacionService.avisarTareaCreada(guardada);
    return guardada;
}
```

Si el correo falla, la tarea ya quedó guardada. Por eso el envío es asíncrono y los errores del correo no deben romper la respuesta de la API; basta con registrarlos en el log.

> **Por dentro (complemento): cómo funciona `@Async` (y `@Transactional`)**
>
> Ambas anotaciones funcionan mediante un **proxy**: Spring no entrega tu objeto directo, sino un «envoltorio» que intercepta las llamadas.
>
> ```text
> TareaService ──llama a──► [proxy de NotificacionService] ──► otro hilo ──► envía el correo
>      │ (sigue sin esperar)
>      ▼
> responde 201 al cliente
> ```
>
> Consecuencias que aparecen en la tabla de errores:
>
> - Sin `@EnableAsync`, nadie crea el proxy y el método corre en el mismo hilo (la respuesta tarda).
> - Si llamas al método `@Async` **desde la misma clase**, la llamada no pasa por el proxy y no se ejecuta en otro hilo. Hay que llamarlo desde **otra clase**, como hace `TareaService`.
> - Como el correo corre en otro hilo, una excepción ahí no llega al cliente; solo queda en el log.
>
> Lo mismo aplica a `@Transactional`: solo funciona si la llamada viene de otro bean.

### 5.4 Carga masiva desde un CSV

**Paso 7: archivo de ejemplo `tareas.csv`**

```csv
titulo,descripcion,completada
Estudiar JPA,Repasar entidades y repositorios,false
Probar la API,Ejecutar todas las pruebas en Postman,true
,Esta fila no tiene título,false
Configurar correo,Usar MailHog,false
```

La tercera fila de datos es inválida a propósito, para probar el reporte de errores.

**Paso 8: límite de tamaño**

```properties
spring.servlet.multipart.max-file-size=5MB
spring.servlet.multipart.max-request-size=5MB
```

**Paso 9: objeto de respuesta del reporte**

```java
public class ReporteCarga {
    private int guardadas;
    private List<String> errores = new ArrayList<>();

    // getters y setters
}
```

**Paso 10: servicio de carga**

```java
@Service
public class CargaMasivaService {

    private final TareaRepository repositorio;

    public CargaMasivaService(TareaRepository repositorio) {
        this.repositorio = repositorio;
    }

    @Transactional
    public ReporteCarga cargar(MultipartFile archivo) throws IOException {
        ReporteCarga reporte = new ReporteCarga();
        List<Tarea> validas = new ArrayList<>();

        try (BufferedReader lector = new BufferedReader(
                new InputStreamReader(archivo.getInputStream(), StandardCharsets.UTF_8))) {

            String linea = lector.readLine(); // encabezado
            int numeroLinea = 1;

            while ((linea = lector.readLine()) != null) {
                numeroLinea++;
                String[] campos = linea.split(",", -1);

                if (campos.length < 3 || campos[0].isBlank()) {
                    reporte.getErrores().add("Línea " + numeroLinea + ": título obligatorio");
                    continue;
                }

                Tarea tarea = new Tarea();
                tarea.setTitulo(campos[0].trim());
                tarea.setDescripcion(campos[1].trim());
                tarea.setCompletada(Boolean.parseBoolean(campos[2].trim()));
                validas.add(tarea);
            }
        }

        repositorio.saveAll(validas);
        reporte.setGuardadas(validas.size());
        return reporte;
    }
}
```

**Lectura línea por línea:**

| Código | Qué hace |
|---|---|
| `archivo.getInputStream()` | Abre el contenido del archivo subido |
| `InputStreamReader(..., UTF_8)` + `BufferedReader` | Lo convierte a texto (en UTF-8, para las tildes) y permite leer línea a línea |
| `try (...)` | *try-with-resources*: cierra el lector automáticamente al terminar |
| `lector.readLine()` (primera vez) | Lee y descarta el encabezado; `numeroLinea = 1` |
| `while ((linea = lector.readLine()) != null)` | Lee cada fila hasta que no queden más |
| `numeroLinea++` | Lleva la cuenta para reportar errores con su número de línea |
| `linea.split(",", -1)` | Separa por comas. El `-1` conserva los campos vacíos del final |
| `campos.length < 3 \|\| campos[0].isBlank()` | Fila inválida si falta una columna o el título está vacío |
| `continue` | Registra el error y pasa a la siguiente fila **sin detener la carga** |
| `Boolean.parseBoolean(...)` | Convierte el texto a `boolean`; cualquier cosa distinta de `"true"` da `false` |
| `repositorio.saveAll(validas)` | Guarda todas las filas válidas de una vez |
| `reporte.setGuardadas(...)` | Cuenta cuántas se guardaron |

> **Derivado del código (no ejecutado):** con el `tareas.csv` de ejemplo, el encabezado es la línea 1, así que la fila sin título es la **línea 4**. El reporte contendría 3 tareas guardadas y un error: `Línea 4: título obligatorio`.

Limitación señalada por la guía: este lector no maneja comas dentro de campos entre comillas. Para archivos reales se recomienda una librería como OpenCSV o Apache Commons CSV.

> **Por dentro (complemento): `@Transactional`.** Todo el método se ejecuta como una sola transacción: si ocurre un error inesperado a mitad del proceso, los cambios se deshacen (*rollback*) y no queda una carga a medias. Por defecto Spring hace rollback ante excepciones no verificadas (`RuntimeException`).

**Paso 11: el endpoint**

```java
@PostMapping("/carga")
public ResponseEntity<ReporteCarga> cargar(@RequestParam("archivo") MultipartFile archivo)
        throws IOException {
    if (archivo.isEmpty()) {
        throw new IllegalArgumentException("El archivo está vacío");
    }
    return ResponseEntity.ok(cargaService.cargar(archivo));
}
```

- `@RequestParam("archivo")` toma de la petición el campo llamado `archivo`.
- En Postman: `POST /tareas/carga`, cuerpo **form-data**, campo `archivo` de tipo **File**.
- Solo ADMIN puede usarlo: ya queda cubierto por la regla `/tareas/**` de la sesión 7.

> **Ojo (complemento):** el manejador global de la sesión 7 atrapa cualquier `Exception` y responde 500. Con ese diseño, `IllegalArgumentException("El archivo está vacío")` terminaría como un 500, aunque es un error del cliente. Lo mismo pasa con `MaxUploadSizeExceededException` (la guía sugiere mapearla a 413). Lo coherente sería agregar handlers específicos (400 y 413) en `ManejadorErrores`.

### 5.5 Rendimiento

- **`@Transactional`:** evita cargas a medias.
- **Procesamiento por lotes** para volúmenes grandes:

```properties
spring.jpa.properties.hibernate.jdbc.batch_size=50
spring.jpa.properties.hibernate.order_inserts=true
```

- **Limitación real:** con `GenerationType.IDENTITY` (la estrategia que usamos con MySQL) Hibernate **desactiva** el batch de inserciones. Esto es porque necesita el `INSERT` inmediato para obtener el id generado. Alternativas: `JdbcTemplate.batchUpdate`, o `rewriteBatchedStatements=true` en la URL de MySQL.
- **Archivos muy grandes:** se procesan por bloques (por ejemplo, cada 500 filas) para no cargar todo en memoria.

### 5.6 Resumen por correo (opcional)

```java
@Async
public void avisarCarga(ReporteCarga reporte) {
    SimpleMailMessage mensaje = new SimpleMailMessage();
    mensaje.setFrom(remitente);
    mensaje.setTo(destinatario);
    mensaje.setSubject("Carga masiva finalizada");
    mensaje.setText("Guardadas: " + reporte.getGuardadas()
            + "\nErrores: " + reporte.getErrores().size());
    mailSender.send(mensaje);
}
```

Se agrega en `NotificacionService` y se llama al terminar la carga.

### 5.7 Actividad de la guía: «De un archivo a mi base de datos»

1. Verificar que al crear una tarea llega un correo a MailHog.
2. Crear un `tareas.csv` con al menos **15 filas**, de las cuales **3 inválidas** de formas distintas: título vacío, título de más de 100 caracteres, columna faltante.
3. Mejorar la validación para detectar esas tres situaciones y reportarlas con su número de línea.
4. Enviar el archivo y comprobar el reporte y que en MySQL estén solo las filas válidas.
5. Enviar un correo resumen al terminar.
6. Probar y anotar: llamar con el usuario USER, subir un archivo vacío y subir uno de más de 5 MB.

> **Complemento (idea para el punto 3):** el caso de la columna faltante ya lo cubre `campos.length < 3`. Falta el título largo:
>
> ```java
> if (campos.length < 3) {
>     reporte.getErrores().add("Línea " + numeroLinea + ": faltan columnas");
>     continue;
> }
> if (campos[0].isBlank()) {
>     reporte.getErrores().add("Línea " + numeroLinea + ": título obligatorio");
>     continue;
> }
> if (campos[0].trim().length() > 100) {
>     reporte.getErrores().add("Línea " + numeroLinea + ": título de más de 100 caracteres");
>     continue;
> }
> ```

### 5.8 Problemas frecuentes

| Síntoma | Causa | Solución |
|---|---|---|
| `Mail server connection failed` | MailHog no corre o el puerto es otro | `docker ps` y verificar el 1025 |
| El correo se envía pero la respuesta tarda | Falta `@EnableAsync` | Agregarlo |
| `@Async` no se ejecuta | Se llama desde la misma clase | Llamarlo desde otra clase (por el proxy) |
| `MaxUploadSizeExceededException` | Archivo mayor al límite | Reducirlo o subir el límite y mapear el error a 413 |
| Tildes mal leídas | Codificación del CSV | Guardar el archivo en UTF-8 |
| 403 al subir el archivo | Usuario sin rol ADMIN | Usar las credenciales de administrador |

---

## 6. Versión integrada del proyecto

> **Importante:** esta versión la armé yo uniendo las piezas de las guías 5 a 8, que no son del todo consistentes entre sí (tipos de id, nombres de métodos). **No la ejecuté.** Sirve para ver cómo encajan las piezas. Si tu proyecto real difiere, el tuyo manda. Ajusta el paquete (`com.ejemplo.tareas`) al tuyo.

### 6.1 Estructura

```text
tareas/
├── pom.xml
└── src/main/
    ├── java/com/ejemplo/tareas/
    │   ├── TareasApplication.java        ← @SpringBootApplication + @EnableAsync
    │   ├── Tarea.java                    ← entidad JPA
    │   ├── TareaRequest.java             ← DTO de entrada con validaciones
    │   ├── TareaRepository.java          ← interfaz JpaRepository
    │   ├── TareaService.java             ← reglas de negocio
    │   ├── TareaController.java          ← endpoints
    │   ├── NotificacionService.java      ← correos (@Async)
    │   ├── CargaMasivaService.java       ← CSV (@Transactional)
    │   ├── ReporteCarga.java             ← respuesta de la carga
    │   ├── TareaNoEncontradaException.java
    │   ├── TareaDuplicadaException.java
    │   ├── ManejadorErrores.java         ← @RestControllerAdvice
    │   └── SeguridadConfig.java          ← Spring Security
    └── resources/
        └── application.properties
```

### 6.2 `application.properties`

```properties
spring.application.name=tareas

# Base de datos (credenciales en variables de entorno)
spring.datasource.url=jdbc:mysql://localhost:3306/tareasdb?serverTimezone=UTC
spring.datasource.username=${DB_USER}
spring.datasource.password=${DB_PASSWORD}
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

# Correo (MailHog)
spring.mail.host=localhost
spring.mail.port=1025
spring.mail.username=
spring.mail.password=
spring.mail.properties.mail.smtp.auth=false
app.correo.remitente=tareas@ejemplo.com
app.correo.destinatario=equipo@ejemplo.com

# Carga de archivos
spring.servlet.multipart.max-file-size=5MB
spring.servlet.multipart.max-request-size=5MB
```

### 6.3 Entidad, DTO y repositorio

```java
@Entity
@Table(name = "tareas")
public class Tarea {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String titulo;
    private String descripcion;
    private boolean completada;
    private LocalDateTime fechaCreacion;

    public Tarea() {}

    public Tarea(Long id, String titulo, boolean completada) {
        this.id = id;
        this.titulo = titulo;
        this.completada = completada;
    }

    public Long getId() { return id; }
    public String getTitulo() { return titulo; }
    public String getDescripcion() { return descripcion; }
    public boolean isCompletada() { return completada; }
    public LocalDateTime getFechaCreacion() { return fechaCreacion; }

    public void setId(Long id) { this.id = id; }
    public void setTitulo(String titulo) { this.titulo = titulo; }
    public void setDescripcion(String descripcion) { this.descripcion = descripcion; }
    public void setCompletada(boolean completada) { this.completada = completada; }
    public void setFechaCreacion(LocalDateTime fechaCreacion) { this.fechaCreacion = fechaCreacion; }
}
```

```java
public class TareaRequest {

    @NotBlank(message = "El título es obligatorio")
    @Size(max = 100, message = "El título no puede superar 100 caracteres")
    private String titulo;

    @Size(max = 500, message = "La descripción no puede superar 500 caracteres")
    private String descripcion;

    // Agregado por mí (no está en la guía) para poder actualizar el estado
    private boolean completada;

    public String getTitulo() { return titulo; }
    public String getDescripcion() { return descripcion; }
    public boolean isCompletada() { return completada; }

    public void setTitulo(String titulo) { this.titulo = titulo; }
    public void setDescripcion(String descripcion) { this.descripcion = descripcion; }
    public void setCompletada(boolean completada) { this.completada = completada; }
}
```

```java
@Repository
public interface TareaRepository extends JpaRepository<Tarea, Long> {
    boolean existsByTitulo(String titulo);
    List<Tarea> findByCompletada(boolean completada);
}
```

> `findByCompletada(boolean)` es otra consulta derivada: Spring Data genera `SELECT ... WHERE completada = ?` a partir del nombre. La uso para `pendientes()` con `false`.

### 6.4 Servicio

```java
@Service
public class TareaService {

    private final TareaRepository repositorio;
    private final NotificacionService notificacionService;

    // Dos dependencias inyectadas por constructor
    public TareaService(TareaRepository repositorio, NotificacionService notificacionService) {
        this.repositorio = repositorio;
        this.notificacionService = notificacionService;
    }

    public List<Tarea> listar() {
        return repositorio.findAll();
    }

    public List<Tarea> pendientes() {
        return repositorio.findByCompletada(false);
    }

    public Tarea buscarPorId(Long id) {
        return repositorio.findById(id)
                .orElseThrow(() -> new TareaNoEncontradaException(id));
    }

    public Tarea crear(TareaRequest request) {
        if (repositorio.existsByTitulo(request.getTitulo())) {
            throw new TareaDuplicadaException(request.getTitulo());
        }
        Tarea tarea = convertir(request);
        tarea.setFechaCreacion(LocalDateTime.now());
        Tarea guardada = repositorio.save(tarea);
        notificacionService.avisarTareaCreada(guardada);   // @Async: no hace esperar la respuesta
        return guardada;
    }

    public Tarea actualizar(Long id, TareaRequest request) {
        Tarea tarea = buscarPorId(id);                      // lanza 404 si no existe
        tarea.setTitulo(request.getTitulo());
        tarea.setDescripcion(request.getDescripcion());
        tarea.setCompletada(request.isCompletada());
        return repositorio.save(tarea);                     // id con valor → UPDATE
    }

    public void eliminar(Long id) {
        Tarea tarea = buscarPorId(id);                      // lanza 404 si no existe
        repositorio.delete(tarea);
    }

    private Tarea convertir(TareaRequest request) {
        Tarea tarea = new Tarea();
        tarea.setTitulo(request.getTitulo());
        tarea.setDescripcion(request.getDescripcion());
        tarea.setCompletada(request.isCompletada());
        return tarea;
    }
}
```

### 6.5 Controlador

```java
@RestController
@RequestMapping("/tareas")
public class TareaController {

    private final TareaService servicio;
    private final CargaMasivaService cargaService;

    public TareaController(TareaService servicio, CargaMasivaService cargaService) {
        this.servicio = servicio;
        this.cargaService = cargaService;
    }

    @GetMapping
    public List<Tarea> listar() {
        return servicio.listar();
    }

    @GetMapping("/pendientes")
    public List<Tarea> pendientes() {
        return servicio.pendientes();
    }

    @GetMapping("/{id}")
    public Tarea obtener(@PathVariable Long id) {
        return servicio.buscarPorId(id);          // si no existe, ManejadorErrores responde 404
    }

    @PostMapping
    public ResponseEntity<Tarea> crear(@Valid @RequestBody TareaRequest request) {
        return ResponseEntity.status(HttpStatus.CREATED).body(servicio.crear(request));
    }

    @PutMapping("/{id}")
    public Tarea actualizar(@PathVariable Long id, @Valid @RequestBody TareaRequest request) {
        return servicio.actualizar(id, request);
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> eliminar(@PathVariable Long id) {
        servicio.eliminar(id);
        return ResponseEntity.noContent().build();
    }

    @PostMapping("/carga")
    public ResponseEntity<ReporteCarga> cargar(@RequestParam("archivo") MultipartFile archivo)
            throws IOException {
        if (archivo.isEmpty()) {
            throw new IllegalArgumentException("El archivo está vacío");
        }
        return ResponseEntity.ok(cargaService.cargar(archivo));
    }
}
```

> **Fíjate en lo que cambió respecto a la sesión 5:** el controlador ya no tiene `if (...isEmpty()) return notFound()`. Como el servicio lanza excepciones, el controlador queda más corto y el 404, 400 y 409 salen del `ManejadorErrores`. Es el mismo principio de separar responsabilidades, llevado un paso más allá.

### 6.6 Manejador de errores final

```java
@RestControllerAdvice
public class ManejadorErrores {

    private static final Logger log = LoggerFactory.getLogger(ManejadorErrores.class);

    @ExceptionHandler(TareaNoEncontradaException.class)
    public ResponseEntity<Map<String, Object>> noEncontrada(TareaNoEncontradaException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                .body(Map.of("estado", 404, "mensaje", ex.getMessage()));
    }

    @ExceptionHandler(TareaDuplicadaException.class)
    public ResponseEntity<Map<String, Object>> duplicada(TareaDuplicadaException ex) {
        return ResponseEntity.status(HttpStatus.CONFLICT)
                .body(Map.of("estado", 409, "mensaje", ex.getMessage()));
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, Object>> validacion(MethodArgumentNotValidException ex) {
        Map<String, String> errores = new HashMap<>();
        ex.getBindingResult().getFieldErrors()
                .forEach(e -> errores.put(e.getField(), e.getDefaultMessage()));
        return ResponseEntity.badRequest()
                .body(Map.of("estado", 400, "errores", errores));
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<Map<String, Object>> inesperado(Exception ex) {
        log.error("Error inesperado", ex);
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body(Map.of("estado", 500, "mensaje", "Error interno del servidor"));
    }
}
```

Las clases `TareaNoEncontradaException`, `TareaDuplicadaException`, `NotificacionService`, `CargaMasivaService`, `ReporteCarga` y `SeguridadConfig` son las de las secciones 4 y 5.

### 6.7 Qué ocurre en `POST /tareas` con el sistema completo

```text
 1. Postman envía POST /tareas + Basic Auth (admin) + JSON
 2. Filtros de seguridad: ¿credenciales válidas? ¿rol ADMIN? (si no: 401 o 403 y termina)
 3. TareaController.crear: Jackson convierte el JSON en TareaRequest
 4. @Valid comprueba @NotBlank y @Size (si falla: 400 desde ManejadorErrores)
 5. TareaService.crear: ¿ya existe el título? (si existe: 409 desde ManejadorErrores)
 6. Convierte el DTO en entidad Tarea y le pone la fecha de creación
 7. TareaRepository.save: Hibernate ejecuta INSERT en MySQL; MySQL genera el id
 8. NotificacionService.avisarTareaCreada: se lanza en otro hilo (correo a MailHog)
 9. El controlador responde 201 Created con la tarea en JSON (no espera al correo)
```

---

## 7. Glosario de anotaciones

| Anotación | Para qué sirve | Sesión |
|---|---|:---:|
| `@SpringBootApplication` | Configuración automática y escaneo de componentes (clase principal) | 1 |
| `@RestController` | Clase que atiende peticiones web y devuelve datos (JSON) | 1 |
| `@RequestMapping("/ruta")` | Prefijo común para todas las rutas de la clase | 4 |
| `@GetMapping` / `@PostMapping` / `@PutMapping` / `@DeleteMapping` | Asocia un método HTTP y una ruta a un método Java | 1 y 4 |
| `@PathVariable` | Toma un valor de la URL (`/tareas/{id}`) | 1 |
| `@RequestBody` | Convierte el JSON del cuerpo en un objeto Java | 4 |
| `@RequestParam` | Toma un parámetro de la petición (por ejemplo, un archivo) | 8 |
| `@Service` | Bean con reglas de negocio | 5 |
| `@Repository` | Bean de acceso a datos | 5 |
| `@Bean` | Un método que produce un bean administrado por Spring | 6 |
| `@Entity` / `@Table` | La clase se mapea a una tabla | 6 |
| `@Id` / `@GeneratedValue` | Clave primaria y su generación automática | 6 |
| `@NotBlank` / `@Size` | Reglas de validación sobre un campo | 7 |
| `@Valid` | Activa las validaciones del objeto recibido | 7 |
| `@RestControllerAdvice` | Captura excepciones de todos los controladores | 7 |
| `@ExceptionHandler` | Método que atiende un tipo de excepción | 7 |
| `@Configuration` | Clase que declara beans de configuración | 7 |
| `@EnableWebSecurity` | Activa Spring Security | 7 |
| `@Value("${propiedad}")` | Lee una propiedad de `application.properties` | 8 |
| `@Async` / `@EnableAsync` | Ejecutar un método en otro hilo / habilitarlo | 8 |
| `@Transactional` | Operaciones que se guardan todas o ninguna | 8 |

---

## 8. Errores frecuentes

| Síntoma | Causa probable | Solución | Sesión |
|---|---|---|:---:|
| `required a bean of type ... that could not be found` | Falta `@Service`, `@Repository` o `@RestController`, o la clase está fuera del paquete base | Agregar la anotación y revisar el paquete | 5 |
| `NoSuchElementException` | `get()` sobre un `Optional` vacío | Comprobar `isPresent()` / `isEmpty()` antes | 5 |
| Los datos no se comparten entre peticiones | Se creó el repositorio con `new` en vez de recibirlo por constructor | Usar inyección por constructor | 5 |
| El POST siempre responde 400 | La regla del servicio rechaza el título, o el JSON está mal formado | Revisar el título y el cuerpo | 5 |
| `Communications link failure` | MySQL no está corriendo o el puerto es otro | `docker ps` y revisar la URL | 6 |
| `Access denied for user` | Usuario o contraseña incorrectos | Revisar `application.properties` | 6 |
| `No default constructor for entity` | Falta el constructor vacío | Agregarlo a la entidad | 6 |
| La validación no se ejecuta | Falta `@Valid` o la dependencia | Revisar el controlador y el `pom.xml` | 7 |
| POST devuelve 403 con credenciales correctas | CSRF activo | Desactivarlo en la cadena de filtros | 7 |
| Siempre 401 | Cabecera `Authorization` mal enviada | Usar Basic Auth de Postman | 7 |
| `Could not resolve placeholder 'DB_USER'` | Variable de entorno sin definir | Definirla en el sistema o en el IDE | 7 |
| `Mail server connection failed` | MailHog no corre o el puerto es otro | `docker ps` y verificar el 1025 | 8 |
| `@Async` no se ejecuta / la respuesta tarda | Falta `@EnableAsync`, o se llama desde la misma clase | Agregarlo y llamar desde otra clase | 8 |
| `MaxUploadSizeExceededException` | Archivo mayor al límite | Reducirlo o subir el límite y mapear a 413 | 8 |
| Tildes mal leídas | Charset o codificación del CSV | UTF-8 en el archivo y en la URL | 6 y 8 |

---

## 9. Preguntas de repaso con respuesta

Intenta responder sin mirar. Las respuestas están elaboradas a partir del contenido de las guías.

**1. ¿Qué responsabilidad tiene cada componente de MVC y dónde está la Vista en una API REST?**
El Controlador recibe la petición y elige el código HTTP. El Modelo se reparte en el Servicio (reglas), el Repositorio (datos) y la clase de datos. La Vista es el JSON de la respuesta, que Spring genera con Jackson a partir de los getters.

**2. ¿Por qué el servicio no debe usar `ResponseEntity`?**
Porque no debe conocer HTTP: no sabe si lo llama una API web, otra aplicación o una prueba. Informa con `Optional`, `boolean` o excepciones, y el controlador (o el manejador de errores) lo traduce a códigos.

**3. ¿Qué ventaja tiene que Spring cree un único bean compartido?**
Todas las clases usan el mismo objeto, así que los datos se comparten (por ejemplo, la lista del repositorio) y no se crean copias distintas con cada `new`.

**4. ¿Qué cambió en el servicio y el controlador al migrar a MySQL y por qué cambió tan poco?**
Solo cambiaron las llamadas internas del servicio (`findAll`, `findById`, `save`...). Cambió poco porque el servicio y el controlador dependen de una abstracción (el repositorio), no de cómo guarda los datos.

**5. ¿Qué diferencia hay entre `save()` al crear y al actualizar?**
Si la entidad no tiene id (`null`), `save()` hace un `INSERT`. Si ya tiene un id existente, hace un `UPDATE`.

**6. ¿Por qué se usa `GenerationType.IDENTITY` con MySQL?**
Porque MySQL genera el id con su columna `AUTO_INCREMENT`; Hibernate delega la generación del id en la base de datos.

**7. ¿Qué riesgos tiene `ddl-auto=update` en producción?**
Hibernate modifica la estructura de la base automáticamente, sin control ni historial. Es cómodo para aprender, pero en producción se usan migraciones controladas.

**8. ¿Qué diferencia hay entre autenticación y autorización? ¿Y entre 401 y 403?**
Autenticación es comprobar quién eres; autorización, qué puedes hacer. 401: no te has identificado o tus credenciales fallan. 403: estás identificado, pero sin permiso para esa acción.

**9. ¿Por qué las excepciones se lanzan en el servicio pero se traducen a HTTP en el `@RestControllerAdvice`?**
Para mantener las responsabilidades separadas: el servicio expresa qué falló en términos del negocio, y el manejador central decide cómo responder en HTTP, de forma uniforme para todos los controladores.

**10. ¿Por qué no se devuelve al cliente el mensaje original de una excepción inesperada?**
Porque puede revelar detalles internos (clases, consultas, estructura). Se responde un mensaje genérico y el detalle se registra en el log.

**11. ¿Por qué HTTP Basic requiere HTTPS?**
Porque el usuario y la contraseña viajan en cada petición codificados en Base64, que no es cifrado. Sin HTTPS cualquiera que intercepte la petición puede leerlos.

**12. ¿Qué ventaja tiene un DTO frente a recibir la entidad directamente?**
Define exactamente qué datos puede enviar el cliente, sin exponer ni permitir modificar campos internos (como el id), y separa las reglas de validación de la API del mapeo a la base de datos.

**13. ¿Por qué el envío de correos es asíncrono?**
Para que la respuesta de la API no espere al servidor de correo, y para que un fallo del correo no rompa una operación que ya se guardó.

**14. ¿Qué hace `@Transactional` en la carga y qué pasaría sin él si el proceso falla a la mitad?**
Hace que las operaciones se guarden todas o ninguna. Sin él, podría quedar una carga a medias: algunas filas guardadas y otras no.

**15. ¿Por qué `IDENTITY` limita el procesamiento por lotes en MySQL?**
Porque Hibernate necesita ejecutar cada `INSERT` en el momento para que la base le devuelva el id generado, así que no puede agrupar las inserciones en un lote.

**16. Si el archivo tuviera un millón de filas, ¿qué problemas tendría esta solución y cómo los resolverías?**
Carga todas las filas válidas en memoria antes de guardar y la transacción sería enorme. Se resolvería procesando por bloques (por ejemplo, cada 500 filas), con una estrategia de inserción por lotes y una librería de CSV robusta.

---

*Fuente: guías «Java con Spring Boot», Sesiones 5 a 8 (Centro de Servicios Financieros). Las secciones marcadas como Por dentro y Complemento son explicaciones añadidas.*
