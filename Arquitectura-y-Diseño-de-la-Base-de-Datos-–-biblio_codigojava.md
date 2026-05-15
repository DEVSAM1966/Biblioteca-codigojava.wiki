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

