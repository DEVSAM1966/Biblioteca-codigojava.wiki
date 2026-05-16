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

<img width="582" height="469" alt="diseño-sistema-requerimientos" src="https://github.com/user-attachments/assets/dbebe149-9b9c-4e3d-bd94-6902bb7402a3" />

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


# 3. Requerimientos de Datos

Los requerimientos de datos definen las entidades principales del sistema, sus atributos y las relaciones necesarias para garantizar la integridad de la información.  
Estas entidades se basan en el modelo final implementado en Java + Spring Boot con JPA/Hibernate.

A continuación se describen las entidades clave del sistema.

---

## 3.1. Entidad: Libro

Representa un libro digital disponible en la biblioteca virtual.

**Atributos principales**
- `isbn`: Identificador único internacional.  
  - Si el libro no posee ISBN, el sistema genera un código interno de 13 dígitos.
- `titulo`: Título del libro.
- `autor`: Autor principal.
- `editor`: Nombre del editor.
- `fechaEdicion`: Año o fecha de edición.
- `codigoClasificacion`: Categoría o tema del libro.
- `resumen`: Breve sinopsis.
- `portadaUrl`: Ruta o URL de la imagen de portada.
- `archivoUrl`: Ruta o URL del archivo digital (PDF, EPUB, etc.).
- `disponible`: Indica si el libro está libre o prestado.

---

## 3.2. Entidad: Categoría

Permite clasificar los libros en temas y subtemas.

**Atributos principales**
- `id`: Identificador incremental.
- `tipoTema`: Nombre del tema principal (Novela, Informática, Poesía…).
- `subtema`: Subcategoría (Lenguajes de programación, Cocina, Jardinería…).

---

## 3.3. Entidad: Usuario

Representa a los usuarios registrados en la biblioteca.

**Atributos principales**
- `id`: Identificador incremental.
- `nombre`
- `apellidos`
- `dni`: Documento Nacional de Identidad (único).
- `direccion`
- `telefono`
- `email`
- `password`
- `baja`: Indicador de baja o suspensión.
- `diasPenalizacion`: Días de castigo por incumplimiento de devolución.
- `rol`: Rol del usuario (USER, ADMIN, SUPPORT).

---

## 3.4. Entidad: Préstamo

Registra el préstamo de un libro digital a un usuario.

**Atributos principales**
- `id`: Identificador incremental.
- `usuarioId`: Usuario que realiza el préstamo.
- `libroId`: Libro prestado.
- `fechaPrestamo`
- `diasPrestamo`
- `paginaActual`: Última página leída por el usuario.

---

## 3.5. Entidad: Editor

Información sobre los editores de los libros.

**Atributos principales**
- `id`: Identificador incremental o código ISBN del editor.
- `nombre`
- `domicilio`
- `provincia`
- `pais`
- `codigoPostal`
- `telefono`
- `email`

---

## 3.6. Entidad: Histórico

Registra la actividad de lectura del usuario.

**Atributos principales**
- `id`: Identificador incremental.
- `usuarioId`
- `isbn`
- `fechaPrestamo`
- `comentario`: Opinión del usuario sobre el libro.
- `estado`: Estado del préstamo o lectura.

---

## 3.7. Consideraciones adicionales del modelo de datos

- Todas las entidades están mapeadas con **JPA/Hibernate**.
- Se emplean **DTOs** para salida y **DataHolders** para entrada.
- Se aplican validaciones con **Jakarta Validation** (`@NotNull`, `@Email`, `@Size`, etc.).
- Las relaciones entre entidades siguen el modelo final:
  - Usuario ↔ Préstamo → Relación 1:N
  - Libro ↔ Préstamo → Relación 1:N
  - Libro ↔ Categoría → Relación N:1
- Se garantiza integridad referencial mediante claves foráneas.
- Se emplean índices en campos críticos (ISBN, email, DNI).

# 4. Requerimientos Funcionales

Los requerimientos funcionales describen las capacidades que el sistema debe ofrecer tanto a usuarios finales como al personal de la biblioteca.  
Se basan en el comportamiento real del sistema implementado con Java + Spring Boot (backend) y React SPA (frontend).

---

## 4.1. Gestión y Mantenimiento (Backoffice)

Estas funcionalidades están destinadas al personal autorizado (ADMIN o SUPPORT).

### 4.1.1. Gestión de Libros
- CRUD completo de libros digitales.
- Subida de material didáctico (PDF, EPUB, imágenes).
- Actualización de portada y metadatos.
- Control de disponibilidad del libro.
- Validación de ISBN o generación automática de código interno.
- Asociación del libro a una categoría.

### 4.1.2. Gestión de Usuarios
- Alta, baja y modificación de usuarios.
- Bloqueo y desbloqueo por sanciones o falsedad de datos.
- Modificación de datos personales (email, teléfono, dirección).
- Restablecimiento de contraseña.
- Asignación de roles (USER, ADMIN, SUPPORT).

### 4.1.3. Gestión de Préstamos
- Creación de préstamos digitales.
- Control de disponibilidad (un libro prestado no puede ser prestado a otro usuario).
- Aplicación automática de penalizaciones por retraso.
- Devolución automática al finalizar el plazo.
- Registro de la última página leída.

---

## 4.2. Biblioteca Virtual (Frontend Público y Privado)

### 4.2.1. Página de Inicio (index.html)
- Mostrar logotipo y menú principal.
- Acceso a login y registro.
- Búsqueda de libros por:
  - Título
  - Autor
  - Categoría
- Mostrar libros destacados.

### 4.2.2. Resultados de Búsqueda
- Mostrar resultados en tarjetas con:
  - Título
  - Autor
  - Categoría
  - Portada (miniatura)
  - Disponibilidad
- Permitir filtrado y ordenación por:
  - Título
  - Autor
  - Categoría
  - Disponibilidad

### 4.2.3. Detalle del Libro
- Mostrar portada grande.
- Mostrar metadatos completos:
  - Título, autor, ISBN, año, sinopsis, categoría.
- Indicar disponibilidad.
- Botón de préstamo (si está libre).
- Botón de lectura (si está prestado al usuario actual).

---

## 4.3. Catálogo Personal del Usuario

### 4.3.1. Mis Préstamos
- Listado de libros actualmente prestados.
- Acceso directo al visor de lectura.
- Mostrar progreso (última página leída).

### 4.3.2. Histórico de Lectura
- Listado cronológico de libros leídos.
- Posibilidad de añadir comentarios.
- Visualización del estado del préstamo.

---

## 4.4. Lectura Virtual

### 4.4.1. Visor de Lectura
- Visualización del libro digital.
- Controles:
  - Cambio de página.
  - Ajuste de tamaño de fuente.
  - Marcado de página.
- Guardado automático de la última página leída.
- Reanudación desde el punto exacto.

---

## 4.5. Autenticación y Registro

### 4.5.1. Login
- Acceso mediante:
  - Usuario o email.
  - Contraseña.
- Mensaje ambiguo en caso de error.
- Envío de email de intento fallido.
- Generación de JWT en caso de éxito.

### 4.5.2. Registro de Usuario
- Solicitud de todos los datos necesarios.
- Validación de email y DNI.
- Creación automática del usuario con rol USER.
- Redirección a la pantalla de login tras el alta.

---

## 4.6. Navegación y Diseño

### 4.6.1. Diseño Intuitivo
- Interfaz clara y amigable.
- Navegación consistente en todas las secciones.

### 4.6.2. Navegación Eficiente
- Menú accesible en todo momento.
- Acceso rápido a:
  - Inicio
  - Catálogo
  - Mis préstamos
  - Perfil

### 4.6.3. Búsquedas Avanzadas
- Filtros combinados.
- Ordenación dinámica.

### 4.6.4. Diseño Visual
- Esquema de colores coherente con temática de biblioteca.
- SPA para fluidez.
- Diseño responsive para móviles, tablets y PC.


# 5. Requerimientos de Seguridad

La seguridad es un pilar fundamental del sistema de Biblioteca Virtual.  
El backend implementado en Java + Spring Boot incorpora mecanismos modernos de protección, mientras que el frontend SPA garantiza una interacción segura y controlada.

A continuación se detallan los requerimientos de seguridad que el sistema debe cumplir.

---

## 5.1. Protección de Datos de Usuarios

El sistema debe garantizar la protección de la información personal de los usuarios, cumpliendo con el Reglamento General de Protección de Datos (GDPR).

### Requisitos
- Cifrado de contraseñas mediante algoritmos seguros (BCrypt).
- Almacenamiento seguro de datos sensibles.
- Evaluación de qué datos requieren cifrado adicional (DNI, email, teléfono).
- Prohibición de exponer datos personales en respuestas públicas de la API.
- Uso de DTOs para evitar filtrado accidental de información interna.

---

## 5.2. Acceso Seguro

El acceso al sistema debe realizarse mediante autenticación robusta.

### Requisitos
- Inicio de sesión mediante usuario/email + contraseña.
- Validación de credenciales mediante Spring Security.
- Generación de tokens JWT firmados con clave secreta.
- Prohibición de acceso a endpoints sin token válido.
- Roles y permisos gestionados mediante anotaciones (`@PreAuthorize`, `@Secured`).

---

## 5.3. Gestión Segura de Sesiones

El sistema debe garantizar que cada interacción del usuario sea válida y segura.

### Requisitos
- Validación del token JWT en cada petición.
- Expiración automática del token tras un periodo definido.
- Renovación del token solo mediante login.
- Invalidación del token en caso de baja o bloqueo del usuario.
- Protección contra robo de sesión mediante:
  - Tokens no reutilizables.
  - No almacenamiento de tokens en cookies inseguras.

---

## 5.4. Protección contra Ataques Comunes

El sistema debe implementar medidas contra vulnerabilidades habituales.

### Requisitos
- Protección contra **SQL Injection** mediante JPA/Hibernate.
- Protección contra **XSS** mediante sanitización en el frontend.
- Protección contra **CSRF**:
  - No necesaria en APIs JWT stateless, pero debe estar explícitamente deshabilitada.
- Limitación de intentos de login.
- Registro de intentos fallidos y envío de email al usuario.

---

## 5.5. Privacidad de Datos (GDPR)

El sistema debe cumplir con la normativa europea de protección de datos.

### Requisitos
- Derecho de acceso, rectificación y eliminación de datos.
- Consentimiento explícito para el registro.
- Política de privacidad accesible.
- Eliminación segura de datos en caso de baja.
- Registro de actividad mínima para auditoría.

---

## 5.6. Copias de Seguridad y Recuperación

El sistema debe garantizar la continuidad del servicio.

### Requisitos
- Copias de seguridad periódicas de la base de datos.
- Política de copias:
  - Qué datos se copian.
  - Periodicidad.
  - Tipo de copia (completa, incremental).
- Política de contingencias:
  - Recuperación ante fallos de software.
  - Recuperación ante fallos de hardware.
- Pruebas periódicas de restauración.

---

## 5.7. Derechos de Autor y Licencias

El sistema debe respetar la propiedad intelectual del contenido digital.

### Requisitos
- Control de acceso a libros digitales.
- Prohibición de descarga no autorizada.
- Protección del archivo digital mediante rutas seguras.
- Registro de préstamos para auditoría.
- Cumplimiento de licencias de uso de material digital.

---

## 5.8. Seguridad basada en Tokens JWT

El sistema utiliza **JSON Web Tokens (JWT)** como mecanismo principal de autenticación y autorización.  
Este enfoque permite una arquitectura **stateless**, donde el servidor no mantiene sesiones en memoria.

### Requisitos
- Generación de un token JWT al iniciar sesión correctamente.
- El token debe incluir:
  - Identificador del usuario (subject)
  - Rol del usuario
  - Fecha de emisión
  - Fecha de expiración
- El token debe estar firmado con una clave secreta definida en `application.properties`.
- El cliente debe enviar el token en cada petición mediante el encabezado:

```json
Authorization: Bearer <token>
```

- El backend debe validar:
- Firma del token
- Integridad del contenido
- Expiración
- Coincidencia del issuer
- Si el token es inválido o ha expirado:
- El backend debe devolver un error 401.
- No se debe permitir el acceso a ningún endpoint protegido.
- El token no debe almacenarse en cookies inseguras.
- El token no debe contener información sensible (solo claims mínimos).
- El backend debe extraer el usuario autenticado desde el token en cada petición mediante un filtro de seguridad.

### Objetivo
Garantizar un sistema seguro, escalable y sin estado, evitando vulnerabilidades asociadas a sesiones tradicionales.


# 6. Requerimientos de Interfaz

Los requerimientos de interfaz definen cómo debe interactuar el usuario con el sistema, qué elementos visuales deben mostrarse y cómo debe comportarse la aplicación en términos de usabilidad, accesibilidad y diseño.  
El frontend está desarrollado como una **SPA (Single Page Application)** en React, lo que permite una navegación fluida sin recargas completas de página.

---

## 6.1. Interfaz del Usuario (Frontend)

### 6.1.1. Diseño General
- Interfaz intuitiva, clara y fácil de usar.
- Diseño responsive compatible con:
  - Móviles
  - Tablets
  - Ordenadores
- Esquema de colores coherente con la temática de biblioteca.
- Tipografías legibles y consistentes.
- Componentes reutilizables para mantener coherencia visual.

---

## 6.2. Pantallas Principales

### 6.2.1. Pantalla de Inicio
- Logotipo y menú principal.
- Acceso a:
  - Login
  - Registro
  - Catálogo
- Barra de búsqueda visible y accesible.
- Libros destacados o recientes.

### 6.2.2. Pantalla de Login
- Campos:
  - Usuario o email
  - Contraseña
- Botón de acceso.
- Mensaje ambiguo en caso de error.
- Enlace a registro.

### 6.2.3. Pantalla de Registro
- Formulario completo con validaciones:
  - Nombre, apellidos, DNI, email, teléfono, dirección, contraseña.
- Mensajes de error claros.
- Redirección automática al login tras el registro.

### 6.2.4. Pantalla de Resultados de Búsqueda
- Lista de tarjetas con:
  - Portada (miniatura)
  - Título
  - Autor
  - Categoría
  - Disponibilidad
- Filtros avanzados:
  - Categoría
  - Autor
  - Disponibilidad
- Ordenación:
  - Título
  - Autor
  - Categoría

### 6.2.5. Pantalla de Detalle del Libro
- Portada grande.
- Información completa:
  - Título, autor, ISBN, año, sinopsis.
- Estado del libro:
  - Disponible
  - Prestado
- Botones:
  - Solicitar préstamo
  - Leer (si ya está prestado al usuario)
- Información del editor.

### 6.2.6. Pantalla de Lectura Virtual
- Visor de lectura integrado.
- Controles:
  - Avanzar página
  - Retroceder página
  - Ajustar tamaño de fuente
  - Marcar página
- Guardado automático de progreso.

### 6.2.7. Pantalla de Catálogo Personal
- Listado de libros prestados.
- Acceso directo al visor.
- Progreso de lectura.
- Histórico de lectura con comentarios.

---

## 6.3. Navegación

### 6.3.1. Menú Principal
- Accesible en todas las pantallas.
- Opciones:
  - Inicio
  - Catálogo
  - Mis préstamos
  - Mi perfil
  - Logout

### 6.3.2. Navegación SPA
- Transiciones sin recarga completa.
- Estados gestionados mediante React Hooks o Redux (según implementación final).
- Rutas protegidas para usuarios autenticados.

---

## 6.4. Accesibilidad

### Requisitos
- Contrastes adecuados para lectura.
- Tamaños de fuente ajustables.
- Etiquetas ARIA en elementos interactivos.
- Navegación mediante teclado.
- Mensajes de error claros y visibles.

---

## 6.5. Interfaz para Administradores

### Funcionalidades visuales
- Panel de control con:
  - Gestión de libros
  - Gestión de usuarios
  - Gestión de préstamos
- Formularios claros y validados.
- Tablas con filtros y ordenación.
- Indicadores visuales de estado (activo, bloqueado, prestado, disponible).


# 7. Requerimientos No Funcionales

Los requerimientos no funcionales definen las características de calidad que debe cumplir el sistema, más allá de su funcionalidad.  
Incluyen rendimiento, disponibilidad, escalabilidad, mantenibilidad, usabilidad y otros aspectos clave para garantizar un servicio robusto y eficiente.

---

## 7.1. Rendimiento

El sistema debe ofrecer tiempos de respuesta adecuados y un comportamiento fluido tanto en frontend como en backend.

### Requisitos
- Tiempo de respuesta del backend inferior a 500 ms en operaciones estándar.
- Carga inicial del frontend optimizada mediante:
  - Lazy loading
  - Minificación de recursos
  - Cacheo de assets estáticos
- Consultas a la base de datos optimizadas mediante índices en campos críticos (ISBN, email, DNI).
- Capacidad para manejar múltiples solicitudes concurrentes sin degradación significativa.

---

## 7.2. Escalabilidad

El sistema debe poder crecer en volumen de usuarios, libros y préstamos sin requerir rediseños profundos.

### Requisitos
- Arquitectura preparada para escalado vertical (VPS) y horizontal (Cloud).
- Backend stateless gracias al uso de JWT.
- Separación clara entre frontend, backend y base de datos.
- Posibilidad de migrar a contenedores (Docker) sin cambios estructurales.

---

## 7.3. Disponibilidad

El sistema debe estar disponible para los usuarios la mayor parte del tiempo.

### Requisitos
- Disponibilidad mínima del 99 %.
- Mecanismos de recuperación ante fallos.
- Copias de seguridad periódicas.
- Monitorización del servidor y servicios críticos.

---

## 7.4. Mantenibilidad

El sistema debe ser fácil de mantener, extender y depurar.

### Requisitos
- Código organizado siguiendo patrones MVC y principios SOLID.
- Uso de DTOs y servicios para desacoplar capas.
- Documentación clara de endpoints (OpenAPI/Swagger).
- Comentarios mínimos pero significativos.
- Estructura modular en React con componentes reutilizables.
- Control de versiones mediante Git.

---

## 7.5. Seguridad (Complementaria)

Además de los requerimientos funcionales de seguridad, se establecen requisitos no funcionales adicionales.

### Requisitos
- Uso de HTTPS en producción.
- Claves JWT almacenadas en variables de entorno.
- Políticas de contraseñas seguras.
- Logs de auditoría para accesos y operaciones críticas.
- Protección contra ataques de fuerza bruta.

---

## 7.6. Usabilidad

El sistema debe ser fácil de usar para usuarios de diferentes niveles técnicos.

### Requisitos
- Interfaz intuitiva y consistente.
- Navegación clara y accesible.
- Mensajes de error comprensibles.
- Diseño responsive para dispositivos móviles.
- Accesibilidad AA según WCAG cuando sea posible.

---

## 7.7. Compatibilidad

El sistema debe funcionar correctamente en diferentes entornos.

### Requisitos
- Compatibilidad con navegadores modernos:
  - Chrome
  - Firefox
  - Edge
  - Safari
- Backend compatible con Java 17.
- Base de datos compatible con MySQL 8+.
- API REST interoperable con cualquier cliente HTTP.

---

## 7.8. Fiabilidad

El sistema debe operar de forma estable y consistente.

### Requisitos
- Manejo adecuado de errores y excepciones.
- Validaciones en todas las capas.
- Pruebas unitarias y de integración en backend.
- Pruebas funcionales en frontend.
- Registro de fallos y métricas de rendimiento.


# 8. Requerimientos del Sistema (Hardware y Software)

Esta sección define los requisitos mínimos y recomendados para ejecutar el sistema de Biblioteca Virtual, tanto en entornos de desarrollo como en producción.  
Incluye especificaciones de hardware, software, dependencias y configuraciones necesarias para garantizar un funcionamiento estable y eficiente.

---

## 8.1. Requerimientos de Hardware

### 8.1.1. Servidor Backend (Spring Boot)
**Mínimo**
- CPU: 1 núcleo
- RAM: 2 GB
- Almacenamiento: 10 GB
- Conectividad: 10 Mbps

**Recomendado**
- CPU: 2–4 núcleos
- RAM: 4–8 GB
- Almacenamiento SSD: 20–50 GB
- Conectividad: 100 Mbps

### 8.1.2. Servidor de Base de Datos (MySQL)
**Mínimo**
- CPU: 1 núcleo
- RAM: 2 GB
- Almacenamiento: 10 GB

**Recomendado**
- CPU: 2–4 núcleos
- RAM: 4–8 GB
- Almacenamiento SSD: 20–100 GB
- Copias de seguridad externas

### 8.1.3. Servidor Frontend (React SPA)
- Puede servirse desde:
  - Nginx
  - Apache
  - CDN
  - O el propio backend (no recomendado en producción)
- Requisitos mínimos:
  - CPU: 1 núcleo
  - RAM: 512 MB
  - Almacenamiento: 1–2 GB

---

## 8.2. Requerimientos de Software

### 8.2.1. Backend
- Java 17
- Spring Boot 3.x
- Spring Security
- JWT (jjwt o similar)
- Maven o Gradle
- MySQL Connector
- Lombok (opcional pero recomendado)
- OpenAPI/Swagger

### 8.2.2. Base de Datos
- MySQL 8.x
- Soporte para InnoDB
- Configuración recomendada:
  - `max_connections = 100`
  - `innodb_buffer_pool_size = 1G` (ajustable)
  - `sql_mode` compatible con JPA

### 8.2.3. Frontend
- Node.js 18+
- React 18+
- React Router
- Axios o Fetch API
- Vite o Create React App
- Librerías UI opcionales:
  - Material UI
  - Bootstrap
  - TailwindCSS

---

## 8.3. Requerimientos de Red

### Requisitos
- Puerto abierto para backend: **8080** (o configurado)
- Puerto para frontend: **3000** (desarrollo)
- Puerto MySQL: **3306**
- HTTPS obligatorio en producción
- Firewall configurado para permitir solo:
  - HTTP/HTTPS
  - SSH (si aplica)
  - MySQL solo accesible internamente

---

## 8.4. Requerimientos de Desarrollo

### Herramientas necesarias
- IDE recomendado:
  - IntelliJ IDEA
  - Eclipse
  - VS Code (con extensiones Java)
- Cliente MySQL:
  - MySQL Workbench
  - DBeaver
- Git + GitHub
- Postman o Insomnia para pruebas de API

---

## 8.5. Requerimientos de Producción

### Requisitos
- Sistema operativo:
  - Linux (Ubuntu Server 22.04 recomendado)
  - Windows Server (opcional)
- Servicios:
  - Nginx como reverse proxy
  - Certbot para certificados SSL
- Logs:
  - Rotación automática
  - Almacenamiento externo opcional
- Monitorización:
  - Grafana + Prometheus (opcional)
  - UptimeRobot (externo)

---

## 8.6. Requerimientos de Seguridad del Entorno

### Requisitos
- Variables de entorno para:
  - Clave JWT
  - Credenciales MySQL
- No almacenar secretos en el repositorio
- Actualizaciones periódicas del sistema operativo
- Copias de seguridad automáticas
- Acceso SSH restringido por clave pública


# 9. Casos de Uso

Los casos de uso describen las interacciones principales entre los actores del sistema y la aplicación.  
Permiten entender qué acciones puede realizar cada tipo de usuario y cómo responde el sistema ante dichas acciones.

Los actores principales son:

- **Usuario**: Persona registrada que accede al catálogo, realiza préstamos y lee libros.
- **Administrador**: Gestiona usuarios, libros y préstamos.
- **Sistema**: Backend que valida, procesa y almacena la información.

---

## 9.1. Caso de Uso: Iniciar Sesión

**Actor:** Usuario  
**Objetivo:** Acceder al sistema mediante credenciales válidas.

**Flujo principal**
1. El usuario introduce email/usuario y contraseña.
2. El sistema valida las credenciales.
3. Si son correctas, genera un token JWT.
4. El usuario accede a su área personal.

**Flujo alternativo**
- Credenciales incorrectas → mensaje ambiguo y registro del intento fallido.

---

## 9.2. Caso de Uso: Registrarse

**Actor:** Usuario  
**Objetivo:** Crear una cuenta en el sistema.

**Flujo principal**
1. El usuario completa el formulario de registro.
2. El sistema valida los datos (email, DNI, contraseña…).
3. Se crea el usuario con rol USER.
4. Se redirige al login.

**Flujo alternativo**
- Email o DNI ya existentes → mensaje de error.

---

## 9.3. Caso de Uso: Buscar Libros

**Actor:** Usuario  
**Objetivo:** Localizar libros mediante filtros o búsqueda.

**Flujo principal**
1. El usuario introduce un término o selecciona filtros.
2. El sistema consulta la base de datos.
3. Se muestran los resultados en tarjetas.

---

## 9.4. Caso de Uso: Ver Detalle del Libro

**Actor:** Usuario  
**Objetivo:** Consultar información completa de un libro.

**Flujo principal**
1. El usuario selecciona un libro.
2. El sistema muestra portada, autor, ISBN, sinopsis, categoría y disponibilidad.

---

## 9.5. Caso de Uso: Solicitar Préstamo

**Actor:** Usuario  
**Objetivo:** Obtener acceso temporal a un libro digital.

**Flujo principal**
1. El usuario pulsa “Solicitar préstamo”.
2. El sistema verifica disponibilidad.
3. Si está disponible:
   - Registra el préstamo.
   - Marca el libro como no disponible.
4. El usuario puede comenzar la lectura.

**Flujo alternativo**
- Libro ya prestado → mensaje de no disponibilidad.

---

## 9.6. Caso de Uso: Leer Libro Digital

**Actor:** Usuario  
**Objetivo:** Acceder al visor de lectura.

**Flujo principal**
1. El usuario abre el libro prestado.
2. El visor muestra el contenido.
3. El sistema guarda automáticamente la última página leída.

---

## 9.7. Caso de Uso: Gestionar Libros (ADMIN)

**Actor:** Administrador  
**Objetivo:** Mantener actualizado el catálogo.

**Flujo principal**
1. Crear, editar o eliminar libros.
2. Subir archivos digitales y portadas.
3. Asignar categorías.
4. Actualizar disponibilidad.

---

## 9.8. Caso de Uso: Gestionar Usuarios (ADMIN)

**Actor:** Administrador  
**Objetivo:** Administrar cuentas de usuario.

**Flujo principal**
1. Crear, modificar o eliminar usuarios.
2. Bloquear o desbloquear cuentas.
3. Cambiar roles (USER, SUPPORT, ADMIN).

---

## 9.9. Caso de Uso: Gestionar Préstamos (ADMIN)

**Actor:** Administrador  
**Objetivo:** Controlar el estado de los préstamos.

**Flujo principal**
1. Consultar préstamos activos.
2. Forzar devoluciones si es necesario.
3. Aplicar penalizaciones por retraso.

---

## 9.10. Caso de Uso: Consultar Histórico

**Actor:** Usuario  
**Objetivo:** Revisar libros leídos y comentarios.

**Flujo principal**
1. El usuario accede a “Histórico”.
2. El sistema muestra:
   - Libros leídos
   - Fechas
   - Comentarios
   - Estado del préstamo


# 10. Diagramas de Casos de Uso

Los diagramas de casos de uso permiten visualizar de forma gráfica las interacciones entre los actores del sistema y las funcionalidades principales.  
Estos diagramas complementan la descripción textual de los casos de uso presentada en la sección anterior.

---

## 10.1. Diagrama General de Casos de Uso

Representa la visión global del sistema, mostrando los actores principales y sus interacciones con las funcionalidades clave.
```
Usuario
   |-- Iniciar Sesión
   |-- Registrarse
   |-- Buscar Libros
   |-- Ver Detalle del Libro
   |-- Solicitar Préstamo
   |-- Leer Libro Digital
   |-- Cerrar el préstamo
```
```
Administrador / Soporte
   |-- Gestionar Libros
   |-- Gestionar Usuarios
   |-- Gestionar Préstamos
   |-- Gestionar Autores
   |-- Gestionar Editores
   |-- Gestionar Opiniones
```

El Administrador tiene la capacidad de realizar el borrado físico de un registro de cualquier tabla de la BD.  Soporte no tiene esa capacidad. 


# 11. Diagramas de Actividad

Los diagramas de actividad representan el flujo de acciones dentro de los procesos del sistema.  
Permiten visualizar cómo se comporta el sistema ante diferentes eventos y cómo se encadenan las operaciones internas.

A continuación se presentan los diagramas de actividad de los procesos más relevantes.

---

## 11.1. Diagrama de Actividad: Iniciar Sesión
```
[Introducir credenciales]
        |
   [Validar]
   /        \
Válido     Inválido
  |            |
[Generar JWT] [Error]
  |
[Acceso]
```

---

## 11.2. Diagrama de Actividad: Registrarse
```
[Usuario completa formulario]
               |
        [Validar datos]
        /             \
   Válidos          Inválidos
      |                 |
[Crear usuario]     [Mostrar errores]
      |
[Asignar rol USER]
      |
[Redirigir al login]
```

---

## 11.3. Diagrama de Actividad: Solicitar Préstamo
```
[Solicitar préstamo]
        |
[Verificar disponibilidad]
   /              \
Disponible     No disponible
    |                |
[Registrar]      [Error]
    |
[Permitir lectura]
```

---

## 11.4. Diagrama de Actividad: Leer Libro Digital
```
[Usuario abre libro]
          |
 [Verificar préstamo]
      /           \
  Válido        No válido
     |             |
[Cargar visor]   [Denegar acceso]
     |
[Mostrar contenido]
     |
[Guardar progreso]
```

---

## 11.5. Diagrama de Actividad: Gestión de Libros (SUPPORT / ADMIN)
```
[Admin selecciona acción]
          |
      {Acción}
   /      |       \
Crear   Editar   Eliminar
  |        |         |
[Formulario] [Formulario] [Confirmación]
  |        |         |
[Guardar libro]   [Eliminar libro]
```

SUPPORT no puede eliminar físicamente un registro de cualquier tabla.


# 12. Diagramas de Secuencia

Los diagramas de secuencia representan la interacción entre los distintos componentes del sistema a lo largo del tiempo.  
Permiten visualizar cómo se comunican el usuario, el frontend, el backend y la base de datos durante la ejecución de un proceso.

A continuación se presentan los diagramas de secuencia de los procesos más relevantes.

---

## 12.1. Diagrama de Secuencia: Iniciar Sesión
```mermaid
sequenceDiagram
    actor U as Usuario
    participant F as Frontend
    participant B as Backend
    participant DB as Base de Datos

    U->>F: Introduce credenciales
    F->>B: POST /login
    B->>DB: Validar usuario
    DB-->>B: Usuario válido
    B-->>F: Token JWT
    F-->>U: Acceso concedido
```

---

## 12.2. Diagrama de Secuencia: Solicitar Préstamo
```mermaid
sequenceDiagram
    actor U as Usuario
    participant F as Frontend
    participant B as Backend
    participant DB as Base de Datos

    U->>F: Solicitar préstamo
    F->>B: POST /prestamos
    B->>DB: Verificar disponibilidad
    DB-->>B: Disponible
    B->>DB: Registrar préstamo
    DB-->>B: Confirmación
    B-->>F: Préstamo aprobado
    F-->>U: Acceso al libro
```

---

## 12.3. Diagrama de Secuencia: Leer Libro Digital
```mermaid
sequenceDiagram
    actor U as Usuario
    participant F as Frontend
    participant B as Backend
    participant FS as File Server

    U->>F: Abrir libro
    F->>B: GET /lectura/{id}
    B->>B: Validar préstamo
    B->>FS: Solicitar archivo PDF
    FS-->>B: PDF
    B-->>F: Archivo autorizado
    F-->>U: Mostrar visor
```


# 13. Modelo de Datos (ERD)

El modelo entidad–relación (ERD) define la estructura lógica de la base de datos del sistema de Biblioteca Virtual.  
Incluye las entidades principales, sus atributos y las relaciones entre ellas.

Este modelo está diseñado para ser compatible con MySQL 8 y con JPA/Hibernate en Spring Boot.

---

## 13.1. Entidades Principales

- **Usuario**
- **Libro**
- **Autor**
- **Categoría**
- **Préstamo**
- **Editorial**
- **Histórico de Lectura** (opcional según implementación)
- **Archivo Digital** (PDF asociado al libro)

---

## 13.2. Diagrama ERD (Mermaid)
```mermaid
erDiagram

    USUARIO {
        int id
        string nombre
        string apellidos
        string dni
        string email
        string telefono
        string direccion
        string password
        string rol
    }

    LIBRO {
        int id
        string titulo
        string isbn
        int anio
        string sinopsis
        boolean disponible
    }

    AUTOR {
        int id
        string nombre
        string apellidos
    }

    CATEGORIA {
        int id
        string nombre
    }

    EDITORIAL {
        int id
        string nombre
    }

    PRESTAMO {
        int id
        date fecha_inicio
        date fecha_fin
        boolean activo
    }

    ARCHIVO {
        int id
        string ruta
        string tipo
    }

    USUARIO ||--o{ PRESTAMO : realiza
    LIBRO ||--o{ PRESTAMO : pertenece
    LIBRO ||--o{ ARCHIVO : contiene
    LIBRO }o--o{ AUTOR : escrito_por
    LIBRO }o--o{ CATEGORIA : clasificado_en
    LIBRO }o--|| EDITORIAL : publicado_por
```

---

## 13.4. Consideraciones del Modelo

- Las contraseñas se almacenan cifradas con BCrypt.

- Las relaciones N:N se gestionan mediante tablas intermedias generadas por JPA.

- Los préstamos incluyen:

   - Fecha de inicio

   - Fecha de fin


# 14. Arquitectura del Sistema

La arquitectura del sistema define cómo se organizan los componentes principales de la Biblioteca Virtual, cómo se comunican entre sí y cómo se distribuyen las responsabilidades.  
El objetivo es garantizar un sistema modular, escalable, mantenible y seguro.

La arquitectura se basa en tres capas principales:

- **Frontend (React SPA)**
- **Backend (Spring Boot + JWT)**
- **Base de Datos (MySQL)**

Además, se incluyen servicios complementarios como almacenamiento de archivos, servidor web y mecanismos de seguridad.

---

## 14.1. Arquitectura General (Vista en Capas)
```
+------------------------------------------------------+
|                      FRONTEND                        |
|                React SPA (Vite/CRA)                  |
|  - Gestión de vistas                                 |
|  - Navegación SPA                                    |
|  - Consumo de API REST                               |
|  - Manejo de sesión con JWT                          |
+------------------------------------------------------+

⇅  Comunicación vía HTTPS (JSON)

+------------------------------------------------------+
|                      BACKEND                         |
|                Spring Boot 3 + Java 17               |
|  - Controladores REST                                |
|  - Servicios y lógica de negocio                     |
|  - Seguridad (Spring Security + JWT)                 |
|  - Validación (DTOs)                                 |
|  - Gestión de préstamos                              |
|  - Gestión de usuarios                               |
|  - Gestión de libros                                 |
+------------------------------------------------------+

⇅  Acceso mediante JPA/Hibernate

+------------------------------------------------------+
|                    BASE DE DATOS                     |
|                        MySQL 8                       |
|  - Tablas normalizadas                               |
|  - Relaciones N:N, 1:N, 1:1                          |
|  - Índices en campos críticos                        |
+------------------------------------------------------+
```

---

## 14.2. Arquitectura Lógica del Backend (MVC + Servicios)

El backend sigue una estructura **MVC extendida**, típica de Spring Boot:

```
Controller  →  Service  →  Repository  →  Database
```


### Componentes

- **Controladores (Controllers)**  
  Exponen los endpoints REST.

- **Servicios (Services)**  
  Contienen la lógica de negocio.

- **Repositorios (Repositories)**  
  Gestionan el acceso a la base de datos mediante JPA.

- **DTOs**  
  Aíslan el modelo interno del modelo expuesto al cliente.

- **Entidades (Entities)**  
  Representan las tablas de la base de datos.

---

## 14.3. Arquitectura de Seguridad

El sistema utiliza **JWT** para autenticación y autorización.

### Flujo de seguridad

```
[Login] → [Validación] → [Generación JWT] → [Cliente almacena token]
```

Cada petición:
```
[Cliente envía Authorization: Bearer <token>]
→ [Filtro JWT valida]
→ [Spring Security autoriza]
→ [Controlador procesa]
```

### Roles

- **USER**: Acceso básico  
- **SUPPORT**: Gestión parcial  
- **ADMIN**: Control total  

---

## 14.4. Arquitectura del Frontend (React SPA)

El frontend está organizado en:

- **Páginas (Pages)**
- **Componentes reutilizables**
- **Servicios API (axios/fetch)**
- **Contextos o Redux (si aplica)**
- **Rutas protegidas**

### Flujo típico

```
Usuario → SPA → Llama API → Recibe JSON → Renderiza vista
```

---

## 14.5. Arquitectura de Almacenamiento de Archivos

Los libros digitales (PDF) y portadas (jpeg) se almacenan como **archivos físicos**, no como BLOBs.

```
/uploads/cover/<isbn>-<nombre-libro>.jpeg

/uploads/file/<isbn>-<nombre-libro>.pdf
```

La base de datos solo guarda:

- Ruta del archivo  
- Tipo MIME  

---

## 14.6. Arquitectura de Despliegue

### Entorno recomendado
```
+------------------------+
|      NGINX (SSL)       |
|  Reverse Proxy + SPA   |
+------------------------+
            |
            v
+------------------------+
|   Spring Boot (JAR)    |
|   Puerto 8080          |
+------------------------+
            |
            v
+------------------------+
|       MySQL 8          |
+------------------------+
```


### Alternativas

- Docker  
- VPS  
- AWS / Oracle Cloud / Azure Microsoft

---

## 14.7. Objetivos de la Arquitectura

- Escalabilidad horizontal y vertical  
- Seguridad robusta  
- Mantenibilidad a largo plazo  
- Separación clara de responsabilidades  
- Compatibilidad con CI/CD  


# 15. Arquitectura Física (Infraestructura y Despliegue)

La arquitectura física define la disposición real de los componentes del sistema en el entorno de ejecución.  
Incluye servidores, conexiones, puertos, protocolos y servicios auxiliares necesarios para el funcionamiento estable y seguro de la Biblioteca Virtual.

---

## 15.1. Componentes Principales

- **Servidor Web (Nginx/Apache)**  
  - Aloja el frontend React SPA.  
  - Actúa como reverse proxy hacia el backend.  
  - Gestiona certificados SSL (HTTPS).  

- **Servidor de Aplicaciones (Spring Boot)**  
  - Ejecuta el backend Java.  
  - Expone la API REST en el puerto 8080.  
  - Gestiona autenticación y lógica de negocio.  

- **Servidor de Base de Datos (MySQL)**  
  - Almacena usuarios, libros, préstamos y categorías.  
  - Solo accesible internamente desde el backend.  

- **Servidor de Archivos (Storage)**  
  - Guarda los PDFs y portadas de los libros.  
  - Accesible mediante rutas seguras.  

---

## 15.2. Diagrama Físico (ASCII)

```
+------------------------------------------------------------+
|                        CLIENTE                             |
|                 Navegador Web / Móvil                      |
|  - Accede vía HTTPS                                        |
|  - Consume API REST                                        |
+------------------------------------------------------------+
                           |
                           v
+------------------------------------------------------------+
|                     SERVIDOR WEB                           |
|                        NGINX                               |
|  - Aloja React SPA                                         |
|  - Reverse Proxy → Backend                                 |
|  - Certificados SSL (Let's Encrypt)                        |
+------------------------------------------------------------+
                           |
                           v
+------------------------------------------------------------+
|                 SERVIDOR DE APLICACIONES                   |
|                    Spring Boot (Java 17)                   |
|  - API REST (Puerto 8080)                                  |
|  - Seguridad JWT                                           |
|  - Lógica de negocio                                       |
|  - Acceso a MySQL                                          |
+------------------------------------------------------------+
                           |
                           v
+------------------------------------------------------------+
|                 SERVIDOR DE BASE DE DATOS                  |
|                         MySQL 8                            |
|  - Tablas normalizadas                                     |
|  - Relaciones N:N, 1:N, 1:1                                |
|  - Acceso restringido (solo backend)                       |
+------------------------------------------------------------+
                           |
                           v
+------------------------------------------------------------+
|                 SERVIDOR DE ARCHIVOS                       |
|                      /storage/books/                       |
|  - PDFs y portadas                                         |
|  - Acceso controlado                                       |
+------------------------------------------------------------+
```

---

## 15.3. Puertos y Protocolos

| Servicio | Puerto | Protocolo | Descripción |
|-----------|---------|------------|--------------|
| Frontend (Nginx) | 443 | HTTPS | Acceso seguro al sitio |
| Backend (Spring Boot) | 8080 | HTTP/HTTPS | API REST |
| Base de Datos (MySQL) | 3306 | TCP | Conexión interna |
| SSH (Administración) | 22 | TCP | Acceso remoto seguro |

---

## 15.4. Seguridad y Aislamiento

- Cada servidor debe ejecutarse en contenedores o máquinas separadas.  
- Comunicación interna mediante red privada.  
- Firewall configurado para permitir solo puertos necesarios.  
- Copias de seguridad automáticas del servidor MySQL y del almacenamiento.  
- Monitoreo con herramientas como **Grafana**, **Prometheus** o **UptimeRobot**.

---

## 15.5. Escenarios de Despliegue

### Opción A: VPS (Despliegue clásico)
- Nginx + Spring Boot + MySQL en una misma máquina.
- Ideal para proyectos medianos.

### Opción B: Docker Compose
- Contenedores independientes para cada servicio.
- Facilita mantenimiento y escalabilidad.

### Opción C: Cloud (AWS / Oracle)
- Servicios distribuidos:
  - EC2 → Backend
  - RDS → Base de datos
  - S3 → Archivos
  - CloudFront → Frontend

---

## 15.6. Objetivos de la Arquitectura Física

- Asegurar disponibilidad y rendimiento.  
- Facilitar mantenimiento y actualizaciones.  
- Garantizar seguridad y aislamiento de datos.  
- Permitir escalabilidad futura sin rediseño.  


# 16. Diagrama de Despliegue (Deployment Diagram)

El diagrama de despliegue representa cómo se distribuyen físicamente los componentes del sistema en los distintos nodos de infraestructura.  
Permite visualizar servidores, contenedores, conexiones, protocolos y responsabilidades de cada elemento.

Este diagrama es clave para entender cómo se ejecuta la Biblioteca Virtual en un entorno real.

---

## 16.1. Componentes del Despliegue

- **Cliente (Navegador Web / Móvil)**  
  Ejecuta la interfaz React SPA.

- **Servidor Web (Nginx)**  
  - Sirve el frontend.  
  - Actúa como reverse proxy hacia el backend.  
  - Gestiona HTTPS.

- **Servidor de Aplicaciones (Spring Boot)**  
  - Expone la API REST.  
  - Gestiona autenticación JWT.  
  - Ejecuta la lógica de negocio.

- **Servidor de Base de Datos (MySQL)**  
  - Almacena datos persistentes.  
  - Solo accesible desde el backend.

- **Servidor de Archivos (Storage)**  
  - Guarda PDFs y portadas.  
  - Acceso controlado.

---

## 16.2. Diagrama de Despliegue

<img width="405" height="389" alt="Diseño-componentes" src="https://github.com/user-attachments/assets/50b75a34-fd6b-492f-bb0b-aaa68734069f" />

---

## 16.3. Consideraciones del Despliegue

- El backend y MySQL deben comunicarse por red privada, nunca expuestos a internet.

- Nginx es el único punto público accesible.

- El almacenamiento de archivos debe estar protegido por permisos estrictos.

- El backend valida JWT antes de permitir acceso a PDFs.

- Ideal para entornos:

   - VPS

   - Docker Compose

   - AWS / Oracle Cloud / Azure Microsoft


# 17. Modelo de Componentes

El modelo de componentes describe cómo se organiza internamente el sistema en módulos lógicos y cómo interactúan entre sí.  
Cada componente representa una parte funcional del sistema, encapsulando responsabilidades y facilitando la mantenibilidad.

Este modelo se basa en la arquitectura típica de Spring Boot + React, con separación clara entre frontend, backend y servicios externos.

---

## 17.1. Componentes Principales

### Frontend (React SPA)
- Componente de Autenticación
- Componente de Gestión de Libros
- Componente de Gestión de Usuarios
- Componente de Préstamos
- Componente de Lectura Digital
- Servicio API (axios)

### Backend (Spring Boot)
- Controladores REST
- Servicios (Business Logic)
- Repositorios (JPA)
- Seguridad (JWT + filtros)
- DTOs
- Entidades
- Mappers

### Infraestructura
- MySQL
- Servidor de Archivos
- Nginx (Reverse Proxy)

---

## 17.2. Diagrama de Componentes

<img width="714" height="491" alt="Diseño-despliegue" src="https://github.com/user-attachments/assets/04891299-13a6-4cfd-9b5f-a4420da4f233" />


## 17.3. Consideraciones del Modelo de Componentes

- Cada componente del frontend consume la API mediante un servicio centralizado.

- El backend mantiene una separación estricta entre:

     - Controladores

     - Servicios

     - Repositorios

     - Seguridad

     - DTOs / Dataholders

     - Entidades

- Los componentes de infraestructura están aislados y solo accesibles por el backend.

- El lector digital se comunica únicamente con el backend, nunca directamente con el storage.

- Nginx actúa como punto de entrada único al sistema.


# 19. Modelo de Clases

El modelo de clases representa la estructura interna del sistema a nivel de objetos.  
Define atributos, métodos y relaciones entre las clases principales del dominio de la Biblioteca Virtual.

Este modelo está alineado con la implementación en Spring Boot y con el modelo de datos definido en la Sección 13.

---

## 19.1. Clases Principales del Dominio

- **Usuario**
- **Libro**
- **Autor**
- **Categoría**
- **Editorial**
- **Préstamo**
- **ArchivoDigital**

Cada una de estas clases se corresponde con una entidad JPA.

---

## 19.2. Diagrama de Clases

```mermaid
classDiagram

class Usuario {
    +int id
    +String nombre
    +String apellidos
    +String dni
    +String email
    +String telefono
    +String direccion
    +String password
    +String rol
}

class Libro {
    +int id
    +String titulo
    +String isbn
    +int anio
    +String sinopsis
    +boolean disponible
}

class Autor {
    +int id
    +String nombre
    +String apellidos
}

class Categoria {
    +int id
    +String nombre
}

class Editorial {
    +int id
    +String nombre
}

class Prestamo {
    +int id
    +Date fechaInicio
    +Date fechaFin
    +boolean activo
}

class ArchivoDigital {
    +int id
    +String ruta
    +String tipo
}

Usuario "1" --> "0..*" Prestamo
Libro "1" --> "0..*" Prestamo
Libro "1" --> "0..*" ArchivoDigital
Libro "0..*" --> "0..*" Autor
Libro "0..*" --> "0..*" Categoria
Libro "1" --> "0..*" Editorial
```

## 19.3. Consideraciones del Modelo de Clases

- Las relaciones **N:N** se gestionan mediante tablas intermedias generadas por JPA.

- Las contraseñas se almacenan cifradas con **BCrypt**.

- ``ArchivoDigital`` no almacena el PDF, solo la ruta segura.

- ``Libro.disponible`` se actualiza automáticamente según los préstamos activos.

- ``Prestamo`` controla fechas y estado para permitir o denegar lectura digital.


# 20. Modelo de Estados

El modelo de estados describe cómo cambia un objeto del sistema a lo largo del tiempo en función de eventos o acciones del usuario.  
En la Biblioteca Virtual, los elementos con comportamiento dinámico más relevante son:

- El **Préstamo**
- El **Libro**
- El **Usuario** (en términos de sesión)
- El **Archivo Digital** (acceso permitido o denegado)

A continuación se presentan los diagramas de estados más importantes.

---

## 20.1. Estado del Préstamo

El préstamo es el elemento con más transiciones.  
Sus estados dependen de la disponibilidad del libro y del tiempo.

### Diagrama de Estados 

```mermaid
stateDiagram-v2
    [*] --> Solicitado
    Solicitado --> Activo : Aprobado
    Activo --> Expirado : Fecha fin alcanzada
    Activo --> Devuelto : Usuario devuelve
    Expirado --> Cerrado
    Devuelto --> Cerrado
```

---

## 20.2. Estado del Libro

El libro cambia de estado según su disponibilidad y los préstamos asociados.

### Diagrama de Estados
```mermaid
stateDiagram-v2
    Disponible --> Prestado : Préstamo activo
    Prestado --> Disponible : Préstamo devuelto
    Prestado --> Disponible : Préstamo expirado
```

---

## 20.3. Estado de la Sesión del Usuario

Representa el ciclo de autenticación.

### Diagrama de Estados
```mermaid
stateDiagram-v2
    [*] --> NoAutenticado
    NoAutenticado --> Autenticado : Login correcto
    Autenticado --> NoAutenticado : Logout
    Autenticado --> NoAutenticado : Token expirado
```

---

## 20.4. Estado del Archivo Digital (Acceso)

El archivo digital no cambia físicamente, pero su acceso sí depende del préstamo.

### Diagrama de Estados
```mermaid
stateDiagram-v2
    Denegado --> Permitido : Préstamo activo
    Permitido --> Denegado : Préstamo expirado
    Permitido --> Denegado : Préstamo devuelto
```

---

## 20.5. Consideraciones del Modelo de Estados

- El préstamo es el único elemento con un ciclo completo de vida.

- El libro solo alterna entre Disponible y Prestado.

- La sesión depende exclusivamente del token JWT.

- El acceso al archivo digital está siempre condicionado por el estado del préstamo.


# 21. Reglas de Negocio

Las reglas de negocio definen el comportamiento obligatorio del sistema, independientemente de la interfaz o la tecnología utilizada.  
Son condiciones lógicas que deben cumplirse siempre para garantizar coherencia, seguridad y funcionamiento correcto.

A continuación se detallan las reglas de negocio principales de la Biblioteca Virtual.

---

## 21.1. Reglas sobre Usuarios

- Un usuario debe registrarse con un **email único**.  
- El DNI no puede repetirse entre usuarios.  
- Las contraseñas deben almacenarse **cifradas** (BCrypt).  
- Un usuario solo puede acceder a funcionalidades según su **rol**:
  - USER → Acceso básico  
  - SUPPORT → Gestión parcial  
  - ADMIN → Gestión total  

---

## 21.2. Reglas sobre Libros

- Un libro solo puede estar en dos estados:
  - **Disponible**
  - **Prestado**
- Un libro no puede prestarse si su estado es *Prestado*.  
- Un libro puede tener múltiples autores y categorías.  
- Cada libro debe tener un ISBN único.  
- El archivo digital asociado debe existir en el storage antes de habilitar la lectura.

---

## 21.3. Reglas sobre Préstamos

- Un usuario solo puede solicitar un préstamo si el libro está **Disponible**.  
- Un préstamo tiene:
  - Fecha de inicio  
  - Fecha de fin  
  - Estado: Solicitado → Activo → Devuelto/Expirado → Cerrado  
- Un usuario no puede tener **dos préstamos activos del mismo libro**.  
- Al activarse un préstamo:
  - El libro pasa a estado **Prestado**.  
- Al finalizar o expirar:
  - El libro vuelve a **Disponible**.  

---

## 21.4. Reglas sobre Lectura Digital

- Solo se permite la lectura si:
  - El préstamo está **Activo**  
  - El token JWT es válido  
- El archivo digital nunca se entrega directamente:
  - Siempre pasa por el backend  
  - Se valida el préstamo antes de servir el PDF  
- El progreso de lectura se guarda periódicamente.

---

## 21.5. Reglas sobre Seguridad

- Toda petición a endpoints protegidos requiere:
  - Header `Authorization: Bearer <token>`  
- Los tokens expirados invalidan la sesión automáticamente.  
- Los roles no pueden modificarse a sí mismos (SUPPORT no puede subirse a ADMIN).  
- Los ADMIN pueden gestionar usuarios, libros y préstamos.  

---

## 21.6. Reglas sobre Integridad de Datos

- No se permite eliminar un autor, categoría o editorial si está asociado a libros.  
- No se permite eliminar un libro si tiene préstamos activos.  
- Los préstamos no pueden modificarse una vez cerrados.  
- Los archivos digitales deben tener una ruta válida y accesible.

---

## 21.7. Reglas sobre Auditoría

- Toda acción crítica debe registrarse:
  - Creación de usuarios  
  - Modificación de roles  
  - Creación/edición/eliminación de libros  
  - Activación y cierre de préstamos  
- Los logs deben incluir:
  - Usuario que realizó la acción  
  - Fecha y hora  
  - Acción realizada  


# 22. Reglas de Validación

Las reglas de validación garantizan que los datos ingresados por los usuarios cumplan con los requisitos mínimos de calidad, formato y coherencia antes de ser procesados por el sistema.

Estas validaciones se aplican tanto en el **frontend (React)** como en el **backend (Spring Boot)**, siendo el backend la autoridad final.

---

## 22.1. Validación de Usuarios

- El nombre y apellidos no pueden estar vacíos.  
- El email debe tener un formato válido (`usuario@dominio.com`).  
- El email debe ser **único** en la base de datos.  
- El DNI debe tener un formato válido y ser único.  
- La contraseña debe cumplir:
  - Mínimo 8 caracteres  
  - Al menos una mayúscula  
  - Al menos una minúscula  
  - Al menos un número  
- El rol debe ser uno de:
  - USER  
  - SUPPORT  
  - ADMIN  

---

## 22.2. Validación de Libros

- El título no puede estar vacío.  
- El ISBN debe tener formato válido (10 o 13 dígitos).  
- El ISBN debe ser único.  
- El año debe ser un número válido (entre 1500 y el año actual).  
- La sinopsis no puede superar los 2000 caracteres.  
- Debe existir al menos:
  - Un autor  
  - Una categoría  
  - Una editorial  

---

## 22.3. Validación de Préstamos

- El libro debe estar **Disponible**.  
- El usuario no puede tener un préstamo activo del mismo libro.  
- La fecha de inicio debe ser la fecha actual o posterior.  
- La fecha de fin debe ser posterior a la fecha de inicio.  
- El préstamo no puede modificarse una vez esté en estado:
  - Devuelto  
  - Expirado  
  - Cerrado  

---

## 22.4. Validación de Archivos Digitales

- La ruta del archivo debe existir en el servidor.  
- El tipo MIME debe ser válido (`application/pdf`).  
- El archivo no puede superar el tamaño máximo permitido (configurable).  
- El archivo debe estar asociado a un libro existente.  

---

## 22.5. Validación de Categorías, Autores y Editoriales

- El nombre no puede estar vacío.  
- El nombre debe ser único dentro de su tabla.  
- No pueden eliminarse si están asociados a libros.  

---

## 22.6. Validación en el Frontend

El frontend realiza validaciones rápidas para mejorar la experiencia del usuario:

- Campos obligatorios  
- Formatos básicos (email, ISBN, DNI)  
- Longitud mínima/máxima  
- Mensajes de error inmediatos  

👉 Pero **todas las validaciones críticas se revalidan en el backend**.

---

## 22.7. Validación en el Backend

El backend utiliza:

- Anotaciones de Spring Validation (`@NotNull`, `@Email`, `@Size`, etc.)  
- Validaciones personalizadas para:
  - ISBN  
  - DNI  
  - Unicidad  
  - Estados del préstamo  
- Excepciones controladas (`@ControllerAdvice`) para devolver errores claros al frontend.  


