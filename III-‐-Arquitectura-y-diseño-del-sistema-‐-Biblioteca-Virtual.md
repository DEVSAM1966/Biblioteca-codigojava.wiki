# 1. Introducción a la Arquitectura y Diseño del Sistema

Esta sección del documento presenta la **Arquitectura y el Diseño Técnico** del sistema de Biblioteca Virtual desarrollado por el equipo de CODE-CAFE.  
Mientras que los capítulos iniciales se centraron en el **Análisis de Requerimientos** —definiendo qué debe hacer el sistema—, a partir de este punto se describe **cómo está construido**, cómo se organiza internamente y cómo se despliega en un entorno real.

El objetivo de esta parte del documento es proporcionar una visión completa, rigurosa y estructurada de los elementos técnicos que conforman la solución final, incluyendo:

- La arquitectura lógica y física del sistema.  
- Los modelos estructurales (clases, componentes, paquetes).  
- Los modelos dinámicos (secuencias, estados, actividades).  
- El diseño de la base de datos y sus relaciones.  
- Los mecanismos de seguridad, validación y control de acceso.  
- Las estrategias de despliegue, logs, auditoría y mantenimiento.

Este apartado se basa en:

- Las decisiones arquitectónicas tomadas durante el desarrollo real.  
- La implementación final del backend, frontend y base de datos.  
- Las buenas prácticas de diseño de software, arquitectura limpia y documentación técnica.  
- La necesidad de garantizar escalabilidad, mantenibilidad y seguridad a largo plazo.

El propósito de esta sección es servir como:

- **Guía técnica** para desarrolladores actuales y futuros.  
- **Referencia arquitectónica** para auditorías, integraciones y ampliaciones.  
- **Documento de soporte** para despliegues, mantenimiento y evolución del sistema.  
- **Base formal** para comprender la estructura interna del proyecto y su comportamiento.  

En conjunto, esta parte del documento establece la **visión arquitectónica completa** del sistema de Biblioteca Virtual, asegurando que su diseño sea claro, coherente y alineado con los objetivos funcionales definidos en el análisis previo.


# 2. Requerimientos del Sistema (Hardware y Software)

Esta sección define los requisitos mínimos y recomendados para ejecutar el sistema de Biblioteca Virtual, tanto en entornos de desarrollo como en producción.  
Incluye especificaciones de hardware, software, dependencias y configuraciones necesarias para garantizar un funcionamiento estable y eficiente.

---

## 2.1. Requerimientos de Hardware

### 2.1.1. Servidor Backend (Spring Boot)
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

### 2.1.2. Servidor de Base de Datos (MySQL)
**Mínimo**
- CPU: 1 núcleo
- RAM: 2 GB
- Almacenamiento: 10 GB

**Recomendado**
- CPU: 2–4 núcleos
- RAM: 4–8 GB
- Almacenamiento SSD: 20–100 GB
- Copias de seguridad externas

### 2.1.3. Servidor Frontend (React SPA)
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

## 2.2. Requerimientos de Software

### 2.2.1. Backend
- Java 17
- Spring Boot 3.x
- Spring Security
- JWT (jjwt o similar)
- Maven o Gradle
- MySQL Connector
- Lombok (opcional pero recomendado)
- OpenAPI/Swagger

### 2.2.2. Base de Datos
- MySQL 8.x
- Soporte para InnoDB
- Configuración recomendada:
  - `max_connections = 100`
  - `innodb_buffer_pool_size = 1G` (ajustable)
  - `sql_mode` compatible con JPA

### 2.2.3. Frontend
- React 18+
- React Router
- Axios o Fetch API
- Vite o Create React App

- Librerias UI usadas:
  - TailwindCSS

- Librerías UI opcionales:
  - Material UI
  - Bootstrap

---

## 2.3. Requerimientos de Red

### Requisitos
- Puerto abierto para backend: **8080** (o configurado)
- Puerto para frontend: **5173** (desarrollo)
- Puerto MySQL: **3306**
- HTTPS obligatorio en producción
- Firewall configurado para permitir solo:
  - HTTP/HTTPS
  - SSH (si aplica)
  - MySQL solo accesible internamente

---

## 2.4. Requerimientos de Desarrollo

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

## 2.5. Requerimientos de Producción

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

## 2.6. Requerimientos de Seguridad del Entorno

### Requisitos
- Variables de entorno para:
  - Clave JWT
  - Credenciales MySQL
- No almacenar secretos en el repositorio
- Actualizaciones periódicas del sistema operativo
- Copias de seguridad automáticas
- Acceso SSH restringido por clave pública


# 3. Casos de Uso

Los casos de uso describen las interacciones principales entre los actores del sistema y la aplicación.  
Permiten entender qué acciones puede realizar cada tipo de usuario y cómo responde el sistema ante dichas acciones.

Los actores principales son:

- **Usuario**: Persona registrada que accede al catálogo, realiza préstamos y lee libros.
- **Administrador**: Gestiona usuarios, libros y préstamos.
- **Sistema**: Backend que valida, procesa y almacena la información.

---

## 3.1. Caso de Uso: Iniciar Sesión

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

## 3.2. Caso de Uso: Registrarse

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

## 3.3. Caso de Uso: Buscar Libros

**Actor:** Usuario  
**Objetivo:** Localizar libros mediante filtros o búsqueda.

**Flujo principal**
1. El usuario introduce un término o selecciona filtros.
2. El sistema consulta la base de datos.
3. Se muestran los resultados en tarjetas.

---

## 3.4. Caso de Uso: Ver Detalle del Libro

**Actor:** Usuario  
**Objetivo:** Consultar información completa de un libro.

**Flujo principal**
1. El usuario selecciona un libro.
2. El sistema muestra portada, autor, ISBN, sinopsis, categoría y disponibilidad.

---

## 3.5. Caso de Uso: Solicitar Préstamo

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

## 3.6. Caso de Uso: Leer Libro Digital

**Actor:** Usuario  
**Objetivo:** Acceder al visor de lectura.

**Flujo principal**
1. El usuario abre el libro prestado.
2. El visor muestra el contenido.
3. El sistema guarda automáticamente la última página leída.

---

## 3.7. Caso de Uso: Gestionar Libros (ADMIN)

**Actor:** Administrador  
**Objetivo:** Mantener actualizado el catálogo.

**Flujo principal**
1. Crear, editar o eliminar libros.
2. Subir archivos digitales y portadas.
3. Asignar categorías.
4. Actualizar disponibilidad.

---

## 3.8. Caso de Uso: Gestionar Usuarios (ADMIN)

**Actor:** Administrador  
**Objetivo:** Administrar cuentas de usuario.

**Flujo principal**
1. Crear, modificar o eliminar usuarios.
2. Bloquear o desbloquear cuentas.
3. Cambiar roles (USER, SUPPORT, ADMIN).

---

## 3.9. Caso de Uso: Gestionar Préstamos (ADMIN)

**Actor:** Administrador  
**Objetivo:** Controlar el estado de los préstamos.

**Flujo principal**
1. Consultar préstamos activos.
2. Forzar devoluciones si es necesario.
3. Aplicar penalizaciones por retraso.

---

## 3.10. Caso de Uso: Consultar Histórico

**Actor:** Usuario  
**Objetivo:** Revisar libros leídos y comentarios.

**Flujo principal**
1. El usuario accede a “Histórico”.
2. El sistema muestra:
   - Libros leídos
   - Fechas
   - Comentarios
   - Estado del préstamo


# 4. Diagramas de Casos de Uso

Los diagramas de casos de uso permiten visualizar de forma gráfica las interacciones entre los actores del sistema y las funcionalidades principales.  
Estos diagramas complementan la descripción textual de los casos de uso presentada en la sección anterior.

---

## 4.1. Diagrama General de Casos de Uso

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


# 5. Diagramas de Actividad

Los diagramas de actividad representan el flujo de acciones dentro de los procesos del sistema.  
Permiten visualizar cómo se comporta el sistema ante diferentes eventos y cómo se encadenan las operaciones internas.

A continuación se presentan los diagramas de actividad de los procesos más relevantes.

---

## 5.1. Diagrama de Actividad: Iniciar Sesión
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

## 5.2. Diagrama de Actividad: Registrarse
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

## 5.3. Diagrama de Actividad: Solicitar Préstamo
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

## 5.4. Diagrama de Actividad: Leer Libro Digital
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

## 5.5. Diagrama de Actividad: Gestión de Libros (SUPPORT / ADMIN)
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


# 6. Diagramas de Secuencia

Los diagramas de secuencia representan la interacción entre los distintos componentes del sistema a lo largo del tiempo.  
Permiten visualizar cómo se comunican el usuario, el frontend, el backend y la base de datos durante la ejecución de un proceso.

A continuación se presentan los diagramas de secuencia de los procesos más relevantes.

---

## 6.1. Diagrama de Secuencia: Iniciar Sesión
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

## 6.2. Diagrama de Secuencia: Solicitar Préstamo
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

## 6.3. Diagrama de Secuencia: Leer Libro Digital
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


# 7. Modelo de Datos (ERD)

El modelo entidad–relación (ERD) define la estructura lógica de la base de datos del sistema de Biblioteca Virtual.  
Incluye las entidades principales, sus atributos y las relaciones entre ellas.

Este modelo está diseñado para ser compatible con MySQL 8 y con JPA/Hibernate en Spring Boot.

---

## 7.1. Entidades Principales

- **Usuario**
- **Libro**
- **Autor**
- **Categoría**
- **Préstamo**
- **Editorial**
- **Histórico de Lectura** (opcional según implementación)
- **Archivo Digital** (PDF asociado al libro)

---

## 7.2. Diagrama ERD (Mermaid)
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

## 7.4. Consideraciones del Modelo

- Las contraseñas se almacenan cifradas con BCrypt.

- Las relaciones N:N se gestionan mediante tablas intermedias generadas por JPA.

- Los préstamos incluyen:

   - Fecha de inicio

   - Fecha de fin


# 8. Arquitectura del Sistema

La arquitectura del sistema define cómo se organizan los componentes principales de la Biblioteca Virtual, cómo se comunican entre sí y cómo se distribuyen las responsabilidades.  
El objetivo es garantizar un sistema modular, escalable, mantenible y seguro.

La arquitectura se basa en tres capas principales:

- **Frontend (React SPA)**
- **Backend (Spring Boot + JWT)**
- **Base de Datos (MySQL)**

Además, se incluyen servicios complementarios como almacenamiento de archivos, servidor web y mecanismos de seguridad.

---

## 8.1. Arquitectura General (Vista en Capas)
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

## 8.2. Arquitectura Lógica del Backend (MVC + Servicios)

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

## 8.3. Arquitectura de Seguridad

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

## 8.4. Arquitectura del Frontend (React SPA)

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

## 8.5. Arquitectura de Almacenamiento de Archivos

Los libros digitales (PDF) y portadas (jpeg) se almacenan como **archivos físicos**, no como BLOBs.

```
/uploads/cover/<isbn>-<nombre-libro>.jpeg

/uploads/file/<isbn>-<nombre-libro>.pdf
```

La base de datos solo guarda:

- Ruta del archivo  
- Tipo MIME  

---

## 8.6. Arquitectura de Despliegue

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

## 8.7. Objetivos de la Arquitectura

- Escalabilidad horizontal y vertical  
- Seguridad robusta  
- Mantenibilidad a largo plazo  
- Separación clara de responsabilidades  
- Compatibilidad con CI/CD  


# 9. Arquitectura Física (Infraestructura y Despliegue)

La arquitectura física define la disposición real de los componentes del sistema en el entorno de ejecución.  
Incluye servidores, conexiones, puertos, protocolos y servicios auxiliares necesarios para el funcionamiento estable y seguro de la Biblioteca Virtual.

---

## 9.1. Componentes Principales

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

## 9.2. Diagrama Físico (ASCII)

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
|                      /uploads/                             |
|  - PDFs y portadas                                         |
|  - Acceso controlado                                       |
+------------------------------------------------------------+
```

---

## 9.3. Puertos y Protocolos

| Servicio | Puerto | Protocolo | Descripción |
|-----------|---------|------------|--------------|
| Frontend (Nginx) | 443 | HTTPS | Acceso seguro al sitio |
| Backend (Spring Boot) | 8080 | HTTP/HTTPS | API REST |
| Base de Datos (MySQL) | 3306 | TCP | Conexión interna |
| SSH (Administración) | 22 | TCP | Acceso remoto seguro |

---

## 9.4. Seguridad y Aislamiento

- Cada servidor debe ejecutarse en contenedores o máquinas separadas.  
- Comunicación interna mediante red privada.  
- Firewall configurado para permitir solo puertos necesarios.  
- Copias de seguridad automáticas del servidor MySQL y del almacenamiento.  
- Monitoreo con herramientas como **Grafana**, **Prometheus** o **UptimeRobot**.

---

## 9.5. Escenarios de Despliegue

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

## 9.6. Objetivos de la Arquitectura Física

- Asegurar disponibilidad y rendimiento.  
- Facilitar mantenimiento y actualizaciones.  
- Garantizar seguridad y aislamiento de datos.  
- Permitir escalabilidad futura sin rediseño.  


# 10. Diagrama de Despliegue (Deployment Diagram)

El diagrama de despliegue representa cómo se distribuyen físicamente los componentes del sistema en los distintos nodos de infraestructura.  
Permite visualizar servidores, contenedores, conexiones, protocolos y responsabilidades de cada elemento.

Este diagrama es clave para entender cómo se ejecuta la Biblioteca Virtual en un entorno real.

---

## 10.1. Componentes del Despliegue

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

## 10.2. Diagrama de Despliegue

<img width="405" height="389" alt="Diseño-componentes" src="https://github.com/user-attachments/assets/50b75a34-fd6b-492f-bb0b-aaa68734069f" />

---

## 10.3. Consideraciones del Despliegue

- El backend y MySQL deben comunicarse por red privada, nunca expuestos a internet.

- Nginx es el único punto público accesible.

- El almacenamiento de archivos debe estar protegido por permisos estrictos.

- El backend valida JWT antes de permitir acceso a PDFs.

- Ideal para entornos:

   - VPS

   - Docker Compose

   - AWS / Oracle Cloud / Azure Microsoft


# 11. Modelo de Componentes

El modelo de componentes describe cómo se organiza internamente el sistema en módulos lógicos y cómo interactúan entre sí.  
Cada componente representa una parte funcional del sistema, encapsulando responsabilidades y facilitando la mantenibilidad.

Este modelo se basa en la arquitectura típica de Spring Boot + React, con separación clara entre frontend, backend y servicios externos.

---

## 11.1. Componentes Principales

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

## 11.2. Diagrama de Componentes

<img width="714" height="491" alt="Diseño-despliegue" src="https://github.com/user-attachments/assets/04891299-13a6-4cfd-9b5f-a4420da4f233" />


## 11.3. Consideraciones del Modelo de Componentes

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


# 12. Modelo de Clases

El modelo de clases representa la estructura interna del sistema a nivel de objetos.  
Define atributos, métodos y relaciones entre las clases principales del dominio de la Biblioteca Virtual.

Este modelo está alineado con la implementación en Spring Boot y con el modelo de datos definido en la Sección 13.

---

## 12.1. Clases Principales del Dominio

- **Usuario**
- **Libro**
- **Autor**
- **Categoría**
- **Editorial**
- **Préstamo**
- **ArchivoDigital**

Cada una de estas clases se corresponde con una entidad JPA.

---

## 12.2. Diagrama de Clases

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

## 12.3. Consideraciones del Modelo de Clases

- Las relaciones **N:N** se gestionan mediante tablas intermedias generadas por JPA.

- Las contraseñas se almacenan cifradas con **BCrypt**.

- ``ArchivoDigital`` no almacena el PDF, solo la ruta segura.

- ``Libro.disponible`` se actualiza automáticamente según los préstamos activos.

- ``Prestamo`` controla fechas y estado para permitir o denegar lectura digital.


# 13. Modelo de Estados

El modelo de estados describe cómo cambia un objeto del sistema a lo largo del tiempo en función de eventos o acciones del usuario.  
En la Biblioteca Virtual, los elementos con comportamiento dinámico más relevante son:

- El **Préstamo**
- El **Libro**
- El **Usuario** (en términos de sesión)
- El **Archivo Digital** (acceso permitido o denegado)

A continuación se presentan los diagramas de estados más importantes.

---

## 13.1. Estado del Préstamo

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

## 13.2. Estado del Libro

El libro cambia de estado según su disponibilidad y los préstamos asociados.

### Diagrama de Estados
```mermaid
stateDiagram-v2
    Disponible --> Prestado : Préstamo activo
    Prestado --> Disponible : Préstamo devuelto
    Prestado --> Disponible : Préstamo expirado
```

---

## 13.3. Estado de la Sesión del Usuario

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

## 13.4. Estado del Archivo Digital (Acceso)

El archivo digital no cambia físicamente, pero su acceso sí depende del préstamo.

### Diagrama de Estados
```mermaid
stateDiagram-v2
    Denegado --> Permitido : Préstamo activo
    Permitido --> Denegado : Préstamo expirado
    Permitido --> Denegado : Préstamo devuelto
```

---

## 13.5. Consideraciones del Modelo de Estados

- El préstamo es el único elemento con un ciclo completo de vida.

- El libro solo alterna entre Disponible y Prestado.

- La sesión depende exclusivamente del token JWT.

- El acceso al archivo digital está siempre condicionado por el estado del préstamo.


# 14. Reglas de Negocio

Las reglas de negocio definen el comportamiento obligatorio del sistema, independientemente de la interfaz o la tecnología utilizada.  
Son condiciones lógicas que deben cumplirse siempre para garantizar coherencia, seguridad y funcionamiento correcto.

A continuación se detallan las reglas de negocio principales de la Biblioteca Virtual.

---

## 14.1. Reglas sobre Usuarios

- Un usuario debe registrarse con un **email único**.  
- El DNI no puede repetirse entre usuarios.  
- Las contraseñas deben almacenarse **cifradas** (BCrypt).  
- Un usuario solo puede acceder a funcionalidades según su **rol**:
  - USER → Acceso básico  
  - SUPPORT → Gestión parcial  
  - ADMIN → Gestión total  

---

## 14.2. Reglas sobre Libros

- Un libro solo puede estar en dos estados:
  - **Disponible**
  - **Prestado**
- Un libro no puede prestarse si su estado es *Prestado*.  
- Un libro puede tener múltiples autores y categorías.  
- Cada libro debe tener un ISBN único.  
- El archivo digital asociado debe existir en el storage antes de habilitar la lectura.

---

## 14.3. Reglas sobre Préstamos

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

## 14.4. Reglas sobre Lectura Digital

- Solo se permite la lectura si:
  - El préstamo está **Activo**  
  - El token JWT es válido  
- El archivo digital nunca se entrega directamente:
  - Siempre pasa por el backend  
  - Se valida el préstamo antes de servir el PDF  
- El progreso de lectura se guarda periódicamente.

---

## 14.5. Reglas sobre Seguridad

- Toda petición a endpoints protegidos requiere:
  - Header `Authorization: Bearer <token>`  
- Los tokens expirados invalidan la sesión automáticamente.  
- Los roles no pueden modificarse a sí mismos (SUPPORT no puede subirse a ADMIN).  
- Los ADMIN pueden gestionar usuarios, libros y préstamos.  

---

## 14.6. Reglas sobre Integridad de Datos

- No se permite eliminar un autor, categoría o editorial si está asociado a libros.  
- No se permite eliminar un libro si tiene préstamos activos.  
- Los préstamos no pueden modificarse una vez cerrados.  
- Los archivos digitales deben tener una ruta válida y accesible.

---

## 14.7. Reglas sobre Auditoría

- Toda acción crítica debe registrarse:
  - Creación de usuarios  
  - Modificación de roles  
  - Creación/edición/eliminación de libros  
  - Activación y cierre de préstamos  
- Los logs deben incluir:
  - Usuario que realizó la acción  
  - Fecha y hora  
  - Acción realizada  


# 15. Reglas de Validación

Las reglas de validación garantizan que los datos ingresados por los usuarios cumplan con los requisitos mínimos de calidad, formato y coherencia antes de ser procesados por el sistema.

Estas validaciones se aplican tanto en el **frontend (React)** como en el **backend (Spring Boot)**, siendo el backend la autoridad final.

---

## 15.1. Validación de Usuarios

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

## 15.2. Validación de Libros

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

## 15.3. Validación de Préstamos

- El libro debe estar **Disponible**.  
- El usuario no puede tener un préstamo activo del mismo libro.  
- La fecha de inicio debe ser la fecha actual o posterior.  
- La fecha de fin debe ser posterior a la fecha de inicio.  
- El préstamo no puede modificarse una vez esté en estado:
  - Devuelto  
  - Expirado  
  - Cerrado  

---

## 15.4. Validación de Archivos Digitales

- La ruta del archivo debe existir en el servidor.  
- El tipo MIME debe ser válido (`application/pdf`).  
- El archivo no puede superar el tamaño máximo permitido (configurable).  
- El archivo debe estar asociado a un libro existente.  

---

## 15.5. Validación de Categorías, Autores y Editoriales

- El nombre no puede estar vacío.  
- El nombre debe ser único dentro de su tabla.  
- No pueden eliminarse si están asociados a libros.  

---

## 15.6. Validación en el Frontend

El frontend realiza validaciones rápidas para mejorar la experiencia del usuario:

- Campos obligatorios  
- Formatos básicos (email, ISBN, DNI)  
- Longitud mínima/máxima  
- Mensajes de error inmediatos  

👉 Pero **todas las validaciones críticas se revalidan en el backend**.

---

## 15.7. Validación en el Backend

El backend utiliza:

- Anotaciones de Spring Validation (`@NotNull`, `@Email`, `@Size`, etc.)  
- Validaciones personalizadas para:
  - ISBN  
  - DNI  
  - Unicidad  
  - Estados del préstamo  
- Excepciones controladas (`@ControllerAdvice`) para devolver errores claros al frontend.  


# 16. Reglas de Seguridad

Las reglas de seguridad definen los mecanismos obligatorios que protegen la información, los usuarios y los recursos del sistema de Biblioteca Virtual.  
Estas reglas se aplican tanto en el backend (Spring Boot) como en el frontend (React), y garantizan confidencialidad, integridad y disponibilidad.

---

## 16.1. Seguridad de Autenticación

- El sistema utiliza **JWT (JSON Web Tokens)** como mecanismo de autenticación.  
- El token debe enviarse en cada petición protegida mediante el header:
  - `Authorization: Bearer <token>`  
- Los tokens tienen una **fecha de expiración** obligatoria.  
- No se permite el uso de tokens sin firma o manipulados.  
- El login solo se realiza mediante:
  - Email  
  - Contraseña cifrada  

---

## 16.2. Seguridad de Autorización (Roles)

El sistema define tres roles:

- **USER** → Acceso básico  
- **SUPPORT** → Gestión parcial  
- **ADMIN** → Gestión total  

Reglas:

- Un usuario no puede modificar su propio rol.  
- SUPPORT no puede ascender a ADMIN.  
- Solo ADMIN puede:
  - Crear, editar o eliminar usuarios  
  - Gestionar libros  
  - Gestionar préstamos  
- Las rutas protegidas del frontend verifican el rol antes de permitir acceso.  

---

## 16.3. Seguridad de Contraseñas

- Las contraseñas se almacenan usando **BCrypt**.  
- No se permite almacenar contraseñas en texto plano.  
- La contraseña debe cumplir:
  - Mínimo 8 caracteres  
  - Una mayúscula  
  - Una minúscula  
  - Un número  
- El backend valida la contraseña antes de generar el token.  

---

## 16.4. Seguridad en la Comunicación

- Toda comunicación entre cliente y servidor debe realizarse mediante **HTTPS**.  
- El certificado SSL es gestionado por Nginx (Let’s Encrypt).  
- No se permite tráfico HTTP sin cifrar.  

---

## 16.5. Seguridad en el Acceso a Archivos Digitales

- Los PDFs **no se exponen directamente** desde el servidor.  
- El acceso siempre pasa por el backend, que valida:
  - Token JWT  
  - Estado del préstamo  
- Las rutas de los archivos no son públicas.  
- Los archivos se almacenan en un directorio protegido del servidor.  

---

## 16.6. Seguridad en la Base de Datos

- El usuario de MySQL tiene permisos mínimos necesarios.  
- No se permite acceso remoto a la base de datos.  
- Las tablas sensibles (usuarios, préstamos) tienen índices para evitar ataques de fuerza bruta.  
- Las consultas se realizan mediante JPA para evitar SQL Injection.  

---

## 16.7. Seguridad en el Backend

- Se utilizan filtros de Spring Security para:
  - Validar tokens  
  - Proteger rutas  
  - Registrar intentos no autorizados  
- Se implementa un `ControllerAdvice` para manejar errores sin exponer información interna.  
- No se devuelven trazas de error al cliente.  

---

## 16.8. Seguridad en el Frontend

- El token se almacena únicamente en **localStorage** o **sessionStorage**, nunca en cookies sin protección.  
- Las rutas protegidas verifican el rol antes de renderizar.  
- No se exponen claves ni configuraciones sensibles en el código.  

---

## 16.9. Seguridad Operacional

- Copias de seguridad automáticas de la base de datos.  
- Logs de auditoría para acciones críticas.  
- Firewall configurado para permitir solo puertos necesarios.  
- Actualizaciones periódicas de dependencias.  




# 17. Casos de Uso Detallados

Los casos de uso detallados describen, paso a paso, cómo interactúan los actores con el sistema para lograr objetivos específicos.  
Cada caso de uso incluye: actor, precondiciones, flujo principal, flujos alternativos y postcondiciones.

A continuación se presentan los casos de uso más relevantes del sistema de Biblioteca Virtual.

---

## 17.1. CU-01: Iniciar Sesión

**Actor:** Usuario registrado 
**Precondiciones:**  
- El usuario debe existir en el sistema.  
- Debe tener una contraseña válida.  

**Flujo principal:**  
1. El usuario introduce email y contraseña.  
2. El sistema valida las credenciales.  
3. El sistema genera un token JWT.  
4. El usuario accede al panel correspondiente a su rol.

**Flujos alternativos:**  
- A1: Credenciales incorrectas → Se muestra mensaje de error.  
- A2: Usuario bloqueado → Acceso denegado.  

**Postcondiciones:**  
- El usuario queda autenticado mediante JWT.

---

## 17.2. CU-02: Registrar Usuario

**Actor:** Administrador  
**Precondiciones:**  
- El email, teléfono y DNI no deben existir previamente.  

**Flujo principal:**  
1. El administrador introduce los datos del nuevo usuario.  
2. El sistema valida los campos.  
3. El sistema cifra la contraseña.  
4. El sistema guarda el usuario en la base de datos.

**Flujos alternativos:**  
- A1: Email duplicado → Error.  
- A2: DNI duplicado → Error.  
- A3: Phone duplicado → Error. 
- A4: Password que no cumple los requesitos → Error.  

**Postcondiciones:**  
- El usuario queda registrado y puede iniciar sesión.

---

## 17.3. CU-03: Consultar Catálogo de Libros

**Actor:** Usuario, Soporte, Administrador  
**Precondiciones:** 
- El token JWT debe ser válido.  
- El usuario debe tener rol USER, ADMIN, SUPPORT.

**Flujo principal:**  
1. El usuario accede al catálogo.  
2. El sistema muestra la lista de libros.  
3. El usuario puede filtrar por título, autor, categoría o editorial.  

**Postcondiciones:**  
- Ninguna (consulta informativa).

---

## 17.4. CU-04: Solicitar Préstamo

**Actor:** Usuario, Soporte, Administrador  
**Precondiciones:**  
- El token JWT debe ser válido.  
- El usuario debe tener rol USER, ADMIN, SUPPORT.
- El libro debe estar disponible.  
- El usuario no debe tener un préstamo activo del mismo libro.  

**Flujo principal:**  
1. El usuario selecciona un libro.  
2. El sistema verifica disponibilidad.  
3. El usuario confirma la solicitud.  
4. El sistema crea el préstamo.
5. La aplicación permite la lectura del libro.

**Flujos alternativos:**  
- A1: Libro no disponible → Error.  
- A2: Usuario ya tiene préstamo activo → Error.  

**Postcondiciones:**  
- El préstamo queda registrado.

---

## 17.5. CU-05: Leer Libro Digital

**Actor:** Usuario  
**Precondiciones:**  
- Debe existir un préstamo activo del libro.  
- El token JWT debe ser válido.  
- El usuario debe tener rol USER, ADMIN, SUPPORT.  

**Flujo principal:**  
1. El usuario accede al lector digital.  
2. El backend valida el préstamo.  
3. El backend sirve el PDF.  
4. El usuario lee el libro.  

**Flujos alternativos:**  
- A1: Préstamo expirado → No aparece en la lista de libros préstados.  
- A2: Token inválido → Requiere iniciar sesión.  

---

## 17.6. CU-06: Registrar Devolución

**Actor:** Usuario o Administrador / Soporte.  
**Precondiciones:**  
- Debe existir un préstamo activo.
- El usuario debe tener rol USER, ADMIN, SUPPORT.  

**Flujo principal:**  
1. El usuario o admin / support actualiza a la fecha actual el campo de return_date (campo de la BD).  
2. El sistema considera libro *Devuelto* al cumplir la condición **return_date <= fecha actual del sistema**.  

**Postcondiciones:**  
- El préstamo queda cerrado.  

---

## 17.7. CU-07: Gestionar Libros (CRUD)

**Actor:** Administrador, Soporte.  
**Precondiciones:**  
- El token JWT debe ser válido.
- El usuario debe tener rol ADMIN o SUPPORT.  

**Flujo principal:**  
1. El administrador / soporte crea, edita o elimina un libro (solo administrador).  
2. El sistema valida los datos.  
3. El sistema actualiza la base de datos.  

**Flujos alternativos:**  
- A1: Intento de eliminar libro con préstamos activos → Error.  

**Postcondiciones:**  
- El catálogo queda actualizado.

---

## 17.8. CU-08: Gestionar Usuarios (CRUD)

**Actor:** Administrador, Soporte  
**Precondiciones:** 
- El token JWT debe ser válido. 
- El usuario debe tener rol ADMIN o SUPPORT.  

**Flujo principal:**  
1. El administrador / soporte accede a la gestión de usuarios.  
2. Puede crear, editar, eliminar logicamente usuarios y eliminar físicamente de la BD usuarios (solo adminstrador).  
3. El sistema valida los datos.  

**Flujos alternativos:**  
- A1: Intento de modificar rol propio → Denegado.  

**Postcondiciones:**  
- La lista de usuarios queda actualizada.

---

## 17.9. CU-09: Gestionar Préstamos

**Actor:** Administrador, Soporte  
**Precondiciones:**
- El token JWT debe ser válido. 
- El usuario debe tener rol ADMIN o SUPPORT.

**Flujo principal:**  
1. El administrador / soporte accede al panel de préstamos.  
2. Puede crear, modificar, revisar y cerrar préstamos (poner la fecha actual del sistema al campo return_date).  
3. El sistema actualiza estados y disponibilidad. 
4. Administrador es el rol con poder para borrar físicamente un registro de préstamo a nivel de BD. 

**Postcondiciones:**  
- El estado del préstamo se actualiza correctamente.

---

## 17.10. CU-10: Gestionar Autores, editores y categorias.

**Actor:** Administrador, Soporte  
**Precondiciones:**
- El token JWT debe ser válido. 
- El usuario debe tener rol ADMIN o SUPPORT.  

**Flujo principal:**  
1. El administrador / soporte accede al panel de autores, categorias y editores.  
2. Puede visualizar, modificar, crear autores, categorias y editores.  
3. El sistema actualiza la información a nivel de BD.
4. Administrador es el rol con poder para borrar físicamente un registro de autor, categoria y editor a nivel de BD. 

**Postcondiciones:**  
- La información sobre autores, editores y categorias se mantiene consistente a la lógica del negocio.


# 18. Especificación de Endpoints (API REST)

Esta sección describe todos los endpoints expuestos por el backend de la Biblioteca Virtual.  
Incluye rutas, métodos HTTP, parámetros, cuerpos de petición, respuestas y códigos de estado.

La API sigue los principios de **REST**, utiliza **JSON** como formato de intercambio y requiere autenticación mediante **JWT** para la mayoría de operaciones.

---

# 18.1. Autenticación

## POST /auth/login
**Descripción:** Inicia sesión y devuelve un token JWT.  
**Auth:** No requiere.  

**Body:**
```json
{
  "email": "usuario@correo.com",
  "password": "123456"
}
```

**Respuesta 200: **
```json
{
  "token": "jwt-token-aqui",
  "rol": "USER"
}
```

**Errores: **

- 401 → Credenciales inválidas

---

## 18.2. Usuarios

### GET /users

**Descripción:** Lista todos los usuarios.
**Auth:** ADMIN, SUPPORT

**Respuesta 200:** Lista de usuarios.

### GET /users/{id}

**Descripción:** Obtiene un usuario por ID.
**Auth:** ADMIN, SUPPORT

### POST /users

**Descripción:** Crea un nuevo usuario.
**Auth:** ADMIN, SUPPORT

**Body:**
```json
{
  "fullname": "Filemón Pí",
  "dni": "43598987Z",
	"address": "Calle Rue, 13; 2º - 1ª",
	"city": "Madrid", 
	"province": "Madrid", 
	"postalCode": "28078", 
	"country": "España", 
	"phone": "+34630666762",
	"email": "filemon@latia.com",
	"password": "FilemonPi-1957" 
}
```

**Errores:**

- 400 → Email o DNI duplicado

### PUT /users/{id}

**Descripción:** Actualiza un usuario.
**Auth:** ADMIN, SUPPORT

### DELETE /users/{id}

**Descripción:** Elimina un usuario.
**Auth:** ADMIN
**Restricción:** No puede eliminarse si tiene préstamos activos.

## 18.3. Libros
### GET /books

**Descripción:** Lista todos los libros.
**Auth:** USER, SUPPORT, ADMIN

Query params opcionales:

- titulo

- autor

- categoria

- editorial

### GET /books/{id}

**Descripción:** Obtiene un libro por ID.
**Auth:** USER, SUPPORT, ADMIN

### POST /books

**Descripción:** Crea un libro.
**Auth:** ADMIN, SUPPORT

**Body (ejemplo):**
```json
