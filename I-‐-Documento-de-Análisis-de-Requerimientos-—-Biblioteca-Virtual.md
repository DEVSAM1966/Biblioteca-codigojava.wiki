# 1. Introducción

El presente documento recoge el **Análisis de Requerimientos** del sistema de Biblioteca Virtual desarrollado por el equipo de CODE-CAFE. Su objetivo es definir, con claridad y lenguaje orientado al cliente, las funcionalidades, restricciones, necesidades técnicas y expectativas del software final.

Este análisis se basa en:
- La documentación inicial proporcionada al inicio del proyecto.
- Las decisiones arquitectónicas tomadas durante el desarrollo real.
- El resultado final del sistema implementado (backend + frontend + base de datos).
- Las buenas prácticas de ingeniería de software y gestión de proyectos.

El propósito de este documento es servir como:
- **Guía contractual** entre cliente y equipo de desarrollo.
- **Referencia técnica** para desarrolladores actuales y futuros.
- **Base documental** para auditorías, ampliaciones y mantenimiento.
- **Marco de validación** para comprobar que el sistema cumple los objetivos planteados.

El sistema desarrollado permite gestionar de forma centralizada y eficiente una biblioteca virtual, ofreciendo funcionalidades tanto para usuarios finales como para administradores y personal bibliotecario.


# 2. Descripción General del Sistema

El sistema de Biblioteca Virtual desarrollado por CODE-CAFE es una plataforma web completa que permite la gestión integral de libros digitales, usuarios, préstamos y lectura online. Su diseño combina una arquitectura moderna, tecnologías consolidadas y una experiencia de usuario optimizada para cualquier dispositivo.

El sistema se compone de dos grandes bloques:

---

## 2.1. Backend (Lógica del Negocio)

El backend implementa toda la lógica de negocio de la biblioteca, garantizando integridad, seguridad, escalabilidad y rendimiento.  
Tras la fase de análisis y pruebas iniciales, se decidió utilizar **Java + Spring Boot**, por su madurez, robustez y ecosistema empresarial.

### Tecnologías empleadas
- **Java 17** como lenguaje principal.
- **Spring Boot 3.x** como framework backend.
- **Spring Web** para la construcción de la API REST.
- **Spring Data JPA + Hibernate** para la persistencia de datos.
- **MySQL** como motor de base de datos.
- **Spring Security + JWT** para autenticación y autorización.
- **Arquitectura monolítica modular**, organizada en capas:
  - Controller
  - Service
  - Repository
  - **DataHolders** (objetos de entrada para peticiones del cliente)
  - **DTOs** (objetos de salida enviados al cliente)
  - Mappers (MapStruct)
  - Entities

### Funcionalidades principales del backend
- CRUD completo de libros digitales.
- Gestión de usuarios, roles y autenticación.
- Gestión de préstamos y penalizaciones.
- Control de disponibilidad de libros virtuales.
- Registro de histórico de lectura.
- Validación de sesión mediante JWT en cada petición.
- API REST estable, documentada y versionada.

### Ventajas de Spring Boot para este proyecto
- Alta seguridad integrada.
- Escalabilidad vertical inmediata.
- Integración nativa con MySQL.
- Ecosistema maduro para proyectos empresariales.
- Mantenibilidad a largo plazo.

---

## 2.2. Frontend (Interfaz de Usuario)

El frontend es la capa visible para usuarios y personal bibliotecario.  
Las decisiones finales del proyecto fueron:

### Tecnologías empleadas
- **React 19.1.0** como framework principal.
- **SPA (Single Page Application)** para una experiencia fluida y sin recargas.
- **Diseño responsive** compatible con móviles, tablets y ordenadores.
- **Fetch/Axios** para comunicación asíncrona con el backend Spring Boot.

### Funcionalidades principales del frontend
- Búsqueda avanzada de libros.
- Visualización de resultados en tarjetas.
- Lectura online con visor integrado.
- Gestión del perfil del usuario.
- Registro y autenticación.
- Catálogo personal de préstamos e histórico.
- Panel de administración para personal autorizado.

---

## 2.3. Arquitectura General del Sistema

El sistema sigue una arquitectura web moderna, con separación clara entre frontend y backend:

┌──────────────────────────────┐
│  Cliente SPA (React)         │
└──────────────┬───────────────┘
│
▼
┌──────────────────────────────┐
│  API REST (Spring Boot + Java 17) │
└──────────────┬───────────────┘
│
▼
┌──────────────────────────────┐
│  Base de Datos (MySQL)       │
└──────────────────────────────┘


### Características clave
- Comunicación mediante JSON.
- Separación estricta entre presentación, lógica y datos.
- Seguridad aplicada en cada capa (JWT + filtros).
- Escalabilidad vertical y posibilidad futura de despliegue en Cloud.
- Preparado para despliegue en VPS, Docker o servicios cloud.

---

## 2.4. Objetivos Principales del Sistema

El sistema final cumple los siguientes objetivos:

- Gestión completa de la biblioteca digital.
- Lectura online con guardado automático de progreso.
- Control de disponibilidad de libros virtuales.
- Registro y autenticación segura de usuarios.
- Experiencia de usuario rápida, intuitiva y accesible.
- Mantenimiento sencillo y ampliable.
- Seguridad robusta basada en estándares empresariales.

---

## 2.5. Diferencias respecto al documento inicial

Durante el desarrollo se tomaron decisiones que optimizaron el proyecto:

- Se eliminó el concepto de múltiples autores por libro → se usa **un autor principal**.
- Se simplificó la estructura de préstamos → un préstamo por usuario y libro.
- Se ajustaron los atributos de usuarios y libros para alinearlos con la BD final.
- Se reforzó la seguridad con JWT y validación continua de sesión.
- Se adoptó un visor de lectura más simple y eficiente.
- Se descartó la lectura offline → solo lectura online.
- Se reorganizó la arquitectura en capas siguiendo estándares Spring.
- Se introdujo la separación **DataHolder (entrada)** y **DTO (salida)** para mejorar claridad, seguridad y mantenibilidad.

Estas decisiones se tomaron para garantizar:
- Mayor robustez.
- Mejor rendimiento.
- Menor complejidad.
- Mayor mantenibilidad.
- Alineación con estándares empresariales.


