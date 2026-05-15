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


