# Sistema de Gestión de Biblioteca

## Introducción general al proyecto

En este avance de proyecto final desarrollo de manera completa, detallada y estructurada el diseño de un **Sistema de Gestión de Biblioteca**, aplicando correctamente los principios de la **Programación Orientada a Objetos (POO)** y utilizando el **Lenguaje Unificado de Modelado (UML)** como herramienta principal para representar gráficamente el sistema antes de su implementación.

El propósito de este documento es demostrar que comprendo el proceso profesional de desarrollo de software, comenzando por el análisis del problema, pasando por la identificación de requerimientos y finalizando con el diseño lógico del sistema. A lo largo del texto explico todas las decisiones de diseño, describiendo el porqué de cada clase, atributo, método y relación.

El sistema está orientado a resolver una problemática real: la correcta administración de una biblioteca. Para ello considero aspectos clave como el control del inventario de libros, la gestión de usuarios, el seguimiento de préstamos y devoluciones, y la generación de información clara sobre el estado general del sistema.

Este diseño constituye la base para una futura implementación en **Java**, utilizando herramientas como el **Java Development Kit (JDK)** y **NetBeans**, por lo que se respetan estructuras compatibles con entornos de desarrollo profesionales.

---

## Contexto del problema

Una biblioteca maneja una gran cantidad de información y reglas que, si no se controlan adecuadamente, pueden generar errores como la pérdida de libros, préstamos duplicados o usuarios con más libros de los permitidos. Cuando estos procesos se llevan de manera manual, el margen de error aumenta considerablemente.

Por esta razón considero necesario diseñar un sistema informático que permita automatizar estos procesos, aplicar reglas de forma automática y mantener la información organizada, consistente y siempre actualizada.

---

## Objetivo general del sistema

El objetivo general de este sistema es diseñar una solución informática clara, robusta y escalable que permita administrar eficientemente los procesos principales de una biblioteca, aplicando los principios de la Programación Orientada a Objetos y el modelado UML.

---

## Objetivos específicos

Con el desarrollo de este sistema busco:

- Analizar un problema real y convertirlo en un modelo de software.
- Diseñar un sistema orientado a objetos con responsabilidades bien definidas.
- Garantizar el control del inventario de libros.
- Controlar el préstamo y devolución de libros.
- Aplicar reglas del sistema de manera automática.
- Facilitar una futura implementación en Java.
- Documentar todo el proceso de forma clara y profesional.

---

## Metodología de trabajo

Para desarrollar este diseño seguí una metodología estructurada:

1. Análisis del contexto de una biblioteca.  
2. Identificación de necesidades y problemas.  
3. Definición de requerimientos funcionales y no funcionales.  
4. Identificación de entidades principales.  
5. Diseño de clases orientadas a objetos.  
6. Elaboración del diagrama UML de clases.  
7. Documentación detallada del diseño.  

---

## Análisis de requerimientos

### Requerimientos funcionales

El sistema debe permitir:

1. Registrar préstamos de libros.  
2. Registrar devoluciones de libros.  
3. Validar la disponibilidad de ejemplares.  
4. Controlar el número máximo de préstamos por usuario.  
5. Actualizar automáticamente la disponibilidad de libros.  
6. Llevar el control de préstamos activos por usuario.  
7. Mantener información organizada de libros, usuarios y préstamos.  

---

### Requerimientos no funcionales

El sistema debe ser:

- Fácil de usar.  
- Robusto ante errores.  
- Ordenado y eficiente.  
- Fácil de mantener.  
- Escalable para futuras funcionalidades.  

---

## Enfoque de Programación Orientada a Objetos

Utilizo Programación Orientada a Objetos porque permite modelar el problema de forma natural, representando entidades reales mediante clases. Aplico principios como:

- Abstracción  
- Encapsulamiento  
- Modularidad  
- Responsabilidad única  

Cada clase tiene una función clara dentro del sistema y una única responsabilidad principal.

---

## Identificación y propósito de las clases del sistema

Para el diseño del sistema identifico tres clases principales:

- Libro  
- Usuario  
- Préstamo  

Cada clase representa una entidad real y cumple una función específica dentro del sistema, evitando duplicidad de responsabilidades.

---

## Diagrama UML de clases

El diagrama UML de clases representa la estructura interna del sistema antes de su implementación. En él se muestran las clases, sus atributos, métodos y las relaciones entre ellas. Este diagrama me sirve como guía directa para la programación y ayuda a detectar errores desde la etapa de diseño.

---

## Clase Libro

### Propósito de la clase Libro

Creo la clase **Libro** para representar cada libro físico que existe en la biblioteca. Esta clase centraliza toda la información bibliográfica y permite controlar la cantidad de ejemplares disponibles, evitando que se realicen préstamos incorrectos.

---

### Función principal

Administrar la información del libro y controlar la disponibilidad de ejemplares, garantizando la consistencia del inventario.

---

### Atributos

- idLibro: identifica de manera única al libro.  
- titulo: almacena el nombre del libro.  
- autor: guarda el nombre del autor.  
- isbn: identifica el libro de forma internacional.  
- anioPublicacion: indica el año de publicación.  
- ejemplaresTotales: indica cuántos ejemplares existen.  
- ejemplaresDisponibles: indica cuántos ejemplares se pueden prestar.  

Todos los atributos son privados para proteger la información.

---

### Métodos

- reducirEjemplares(): reduce la cantidad de ejemplares disponibles al realizar un préstamo.  
- aumentarEjemplares(): incrementa la cantidad de ejemplares disponibles al registrar una devolución.  
- hayDisponibilidad(): valida si existen ejemplares disponibles para préstamo.  

---

## Clase Usuario

### Propósito de la clase Usuario

Creo la clase **Usuario** para representar a las personas que utilizan la biblioteca y poder controlar cuántos libros tienen prestados, así como su información básica.

---

### Función principal

Gestionar la información del usuario y controlar el número de préstamos activos.

---

### Atributos

- idUsuario: identifica al usuario.  
- nombreCompleto: almacena el nombre del usuario.  
- tipoUsuario: clasifica el tipo de usuario.  
- numeroPrestamosActivos: controla la cantidad de préstamos activos.  

---

### Métodos

- puedePedirPrestamo(): valida si el usuario puede solicitar un nuevo préstamo.  
- incrementarPrestamo(): incrementa el número de préstamos activos.  
- disminuirPrestamo(): disminuye el número de préstamos activos.  

---

## Clase Préstamo

### Propósito de la clase Préstamo

Creo la clase **Préstamo** para registrar el proceso mediante el cual un usuario obtiene un libro, permitiendo llevar un control claro y ordenado de los préstamos.

---

### Función principal

Gestionar los préstamos y devoluciones, aplicando las reglas del sistema.

---

### Atributos

- idPrestamo: identifica el préstamo.  
- fechaPrestamo: registra la fecha del préstamo.  
- fechaDevolucion: registra la fecha de devolución.  
- usuario: referencia al usuario que realiza el préstamo.  
- libro: referencia al libro prestado.  

---

### Métodos

- registrarPrestamo(): registra el préstamo y devuelve true si se realizó correctamente.  
- registrarDevolucion(): registra la devolución del libro.  

---

## Relaciones entre las clases

- Un Usuario puede tener de cero a dos Préstamos activos.  
- Un Préstamo está asociado obligatoriamente a un Usuario.  
- Un Préstamo está asociado a un solo Libro.  
- Un Libro puede estar relacionado con múltiples Préstamos a lo largo del tiempo.  

La relación entre Usuario y Préstamo es de composición, ya que un préstamo no puede existir sin un usuario.  
La relación entre Libro y Préstamo es de agregación, ya que el libro existe independientemente del préstamo.

---

## Evidencias visuales de mi diagrama UML

![Diagrama UML](Diagrama_UML.png)

## Importancia del diseño del sistema

Este diseño me permite organizar correctamente el sistema, reducir errores, facilitar la programación y asegurar que el sistema pueda crecer en el futuro sin necesidad de rehacer su estructura base.

---

## Conclusión final

Con el desarrollo de este proyecto final demuestro que soy capaz de analizar una problemática real y transformarla en un diseño de software bien estructurado, aplicando correctamente la Programación Orientada a Objetos y el lenguaje UML. A lo largo del documento explico de manera clara para qué sirve cada clase, atributo y método, así como la relación que existe entre ellos.

Este Sistema de Gestión de Biblioteca constituye una base sólida para su implementación en Java, ya que cumple con buenas prácticas de diseño, mantiene responsabilidades bien definidas y facilita el mantenimiento del sistema. Además, su estructura permite que en el futuro se puedan agregar nuevas funcionalidades, como reportes avanzados, interfaces gráficas o conexión a bases de datos, sin afectar el diseño original.
