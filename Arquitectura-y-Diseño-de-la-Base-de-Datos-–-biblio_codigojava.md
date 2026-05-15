## Índice General

1. Introducción
2. Alcance del Documento
3. Arquitectura General de la Base de Datos
4. Modelo Conceptual
5. Modelo Lógico
6. Modelo Físico
7. Definición de Entidades
    7.1. Authors  
    7.2. Publishers  
    7.3. Categories  
    7.4. Books  
    7.5. Users  
    7.6. Loans  
    7.7. Histories  
8. Relaciones entre Entidades
9. Reglas de Integridad Referencial
10. Acciones en Cascada (ON DELETE / ON UPDATE)
11. Normalización Aplicada
12. Esquema SQL Real (SHOW CREATE TABLE)
13. Índices y Restricciones (PK, FK, UNIQUE)
14. Consideraciones de Diseño
15. Buenas Prácticas de Mantenimiento
16. Anexos Técnicos
    16.1. Consultas de Auditoría  
    16.2. Scripts de Verificación  
    16.3. Diagramas ERD  


# 1. Introducción

El presente documento constituye la especificación técnica oficial de la base de datos del sistema **biblio_codigojava**, utilizada por la plataforma de gestión bibliotecaria desarrollada en Spring Boot. Su propósito es proporcionar una visión completa, rigurosa y estructurada del diseño de la base de datos, permitiendo a desarrolladores, arquitectos y administradores comprender en profundidad su organización interna, sus entidades, relaciones, restricciones y reglas de integridad.

Este documento forma parte del conjunto de documentación técnica del proyecto y está orientado a:

- Desarrolladores backend que interactúan con la base de datos mediante JPA/Hibernate.
- Administradores de bases de datos responsables del mantenimiento, auditoría y optimización.
- Arquitectos de software que requieren una visión clara del modelo de datos.
- Equipos de QA que necesitan validar la coherencia del modelo frente a los requisitos funcionales.

La base de datos se encuentra implementada en **MySQL 8.x** y se despliega mediante un contenedor Docker, aunque este aspecto se documenta de forma separada en el anexo correspondiente al entorno de ejecución. El presente documento se centra exclusivamente en el **diseño conceptual, lógico y físico** de la base de datos.

El objetivo principal es garantizar:

- Integridad referencial y consistencia de los datos.
- Claridad en la estructura y propósito de cada entidad.
- Transparencia en las relaciones y reglas de cascada.
- Un modelo de datos estable, mantenible y alineado con las necesidades del sistema.

A lo largo de este documento se detallan los modelos conceptuales, lógicos y físicos, así como las decisiones de diseño que sustentan la arquitectura de datos del sistema.


# 2. Alcance del Documento

El presente documento define la arquitectura, el diseño y la estructura técnica de la base de datos del sistema **biblio_codigojava**, abarcando los modelos conceptual, lógico y físico que conforman el núcleo de persistencia de la aplicación.

El alcance incluye:

- La descripción detallada de todas las entidades que componen la base de datos.
- La definición de claves primarias, claves foráneas, índices y restricciones.
- El análisis de las relaciones entre entidades y sus reglas de integridad referencial.
- La documentación de las acciones en cascada (ON DELETE / ON UPDATE) aplicadas en el modelo.
- La representación del modelo físico mediante el esquema SQL real.
- Las decisiones de diseño adoptadas para garantizar consistencia, mantenibilidad y escalabilidad.

El alcance **no incluye**:

- La arquitectura de despliegue del sistema (contenedores Docker, orquestación, infraestructura).  
  Este contenido se documenta por separado en el anexo *“Entorno de Ejecución en Docker”*.
- La lógica de negocio implementada en el backend.
- La documentación de endpoints, controladores o servicios de la aplicación.
- La configuración de JPA/Hibernate o del ORM utilizado por el backend.
- Procedimientos operativos de administración del servidor MySQL fuera del modelo de datos.

Este documento se centra exclusivamente en el **diseño estructural de la base de datos**, proporcionando una referencia técnica precisa para desarrolladores, arquitectos y administradores.


# 3. Arquitectura General de la Base de Datos

La base de datos del sistema **biblio_codigojava** está diseñada bajo una arquitectura relacional clásica, implementada en **MySQL 8.x**, y orientada a garantizar integridad, consistencia y mantenibilidad a largo plazo. Su estructura se fundamenta en un conjunto de entidades principales que representan los elementos esenciales del dominio bibliotecario: libros, autores, editoriales, categorías, usuarios, préstamos e historiales.

El modelo se organiza siguiendo los principios de normalización (hasta 3FN), evitando redundancias y asegurando que cada entidad represente un concepto único dentro del sistema. Las relaciones entre tablas se establecen mediante claves foráneas con reglas de integridad referencial estrictas, priorizando la preservación documental y evitando eliminaciones en cascada en entidades críticas.

La arquitectura se compone de los siguientes elementos clave:

- **Entidades principales**: authors, publishers, categories, books, users, loans, histories.
- **Relaciones jerárquicas**: los libros dependen de autores, editoriales y categorías; los préstamos dependen de usuarios y libros; los historiales dependen de los préstamos.
- **Integridad referencial**: todas las relaciones están definidas mediante claves foráneas con reglas ON DELETE RESTRICT y ON UPDATE CASCADE, excepto en el caso de histories, donde se permite ON DELETE CASCADE.
- **Modelo físico optimizado**: cada tabla cuenta con claves primarias, índices únicos y restricciones que garantizan la coherencia de los datos.
- **Separación entre diseño y despliegue**: aunque la base de datos se ejecuta en un contenedor Docker, este documento se centra exclusivamente en su arquitectura interna, dejando el entorno de ejecución documentado en un anexo independiente.

Esta arquitectura proporciona una base sólida para el funcionamiento del sistema, permitiendo consultas eficientes, mantenimiento seguro y una evolución controlada del modelo de datos.


# 4. Modelo Conceptual

El modelo conceptual representa la estructura fundamental de la información gestionada por el sistema **biblio_codigojava**, describiendo las entidades principales del dominio y las relaciones existentes entre ellas. Este modelo se centra en los conceptos del negocio bibliotecario, sin considerar aún aspectos técnicos como tipos de datos, índices o restricciones físicas.

A nivel conceptual, la base de datos se organiza en torno a siete entidades principales:

- **Authors**: Representa a los autores de las obras registradas en el sistema.
- **Publishers**: Contiene la información de las editoriales responsables de la publicación de los libros.
- **Categories**: Define las categorías y subtemas que clasifican cada obra.
- **Books**: Constituye el núcleo del sistema, representando cada libro disponible en la biblioteca.
- **Users**: Agrupa a los usuarios registrados que pueden solicitar préstamos.
- **Loans**: Registra los préstamos realizados por los usuarios sobre los libros.
- **Histories**: Almacena los comentarios o reseñas asociados a préstamos ya realizados.

## Relaciones conceptuales

El modelo conceptual establece las siguientes relaciones entre entidades:

- **Un Author puede tener múltiples Books**, pero cada Book tiene un único Author principal.
- **Un Publisher puede publicar múltiples Books**, pero cada Book pertenece a un único Publisher.
- **Una Category puede clasificar múltiples Books**, pero cada Book pertenece a una única Category.
- **Un User puede realizar múltiples Loans**, pero cada Loan pertenece a un único User.
- **Un Book puede estar asociado a múltiples Loans**, pero cada Loan corresponde a un único Book.
- **Un Loan puede tener un único History**, y cada History está asociado a un único Loan.

Estas relaciones permiten estructurar el dominio bibliotecario de forma coherente, garantizando que cada entidad represente un concepto único y que las interacciones entre ellas reflejen los procesos reales del sistema.

El modelo conceptual sirve como base para la construcción del modelo lógico, donde se detallarán claves primarias, claves foráneas y cardinalidades exactas.


# 5. Modelo Lógico

El modelo lógico define la estructura formal de la base de datos del sistema **biblio_codigojava**, especificando las entidades, sus claves primarias, claves foráneas y las relaciones entre ellas. Este modelo constituye la base para la implementación física en MySQL y garantiza la integridad referencial del sistema.

A continuación se describen las entidades y sus relaciones desde una perspectiva estrictamente lógica, sin detallar aún los tipos de datos ni configuraciones específicas del motor.

---

## 5.1. Entidades y Claves Primarias

El sistema está compuesto por siete entidades principales, cada una con su clave primaria definida:

- **Authors**  
  - PK: `author_id`

- **Publishers**  
  - PK: `publisher_id`

- **Categories**  
  - PK: `category_id`

- **Books**  
  - PK: `isbn`

- **Users**  
  - PK: `user_id`

- **Loans**  
  - PK: `loan_id`

- **Histories**  
  - PK: `history_id`

---

## 5.2. Relaciones y Claves Foráneas

El modelo lógico establece las siguientes relaciones formales entre entidades:

### **Books**
- FK `author_id` → Authors(`author_id`)
- FK `publisher_id` → Publishers(`publisher_id`)
- FK `category_id` → Categories(`category_id`)

### **Loans**
- FK `user_id` → Users(`user_id`)
- FK `isbn` → Books(`isbn`)

### **Histories**
- FK `loan_id` → Loans(`loan_id`)

---

## 5.3. Cardinalidades Lógicas

Las cardinalidades derivadas del modelo conceptual se formalizan de la siguiente manera:

- **Authors (1) → (N) Books**  
  Un autor puede tener múltiples libros; cada libro tiene un único autor.

- **Publishers (1) → (N) Books**  
  Una editorial puede publicar múltiples libros; cada libro pertenece a una única editorial.

- **Categories (1) → (N) Books**  
  Una categoría puede clasificar múltiples libros; cada libro pertenece a una única categoría.

- **Users (1) → (N) Loans**  
  Un usuario puede realizar múltiples préstamos; cada préstamo pertenece a un único usuario.

- **Books (1) → (N) Loans**  
  Un libro puede estar asociado a múltiples préstamos; cada préstamo corresponde a un único libro.

- **Loans (1) → (1) Histories**  
  Cada préstamo puede tener un único historial asociado; cada historial pertenece a un único préstamo.

---

## 5.4. Restricciones Lógicas

El modelo lógico incorpora las siguientes restricciones:

- **Integridad de entidad**:  
  Todas las entidades poseen claves primarias no nulas y únicas.

- **Integridad referencial**:  
  Todas las relaciones están definidas mediante claves foráneas explícitas.

- **Restricciones de unicidad**:  
  - Authors: `name_author` es único.  
  - Users: `dni`, `email` y `phone` son únicos.

- **Reglas de actualización y eliminación**:  
  - ON UPDATE: CASCADE en todas las relaciones.  
  - ON DELETE:  
    - RESTRICT en todas las entidades principales (Authors, Publishers, Categories, Users, Books).  
    - CASCADE únicamente en la relación Histories → Loans.

Estas reglas garantizan la consistencia del modelo y evitan la pérdida accidental de información crítica.

---

El modelo lógico constituye la base para el modelo físico, donde se detallarán los tipos de datos, longitudes, índices y definiciones completas de cada tabla.


# 6. Modelo Físico

El modelo físico describe la implementación concreta de la base de datos **biblio_codigojava** en MySQL 8.x. Incluye la definición exacta de las tablas, los tipos de datos utilizados, las restricciones aplicadas y las claves primarias y foráneas que garantizan la integridad del sistema.

A continuación se detalla la estructura física de cada entidad, basada en el estado real del esquema.

---

## 6.1. Authors

| Campo        | Tipo          | Nulo | Clave | Extra          |
|--------------|---------------|------|-------|----------------|
| author_id    | int           | NO   | PK    | auto_increment |
| name_author  | varchar(100)  | NO   | UNIQUE|                |

**Restricciones:**
- PK: `author_id`
- UNIQUE: `name_author`

---

## 6.2. Publishers

| Campo          | Tipo          | Nulo | Clave | Extra          |
|----------------|---------------|------|-------|----------------|
| publisher_id   | int           | NO   | PK    | auto_increment |
| name_publisher | varchar(100)  | NO   |       |                |
| address        | varchar(100)  | YES  |       |                |
| city           | varchar(40)   | YES  |       |                |
| province       | varchar(30)   | YES  |       |                |
| postal_code    | varchar(20)   | YES  |       |                |
| country        | varchar(30)   | YES  |       |                |
| phone          | varchar(16)   | YES  |       |                |
| notes          | varchar(255)  | YES  |       |                |

**Restricciones:**
- PK: `publisher_id`

---

## 6.3. Categories

| Campo             | Tipo         | Nulo | Clave | Extra          |
|-------------------|--------------|------|-------|----------------|
| category_id       | int          | NO   | PK    | auto_increment |
| name_category     | varchar(30)  | NO   |       |                |
| subtopic_category | varchar(30)  | YES  |       |                |

**Restricciones:**
- PK: `category_id`

---

## 6.4. Books

| Campo        | Tipo          | Nulo | Clave | Extra |
|--------------|---------------|------|-------|-------|
| isbn         | varchar(13)   | NO   | PK    |       |
| title        | varchar(55)   | NO   |       |       |
| pages        | int           | YES  |       |       |
| summary      | varchar(255)  | YES  |       |       |
| edition_date | date          | YES  |       |       |
| book_cover   | varchar(255)  | YES  |       |       |
| book_file    | varchar(255)  | YES  |       |       |
| language     | varchar(20)   | YES  |       |       |
| authors      | varchar(100)  | YES  |       |       |
| author_id    | int           | YES  | FK    |       |
| publisher_id | int           | YES  | FK    |       |
| category_id  | int           | YES  | FK    |       |

**Restricciones:**
- PK: `isbn`
- FK: `author_id` → Authors(`author_id`)
- FK: `publisher_id` → Publishers(`publisher_id`)
- FK: `category_id` → Categories(`category_id`)

**Reglas ON DELETE / ON UPDATE:**
- ON UPDATE CASCADE en todas las FK
- ON DELETE RESTRICT en todas las FK

---

## 6.5. Users

| Campo             | Tipo          | Nulo | Clave  | Extra          |
|-------------------|---------------|------|--------|----------------|
| user_id           | int           | NO   | PK     | auto_increment |
| fullname          | varchar(100)  | NO   |        |                |
| dni               | varchar(20)   | YES  | UNIQUE |                |
| address           | varchar(100)  | YES  |        |                |
| city              | varchar(40)   | YES  |        |                |
| province          | varchar(30)   | YES  |        |                |
| postal_code       | varchar(20)   | YES  |        |                |
| country           | varchar(30)   | YES  |        |                |
| phone             | varchar(16)   | YES  | UNIQUE |                |
| email             | varchar(120)  | YES  | UNIQUE |                |
| password          | varchar(255)  | YES  |        |                |
| registration_date | date          | YES  |        |                |
| user_drop         | tinyint(1)    | YES  |        | default 0      |
| days_disciplinary | int           | YES  |        | default 0      |
| role              | varchar(20)   | YES  |        |                |

**Restricciones:**
- PK: `user_id`
- UNIQUE: `dni`, `email`, `phone`

---

## 6.6. Loans

| Campo       | Tipo         | Nulo | Clave | Extra          |
|-------------|--------------|------|-------|----------------|
| loan_id     | int          | NO   | PK    | auto_increment |
| loan_date   | date         | YES  |       |                |
| return_date | date         | YES  |       |                |
| user_id     | int          | YES  | FK    |                |
| isbn        | varchar(13)  | YES  | FK    |                |

**Restricciones:**
- PK: `loan_id`
- FK: `user_id` → Users(`user_id`)
- FK: `isbn` → Books(`isbn`)

**Reglas ON DELETE / ON UPDATE:**
- ON UPDATE CASCADE
- ON DELETE RESTRICT

---

## 6.7. Histories

| Campo         | Tipo          | Nulo | Clave | Extra          |
|---------------|---------------|------|-------|----------------|
| history_id    | int           | NO   | PK    | auto_increment |
| loan_id       | int           | YES  | FK    |                |
| date_feedback | date          | YES  |       |                |
| feedback      | varchar(255)  | YES  |       |                |

**Restricciones:**
- PK: `history_id`
- FK: `loan_id` → Loans(`loan_id`)

**Reglas ON DELETE / ON UPDATE:**
- ON UPDATE CASCADE
- ON DELETE CASCADE


# 7. Definición de Entidades

Esta sección describe en detalle cada una de las entidades que componen la base de datos del sistema **biblio_codigojava**. Para cada entidad se especifica su propósito funcional, su rol dentro del dominio bibliotecario y su relación con otras entidades del modelo. Esta información permite comprender la estructura interna del sistema y facilita el trabajo de desarrolladores, arquitectos y administradores de bases de datos.

---

## 7.1. Authors

### Descripción funcional
La entidad **Authors** almacena la información de los autores de las obras registradas en el sistema. Representa un catálogo único de autores, evitando duplicidades mediante una restricción de unicidad sobre el nombre del autor. Esta entidad es fundamental para la clasificación y referencia de los libros.

### Rol dentro del sistema
- Actúa como entidad maestra en la relación con **Books**.
- Permite identificar de forma inequívoca al autor principal de cada obra.
- Garantiza consistencia en la catalogación de libros.

### Relaciones
- **Relación 1:N con Books**  
  Un autor puede estar asociado a múltiples libros.  
  Cada libro referencia a un único autor mediante la clave foránea `author_id`.

### Estructura física (resumen)
- `author_id` (PK, auto_increment)  
- `name_author` (UNIQUE, no nulo)

### Restricciones relevantes
- **PRIMARY KEY**: `author_id`
- **UNIQUE**: `name_author`  
  Garantiza que no existan autores duplicados en el sistema.


## 7.2. Publishers

### Descripción funcional
La entidad **Publishers** almacena la información de las editoriales responsables de la publicación de los libros registrados en el sistema. Su propósito es mantener un catálogo estructurado y normalizado de editoriales, permitiendo la correcta identificación y clasificación de cada obra dentro del dominio bibliotecario.

Esta entidad actúa como referencia para los libros y contribuye a la integridad documental del sistema, evitando duplicidades y proporcionando datos relevantes para informes, búsquedas y procesos administrativos.

### Rol dentro del sistema
- Funciona como entidad maestra para la relación con **Books**.
- Permite asociar cada libro a su editorial correspondiente.
- Facilita la gestión de metadatos editoriales (dirección, contacto, notas).
- Contribuye a la normalización del modelo evitando almacenar información redundante en la tabla de libros.

### Relaciones
- **Relación 1:N con Books**  
  Una editorial puede publicar múltiples libros.  
  Cada libro referencia a una única editorial mediante la clave foránea `publisher_id`.

### Estructura física (resumen)
- `publisher_id` (PK, auto_increment)  
- `name_publisher` (varchar(100), no nulo)  
- `address` (varchar(100), opcional)  
- `city` (varchar(40), opcional)  
- `province` (varchar(30), opcional)  
- `postal_code` (varchar(20), opcional)  
- `country` (varchar(30), opcional)  
- `phone` (varchar(16), opcional)  
- `notes` (varchar(255), opcional)

### Restricciones relevantes
- **PRIMARY KEY**: `publisher_id`
- **FOREIGN KEY en Books**:  
  `publisher_id` → Publishers(`publisher_id`)  
  - ON UPDATE CASCADE  
  - ON DELETE RESTRICT  

Estas reglas garantizan que no se puedan eliminar editoriales que tengan libros asociados, preservando la integridad del catálogo.


## 7.3. Categories

### Descripción funcional
La entidad **Categories** almacena la clasificación temática de los libros registrados en el sistema. Su propósito es proporcionar una estructura jerárquica simple compuesta por una categoría principal (`name_category`) y un subtema opcional (`subtopic_category`), permitiendo organizar y filtrar las obras de forma eficiente.

Esta entidad actúa como un catálogo de referencia que evita la duplicación de categorías y garantiza la coherencia en la clasificación bibliográfica.

### Rol dentro del sistema
- Funciona como entidad maestra para la relación con **Books**.
- Permite categorizar cada libro dentro de un tema principal y un subtema.
- Facilita búsquedas, filtros y generación de informes basados en clasificación temática.
- Contribuye a la normalización del modelo evitando almacenar texto repetido en la tabla de libros.

### Relaciones
- **Relación 1:N con Books**  
  Una categoría puede estar asociada a múltiples libros.  
  Cada libro referencia a una única categoría mediante la clave foránea `category_id`.

### Estructura física (resumen)
- `category_id` (PK, auto_increment)  
- `name_category` (varchar(30), no nulo)  
- `subtopic_category` (varchar(30), opcional)

### Restricciones relevantes
- **PRIMARY KEY**: `category_id`
- **FOREIGN KEY en Books**:  
  `category_id` → Categories(`category_id`)  
  - ON UPDATE CASCADE  
  - ON DELETE RESTRICT  

Estas reglas garantizan que no se puedan eliminar categorías que tengan libros asociados, preservando la integridad del catálogo temático.


## 7.4. Books

### Descripción funcional
La entidad **Books** constituye el núcleo central del sistema **biblio_codigojava**. Representa cada obra disponible en la biblioteca digital, almacenando tanto sus metadatos bibliográficos como la información necesaria para su gestión, consulta y préstamo.

Esta entidad integra datos editoriales, clasificación temática, autoría y recursos digitales (portada y archivo del libro), convirtiéndose en el punto de referencia principal para múltiples procesos del sistema: préstamos, búsquedas, historiales y visualización de contenido.

### Rol dentro del sistema
- Es la entidad principal del dominio bibliotecario.
- Actúa como punto de unión entre autores, editoriales y categorías.
- Proporciona la información necesaria para la gestión de préstamos.
- Permite almacenar recursos digitales asociados (portada y archivo PDF).
- Facilita búsquedas avanzadas por título, autor, categoría o idioma.

### Relaciones
- **Relación N:1 con Authors**  
  Cada libro pertenece a un único autor.  
  FK: `author_id` → Authors(`author_id`)

- **Relación N:1 con Publishers**  
  Cada libro pertenece a una única editorial.  
  FK: `publisher_id` → Publishers(`publisher_id`)

- **Relación N:1 con Categories**  
  Cada libro se clasifica en una única categoría.  
  FK: `category_id` → Categories(`category_id`)

- **Relación 1:N con Loans**  
  Un libro puede estar asociado a múltiples préstamos.  
  FK en Loans: `isbn` → Books(`isbn`)

### Estructura física (resumen)
- `isbn` (PK, varchar(13), no nulo)  
- `title` (varchar(55), no nulo)  
- `pages` (int, opcional)  
- `summary` (varchar(255), opcional)  
- `edition_date` (date, opcional)  
- `book_cover` (varchar(255), opcional)  
- `book_file` (varchar(255), opcional)  
- `language` (varchar(20), opcional)  
- `authors` (varchar(100), opcional) — metadato descriptivo  
- `author_id` (int, FK, opcional)  
- `publisher_id` (int, FK, opcional)  
- `category_id` (int, FK, opcional)

### Restricciones relevantes
- **PRIMARY KEY**: `isbn`
- **FOREIGN KEYS**:  
  - `author_id` → Authors(`author_id`)  
  - `publisher_id` → Publishers(`publisher_id`)  
  - `category_id` → Categories(`category_id`)  

### Reglas ON DELETE / ON UPDATE
- **ON UPDATE CASCADE** en todas las claves foráneas.  
- **ON DELETE RESTRICT** en todas las relaciones.  

Estas reglas garantizan que:
- No se puedan eliminar autores, editoriales o categorías que tengan libros asociados.  
- La integridad del catálogo bibliográfico se mantenga en todo momento.  
- Las actualizaciones de claves primarias se propaguen automáticamente sin pérdida de consistencia.

### Consideraciones de diseño
- El uso de `isbn` como clave primaria garantiza unicidad global y evita claves artificiales.  
- Los campos `book_cover` y `book_file` almacenan rutas relativas, no binarios, optimizando el rendimiento.  
- El campo `authors` se mantiene como metadato descriptivo para búsquedas rápidas, sin sustituir la relación formal con Authors.


## 7.6. Loans

### Descripción funcional
La entidad **Loans** registra los préstamos realizados por los usuarios sobre los libros disponibles en el sistema **biblio_codigojava**. Representa el núcleo operativo del proceso de circulación bibliotecaria, permitiendo controlar qué usuario tiene qué libro, desde cuándo y hasta cuándo.

Esta entidad es esencial para la gestión de disponibilidad, control de retrasos, generación de historiales y aplicación de sanciones disciplinarias.

### Rol dentro del sistema
- Actúa como entidad puente entre **Users** y **Books**.
- Permite registrar cada operación de préstamo con fechas de inicio y devolución.
- Facilita la gestión de disponibilidad de ejemplares.
- Sirve como base para la creación de historiales mediante la entidad **Histories**.
- Permite auditorías y reportes sobre actividad de usuarios y circulación de libros.

### Relaciones
- **Relación N:1 con Users**  
  Cada préstamo pertenece a un único usuario.  
  FK: `user_id` → Users(`user_id`)

- **Relación N:1 con Books**  
  Cada préstamo corresponde a un único libro.  
  FK: `isbn` → Books(`isbn`)

- **Relación 1:1 con Histories**  
  Cada préstamo puede tener un historial asociado.  
  FK en Histories: `loan_id` → Loans(`loan_id`)

### Estructura física (resumen)
- `loan_id` (PK, auto_increment)  
- `loan_date` (date, opcional)  
- `return_date` (date, opcional)  
- `user_id` (int, FK, opcional)  
- `isbn` (varchar(13), FK, opcional)

### Restricciones relevantes
- **PRIMARY KEY**: `loan_id`
- **FOREIGN KEYS**:  
  - `user_id` → Users(`user_id`)  
  - `isbn` → Books(`isbn`)

### Reglas ON DELETE / ON UPDATE
- **ON UPDATE CASCADE** en todas las claves foráneas.  
- **ON DELETE RESTRICT** en ambas relaciones.  

Estas reglas garantizan que:
- No se puedan eliminar usuarios o libros que tengan préstamos asociados.  
- Las actualizaciones de claves primarias se propaguen sin pérdida de integridad.  

### Consideraciones de diseño
- La ausencia de restricciones NOT NULL en `user_id` y `isbn` permite flexibilidad en cargas iniciales, pero en operación normal deben considerarse obligatorios.  
- La relación 1:1 con Histories permite almacenar reseñas o comentarios posteriores al préstamo sin sobrecargar la tabla principal.


## 7.7. Histories

### Descripción funcional
La entidad **Histories** almacena los comentarios, reseñas o valoraciones que los usuarios realizan tras finalizar un préstamo. Representa el registro histórico asociado a cada operación de préstamo, permitiendo conservar información cualitativa sobre la experiencia del usuario con el libro.

Su propósito es complementar la información operativa de Loans con datos descriptivos que pueden utilizarse para análisis, retroalimentación y mejora del servicio bibliotecario.

### Rol dentro del sistema
- Actúa como extensión de la entidad **Loans**, aportando información adicional posterior al préstamo.
- Permite almacenar reseñas sin sobrecargar la tabla de préstamos.
- Facilita auditorías y consultas históricas sobre la actividad de los usuarios.
- Garantiza que cada historial esté vinculado a un préstamo específico.

### Relaciones
- **Relación 1:1 con Loans**  
  Cada historial pertenece a un único préstamo.  
  FK: `loan_id` → Loans(`loan_id`)

  Esta relación es estricta:  
  - Un préstamo puede tener **cero o un** historial.  
  - Un historial **siempre** pertenece a un préstamo existente.

### Estructura física (resumen)
- `history_id` (PK, auto_increment)  
- `loan_id` (int, FK, opcional)  
- `date_feedback` (date, opcional)  
- `feedback` (varchar(255), opcional)

### Restricciones relevantes
- **PRIMARY KEY**: `history_id`
- **FOREIGN KEY**:  
  - `loan_id` → Loans(`loan_id`)

### Reglas ON DELETE / ON UPDATE
- **ON UPDATE CASCADE**  
  Mantiene la integridad si el identificador del préstamo cambia.

- **ON DELETE CASCADE**  
  Si un préstamo se elimina, su historial asociado se elimina automáticamente.

  Esta es la única relación del sistema donde se permite eliminación en cascada, ya que los historiales no representan información crítica para la integridad del catálogo.

### Consideraciones de diseño
- La separación entre Loans y Histories evita sobrecargar la tabla de préstamos con información no operativa.  
- La relación 1:1 permite mantener un historial limpio y estructurado.  
- El campo `feedback` se limita a 255 caracteres para garantizar eficiencia en consultas y almacenamiento.


# 8. Relaciones entre Entidades

El modelo de datos del sistema **biblio_codigojava** se estructura mediante un conjunto de relaciones que conectan las entidades principales del dominio bibliotecario. Estas relaciones garantizan la integridad referencial, la coherencia del catálogo y el correcto funcionamiento de los procesos de préstamo, clasificación y registro histórico.

A continuación se describen las relaciones formales entre entidades, su cardinalidad y su propósito dentro del sistema.

---

## 8.1. Authors → Books (1:N)

- **Un autor puede tener múltiples libros.**
- **Cada libro pertenece a un único autor.**

**Clave foránea:**  
`Books.author_id` → `Authors.author_id`

**Reglas:**  
- ON UPDATE CASCADE  
- ON DELETE RESTRICT  

Esta relación garantiza que no existan libros sin autor válido y evita la eliminación accidental de autores con obras asociadas.

---

## 8.2. Publishers → Books (1:N)

- **Una editorial puede publicar múltiples libros.**
- **Cada libro pertenece a una única editorial.**

**Clave foránea:**  
`Books.publisher_id` → `Publishers.publisher_id`

**Reglas:**  
- ON UPDATE CASCADE  
- ON DELETE RESTRICT  

Permite mantener un catálogo editorial consistente y evita la pérdida de trazabilidad bibliográfica.

---

## 8.3. Categories → Books (1:N)

- **Una categoría puede clasificar múltiples libros.**
- **Cada libro pertenece a una única categoría.**

**Clave foránea:**  
`Books.category_id` → `Categories.category_id`

**Reglas:**  
- ON UPDATE CASCADE  
- ON DELETE RESTRICT  

Asegura una clasificación temática coherente y evita categorías huérfanas.

---

## 8.4. Users → Loans (1:N)

- **Un usuario puede realizar múltiples préstamos.**
- **Cada préstamo pertenece a un único usuario.**

**Clave foránea:**  
`Loans.user_id` → `Users.user_id`

**Reglas:**  
- ON UPDATE CASCADE  
- ON DELETE RESTRICT  

Impide eliminar usuarios con préstamos asociados y mantiene la trazabilidad de la actividad.

---

## 8.5. Books → Loans (1:N)

- **Un libro puede estar asociado a múltiples préstamos.**
- **Cada préstamo corresponde a un único libro.**

**Clave foránea:**  
`Loans.isbn` → `Books.isbn`

**Reglas:**  
- ON UPDATE CASCADE  
- ON DELETE RESTRICT  

Garantiza que no existan préstamos sin libro válido y preserva la integridad del catálogo.

---

## 8.6. Loans → Histories (1:1)

- **Cada préstamo puede tener un único historial asociado.**
- **Cada historial pertenece a un único préstamo.**

**Clave foránea:**  
`Histories.loan_id` → `Loans.loan_id`

**Reglas:**  
- ON UPDATE CASCADE  
- ON DELETE CASCADE  

Esta es la única relación con eliminación en cascada, ya que los historiales dependen completamente del préstamo y no representan información crítica para la integridad del sistema.

---

## 8.7. Resumen gráfico conceptual (texto)

- Authors (1) → (N) Books  
- Publishers (1) → (N) Books  
- Categories (1) → (N) Books  
- Users (1) → (N) Loans  
- Books (1) → (N) Loans  
- Loans (1) → (1) Histories  

Estas relaciones conforman un modelo relacional coherente, normalizado y alineado con los procesos reales del sistema bibliotecario.


# 9. Reglas de Integridad Referencial

La integridad referencial del sistema **biblio_codigojava** se garantiza mediante un conjunto de reglas que controlan la relación entre entidades, evitando inconsistencias, datos huérfanos y pérdidas accidentales de información. Estas reglas se aplican a través de claves primarias, claves foráneas, restricciones de unicidad y políticas ON DELETE / ON UPDATE definidas en el modelo físico.

A continuación se detallan las reglas que rigen la integridad del sistema.

---

## 9.1. Integridad de Entidad

Cada tabla del sistema posee una clave primaria única y no nula:

- Authors → `author_id`
- Publishers → `publisher_id`
- Categories → `category_id`
- Books → `isbn`
- Users → `user_id`
- Loans → `loan_id`
- Histories → `history_id`

Estas claves garantizan que cada registro sea identificable de forma inequívoca.

---

## 9.2. Integridad de Dominio

Cada campo respeta su tipo de dato, longitud y restricciones:

- Campos de texto con longitudes definidas (ej. `varchar(55)` para títulos).
- Fechas válidas en `loan_date`, `return_date`, `edition_date`, `date_feedback`.
- Campos booleanos representados como `tinyint(1)` (`user_drop`).
- Campos opcionales permiten valores NULL cuando corresponde.

---

## 9.3. Integridad Referencial (Claves Foráneas)

Las relaciones entre entidades se implementan mediante claves foráneas explícitas:

### Books
- `author_id` → Authors(`author_id`)
- `publisher_id` → Publishers(`publisher_id`)
- `category_id` → Categories(`category_id`)

### Loans
- `user_id` → Users(`user_id`)
- `isbn` → Books(`isbn`)

### Histories
- `loan_id` → Loans(`loan_id`)

Estas claves garantizan que no existan libros sin autor, préstamos sin usuario o historiales sin préstamo.

---

## 9.4. Reglas ON UPDATE

Todas las claves foráneas del sistema utilizan:

- **ON UPDATE CASCADE**

Esto asegura que si una clave primaria cambia (caso poco frecuente pero permitido), el cambio se propaga automáticamente a las tablas relacionadas, manteniendo la coherencia del modelo.

---

## 9.5. Reglas ON DELETE

El sistema aplica políticas estrictas para evitar la pérdida accidental de información:

### ON DELETE RESTRICT (predeterminado)
Se aplica en todas las relaciones críticas:

- Authors → Books  
- Publishers → Books  
- Categories → Books  
- Users → Loans  
- Books → Loans  

**Efecto:**  
No se permite eliminar un registro maestro si existen registros dependientes.

Esto protege la integridad del catálogo bibliográfico y la trazabilidad de préstamos.

### ON DELETE CASCADE (excepción controlada)
Se aplica únicamente en:

- Loans → Histories

**Efecto:**  
Si un préstamo se elimina, su historial asociado se elimina automáticamente.

Esta regla es segura porque los historiales dependen completamente del préstamo y no representan información crítica para la integridad del sistema.

---

## 9.6. Restricciones de Unicidad

El sistema define restricciones UNIQUE para evitar duplicidades:

- Authors: `name_author`
- Users: `dni`, `email`, `phone`

Estas restricciones garantizan la consistencia de datos personales y la identificación inequívoca de usuarios y autores.

---

## 9.7. Resumen General

- **Integridad de entidad:** todas las tablas tienen PK no nulas.  
- **Integridad de dominio:** tipos de datos y longitudes estrictas.  
- **Integridad referencial:** todas las relaciones están definidas mediante FK.  
- **ON UPDATE CASCADE:** en todas las relaciones.  
- **ON DELETE RESTRICT:** en todas las entidades principales.  
- **ON DELETE CASCADE:** solo en Histories → Loans.  
- **Unicidad:** aplicada en campos críticos para evitar duplicados.

Estas reglas garantizan un modelo robusto, coherente y resistente a inconsistencias, alineado con las mejores prácticas de diseño de bases de datos relacionales.


# 10. Índices y Optimización

El rendimiento de la base de datos **biblio_codigojava** se sustenta en un conjunto de índices estratégicamente definidos para acelerar búsquedas, garantizar unicidad y optimizar las operaciones de lectura y escritura. Esta sección describe los índices existentes, su propósito y las decisiones de optimización aplicadas al modelo.

---

## 10.1. Índices Primarios (PRIMARY KEY)

Cada tabla define un índice primario que garantiza acceso rápido y eficiente a los registros:

- Authors → `author_id`
- Publishers → `publisher_id`
- Categories → `category_id`
- Books → `isbn`
- Users → `user_id`
- Loans → `loan_id`
- Histories → `history_id`

Los índices primarios se implementan como **BTREE**, optimizando búsquedas por clave y operaciones JOIN.

---

## 10.2. Índices Únicos (UNIQUE)

Se utilizan para garantizar integridad lógica y evitar duplicidades:

### Authors
- `name_author` (UNIQUE)

### Users
- `dni` (UNIQUE)
- `email` (UNIQUE)
- `phone` (UNIQUE)

Estos índices permiten búsquedas rápidas por identificadores personales y evitan inconsistencias en datos sensibles.

---

## 10.3. Índices en Claves Foráneas (FK Indexes)

MySQL crea automáticamente índices en las columnas que actúan como claves foráneas, optimizando las operaciones JOIN y las validaciones de integridad referencial.

### Books
- `author_id`
- `publisher_id`
- `category_id`

### Loans
- `user_id`
- `isbn`

### Histories
- `loan_id`

Estos índices son esenciales para mantener un rendimiento óptimo en consultas que involucran relaciones entre tablas.

---

## 10.4. Estrategias de Optimización Aplicadas

### Normalización hasta 3FN
El modelo evita redundancias y minimiza el tamaño de las tablas, reduciendo el coste de almacenamiento y mejorando la eficiencia de lectura.

### Uso de claves naturales y artificiales
- `isbn` se utiliza como clave natural en Books, evitando claves sintéticas innecesarias.
- El resto de entidades utilizan claves artificiales auto_increment para optimizar JOINs y mantener consistencia.

### Campos opcionales para reducir carga
Muchos campos permiten NULL, lo que reduce el tamaño de filas y mejora el rendimiento en tablas con alta lectura.

### Separación de información operativa e histórica
- Loans contiene solo datos operativos.
- Histories almacena información descriptiva no crítica.

Esto evita sobrecargar la tabla de préstamos y mejora la velocidad de consultas frecuentes.

---

## 10.5. Recomendaciones de Optimización Futuras

Aunque el modelo actual es eficiente, se sugieren mejoras opcionales:

- Crear índices compuestos en consultas de uso intensivo (por ejemplo, `loan_date` + `user_id`).
- Implementar particionamiento por fecha en Loans si el volumen crece significativamente.
- Añadir índices FULLTEXT en `summary` o `feedback` si se habilitan búsquedas avanzadas.

Estas optimizaciones deben aplicarse según el crecimiento real del sistema y los patrones de uso.

---

## 10.6. Resumen General

- Todas las PK y FK están indexadas.
- Los índices UNIQUE garantizan integridad en datos críticos.
- El modelo está normalizado y optimizado para consultas frecuentes.
- La estructura favorece JOINs rápidos y operaciones de lectura eficientes.
- Se han identificado posibles mejoras futuras para escenarios de alta carga.

El conjunto de índices actual proporciona un equilibrio óptimo entre rendimiento, integridad y mantenibilidad.


# 11. Vistas y Consultas Relevantes

El sistema **biblio_codigojava** no define vistas físicas en la base de datos por defecto, pero existen consultas SQL recurrentes que resultan esenciales para la administración, auditoría y análisis del sistema. Esta sección documenta dichas consultas y propone vistas lógicas opcionales que pueden implementarse para facilitar el trabajo de desarrolladores y administradores.

---

## 11.1. Vistas Lógicas Propuestas

Aunque no están implementadas físicamente, se recomiendan las siguientes vistas para mejorar la legibilidad y reutilización de consultas complejas.

### Vista: `view_books_full`
Proporciona una visión completa de cada libro con su autor, editorial y categoría.

```sql
CREATE VIEW view_books_full AS
SELECT 
    b.isbn,
    b.title,
    b.edition_date,
    b.language,
    a.name_author,
    p.name_publisher,
    c.name_category,
    c.subtopic_category
FROM Books b
JOIN Authors a ON b.author_id = a.author_id
JOIN Publishers p ON b.publisher_id = p.publisher_id
JOIN Categories c ON b.category_id = c.category_id;
```

### Vista: view_loans_detailed
Muestra préstamos con información del usuario y del libro.

```sql
CREATE VIEW view_loans_detailed AS
SELECT 
    l.loan_id,
    l.loan_date,
    l.return_date,
    u.fullname AS user_name,
    u.email AS user_email,
    b.title AS book_title,
    b.isbn
FROM Loans l
JOIN Users u ON l.user_id = u.user_id
JOIN Books b ON l.isbn = b.isbn;
```

### Vista: view_histories_extended
Relaciona historiales con préstamos, usuarios y libros.

```sql
CREATE VIEW view_histories_extended AS
SELECT 
    h.history_id,
    h.date_feedback,
    h.feedback,
    l.loan_date,
    u.fullname AS user_name,
    b.title AS book_title
FROM Histories h
JOIN Loans l ON h.loan_id = l.loan_id
JOIN Users u ON l.user_id = u.user_id
JOIN Books b ON l.isbn = b.isbn;
```

## 11.2. Consultas Relevantes para Administración

### Libros más prestados

```sql
SELECT b.title, COUNT(*) AS total_loans
FROM Loans l
JOIN Books b ON l.isbn = b.isbn
GROUP BY b.title
ORDER BY total_loans DESC;
```

### Usuarios con más préstamos

```sql
SELECT u.fullname, COUNT(*) AS total_loans
FROM Loans l
JOIN Users u ON l.user_id = u.user_id
GROUP BY u.fullname
ORDER BY total_loans DESC;
```

### Préstamos activos (sin devolución)

```sql
SELECT *
FROM Loans
WHERE return_date IS NULL;
```

### Historial completo de un usuario

```sql
SELECT 
    u.fullname,
    b.title,
    l.loan_date,
    l.return_date,
    h.feedback
FROM Users u
JOIN Loans l ON u.user_id = l.user_id
LEFT JOIN Histories h ON l.loan_id = h.loan_id
JOIN Books b ON l.isbn = b.isbn
WHERE u.user_id = ?;
```

## 11.3. Consultas para Auditoría y Control

### Libros sin categoría, autor o editorial (anomalías)

```sql
SELECT isbn, title
FROM Books
WHERE author_id IS NULL
   OR publisher_id IS NULL
   OR category_id IS NULL;
```


### Usuarios con sanciones activas

```sql
SELECT fullname, days_disciplinary
FROM Users
WHERE days_disciplinary > 0;
```

### Préstamos con retraso

```sql
SELECT 
    l.loan_id,
    u.fullname,
    b.title,
    l.loan_date,
    l.return_date
FROM Loans l
JOIN Users u ON l.user_id = u.user_id
JOIN Books b ON l.isbn = b.isbn
WHERE l.return_date < CURDATE();
```

## 11.4. Resumen General

- Se proponen vistas lógicas para facilitar consultas complejas.

- Se documentan consultas clave para administración, auditoría y análisis.

- Las vistas y consultas están alineadas con el modelo físico y las relaciones definidas.

- Estas herramientas permiten una gestión eficiente y transparente del sistema bibliotecario.


# 12. Procedimientos y Triggers

El sistema **biblio_codigojava** no implementa procedimientos almacenados ni triggers en la base de datos MySQL. La lógica de negocio se gestiona íntegramente desde la capa de aplicación (backend), siguiendo las mejores prácticas de arquitectura limpia y separación de responsabilidades.

No obstante, esta sección documenta:

1. La ausencia deliberada de lógica en la base de datos.
2. Los motivos técnicos y arquitectónicos.
3. Propuestas opcionales de procedimientos y triggers que podrían implementarse si el proyecto lo requiriera en el futuro.

---

## 12.1. Ausencia de Procedimientos Almacenados

Actualmente, la base de datos **no define ningún procedimiento almacenado**.

### Motivos
- La lógica de negocio reside en el backend (Java Spring Boot).
- Se evita duplicar lógica entre aplicación y base de datos.
- Se facilita la portabilidad del sistema a otros motores SQL.
- Se mantiene un modelo de datos limpio y sin acoplamiento.

---

## 12.2. Ausencia de Triggers

La base de datos **no implementa triggers** en ninguna tabla.

### Motivos
- Se evita lógica oculta que pueda dificultar depuración.
- Se mantiene trazabilidad completa desde la capa de aplicación.
- Se reduce el riesgo de efectos secundarios no controlados.
- Se favorece un modelo predecible y fácil de mantener.

---

## 12.3. Propuestas Opcionales de Triggers (no implementados)

Aunque no se utilizan, se documentan posibles triggers útiles en escenarios futuros:

### Trigger: Actualización automática de `days_disciplinary`
Podría aplicarse cuando un usuario devuelve un libro con retraso.

```sql
CREATE TRIGGER trg_update_disciplinary
AFTER UPDATE ON Loans
FOR EACH ROW
BEGIN
    IF NEW.return_date > NEW.loan_date THEN
        UPDATE Users
        SET days_disciplinary = days_disciplinary + 1
        WHERE user_id = NEW.user_id;
    END IF;
END;
```

### Trigger: Registro automático de historial

Podría crear un historial vacío al finalizar un préstamo.

```sql
CREATE TRIGGER trg_create_history
AFTER UPDATE ON Loans
FOR EACH ROW
BEGIN
    IF NEW.return_date IS NOT NULL AND OLD.return_date IS NULL THEN
        INSERT INTO Histories (loan_id, date_feedback)
        VALUES (NEW.loan_id, CURDATE());
    END IF;
END;
```

## 12.4. Propuestas Opcionales de Procedimientos (no implementados)

### Procedimiento: Registrar préstamo

```sql
CREATE PROCEDURE sp_register_loan(IN p_user_id INT, IN p_isbn VARCHAR(13))
BEGIN
    INSERT INTO Loans (loan_date, user_id, isbn)
    VALUES (CURDATE(), p_user_id, p_isbn);
END;
``` 

### Procedimiento: Registrar devolución

```sql
CREATE PROCEDURE sp_return_loan(IN p_loan_id INT)
BEGIN
    UPDATE Loans
    SET return_date = CURDATE()
    WHERE loan_id = p_loan_id;
END;
```

## 12.5. Resumen General

- No existen procedimientos ni triggers implementados en el sistema.

- La lógica se gestiona desde la aplicación para mantener claridad y portabilidad.

- Se documentan propuestas opcionales para escenarios futuros.

- La base de datos se mantiene limpia, predecible y fácil de mantener.


