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

---

### GET /users/{id}

**Descripción:** Obtiene un usuario por ID.
**Auth:** ADMIN, SUPPORT

---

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

- 400 → Email, Phone o DNI duplicado

---

### PUT /users/{id}

**Descripción:** Actualiza un usuario.
**Auth:** ADMIN, SUPPORT

---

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

---

### GET /books/{id}

**Descripción:** Obtiene un libro por ID.
**Auth:** USER, SUPPORT, ADMIN

---

### POST /books

**Descripción:** Crea un libro.
**Auth:** ADMIN, SUPPORT

**Body (ejemplo):**
```json
{
  "isbn": "9781234567895",
  "title": "Dune",
  "pages": 489,
  "summary": "La lucha entre dos familias feudales galacticas, la casa Atreides y la casa Harkonnen por el dominio y control del planeta Arrakis y la producción del melange.",
  "editionDate": "1966-05-01",
  "language": "español",
  "authors": "Traduccida por: Javier Pedrolo",
  "authorId": 3,
  "publisherId": 5,
  "categoryId": 11
}
```

---

### PUT /books/{id}

**Descripción:** Actualiza un libro.
**Auth:** ADMIN, SUPPORT

---

### DELETE /books/{id}

**Descripción:** Elimina un libro.
**Auth:** ADMIN
Restricción: No puede eliminarse si tiene préstamos activos.

---

## 18.4. Préstamos

### GET /loans

**Descripción:** Lista todos los préstamos.
**Auth:** ADMIN / SUPPORT

---

### GET /loans/user/{idUsuario}

**Descripción:** Lista los préstamos de un usuario.
**Auth:** USER (solo los suyos), SUPPORT, ADMIN

---

### POST /loans

**Descripción:** Solicita un préstamo.
**Auth:** USER, SUPPORT, ADMIN

**Body: **
```json
{
  "loanDate": "2026-03-10",
  "returnDate": "2026-03-17",
  "userId": 9,
  "isbn": "9781234567895"
}
```

**Errores: **

- 400 → Libro no disponible

- 400 → Usuario ya tiene préstamo activo

---

### PUT /loans/{id}/activate

**Descripción:** Activa un préstamo.
**Auth:** ADMIN / SUPPORT

---

### PUT /loans/{id}/return

**Descripción:** Actualizar la fecha devolución de un préstamo.
**Auth:** USER / ADMIN

---

## 18.5. Autores, Categorías y Editoriales

### GET /authors

**Descripción:** Listado de todos los  autores.
**Auth:** ADMIN, SUPPORT

---

### POST /authors

**Descripción:** Crear un autor.
**Auth:** ADMIN, SUPPORT

**Body: **
```json
{
  "nameAuthor": "Isabel Allende"
}
```

---

### PUT /authors/{id}

**Descripción:** Actualizar los datos de un autor.
**Auth:** ADMIN, SUPPORT

---

### DELETE /authors/{id}

**Descripción:** Borrado del autor.
**Auth:** ADMIN

---

### GET /categories

**Descripción:** Listado de todas las categorias.
**Auth:** ADMIN, SUPPORT

---

### POST /categories

**Descripción:** Crear una categoria.
**Auth:** ADMIN, SUPPORT

**Body: **
```json
{
  "nameCategory": "Fantasía",
  "subtopicCategory": "Épica"
}
```

---

### PUT /categories/{id}

**Descripción:** Modificar algun dato de una categoria.
**Auth:** ADMIN, SUPPORT

---

### DELETE /categories/{id}

**Descripción:** Borrar una categoria.
Auth: ADMIN

---

### GET /publishers

**Descripción:** Listado de todas los editores.
**Auth:** ADMIN, SUPPORT

---

### POST /publishers

**Descripción:** Crear un editor.
**Auth:** ADMIN, SUPPORT

**Body: **
```json
{
  "publisherId": 6,
  "namePublisher": "HarperCollins",
  "address": "Calle Nueva 10",
  "city": "Madrid",
  "province": "Madrid",
  "postalCode": "28001",
  "country": "España",
  "phone": "+34-910000006",
  "notes": "Editorial internacional"
}
```

---

### PUT /publishers/{id}

**Descripción:** Modificar algun dato de un editor.
**Auth:** ADMIN, SUPPORT

---
### DELETE /publishers/{id}

**Descripción:** Borrar un editor
Auth: ADMIN

---

## 18.6. Códigos de Estado Comunes

- 200 OK → Operación correcta

- 201 Created → Recurso creado

- 400 Bad Request → Datos inválidos

- 401 Unauthorized → Token inválido o ausente

- 403 Forbidden → Rol insuficiente

- 404 Not Found → Recurso no encontrado

- 409 Conflict → Duplicados o restricciones

- 500 Internal Server Error → Error inesperado


# 19. Modelo de Excepciones y Errores

El modelo de excepciones define cómo el sistema gestiona errores, fallos de validación, problemas de seguridad y situaciones inesperadas.  
Su objetivo es garantizar que:

- Los errores se comuniquen de forma clara al frontend.  
- No se exponga información interna del servidor.  
- Todas las respuestas sigan un formato uniforme.  
- Los logs registren suficiente información para auditoría y depuración.  

---

## 19.1. Formato Estándar de Error

Todas las respuestas de error siguen un formato JSON común:

```json
{
  "timestamp": "2026-05-17T18:30:00",
  "status": 400,
  "error": "Bad Request",
  "message": "El email ya está registrado",
  "path": "/users"
}
```

**Campos:**

- timestamp → Fecha y hora del error

- status → Código HTTP

- error → Descripción estándar

- message → Mensaje legible para el usuario

- path → Endpoint donde ocurrió

---

## 19.2. Excepciones Funcionales (Reglas de Negocio)

Estas excepciones se lanzan cuando se incumple una regla del dominio:

- BdConflictException

- BdInternalExcepcion

- BdNotFoundException

- BdNotSavedException

- DhValidationException

- DischargeDateException

---

## 19.3. Excepciones de Validación

Generadas por Spring Validation:

- Campos vacíos

- Formatos incorrectos (email, ISBN, DNI)

- Longitudes inválidas

- Datos inconsistentes

**Código de respuesta:**

- 400 Bad Request

El backend devuelve una lista de errores cuando hay múltiples fallos:
```json
{
  "status": 400,
  "errors": [
    "El email es obligatorio",
    "El DNI no tiene un formato válido"
  ]
}
```

---

## 19.4. Excepciones de Seguridad

Incluyen:

- TokenInvalidoException

- TokenExpiradoException

- AccesoDenegadoException

- RolInsuficienteException

**Código de respuesta:**

- 401 Unauthorized

- 403 Forbidden

El sistema nunca expone detalles internos del token.

---

## 19.5. Excepciones de Acceso a Archivos

- Archivo no encontrado

- Ruta inválida

- Tipo MIME no permitido

- Acceso sin préstamo activo

**Código de respuesta:**

- 404 Not Found

- 403 Forbidden

---

## 19.6. Excepciones de Base de Datos

- Violación de clave única

- Violación de clave foránea

- Errores de conexión

- Timeouts

**Código de respuesta:**

- 409 Conflict

- 500 Internal Server Error

Estas excepciones se registran en logs internos, pero el cliente recibe un mensaje genérico.

---

## 26.7. Excepciones Internas del Servidor

Errores inesperados:

- NullPointerException

- IllegalStateException

- Fallos no controlados

**Código de respuesta:**

- 500 Internal Server Error

**Regla:**

    Nunca se envía al cliente la traza completa del error.

---

## 19.8. Manejo Centralizado de Excepciones

El backend utiliza un ``@ControllerAdvice`` que:

- Intercepta todas las excepciones

- Las transforma en respuestas JSON uniformes

- Registra el error en logs

- Evita duplicación de lógica en controladores

---

## 19.9. Registro de Errores (Logging)

Cada error genera un log con:

- Tipo de excepción

- Mensaje interno

- Usuario autenticado (si aplica)

- Endpoint

- Fecha y hora

- Stacktrace (solo en servidor)

Los logs se utilizan para auditoría y depuración.


# 20. Estrategia de Despliegue y CI/CD

La estrategia de despliegue define cómo se publica, actualiza y mantiene el sistema de Biblioteca Virtual en un entorno productivo.  
Incluye la arquitectura de despliegue, los pasos de publicación, la automatización mediante CI/CD y las buenas prácticas operativas.

---

## 20.1. Arquitectura de Despliegue

El sistema se despliega en un entorno basado en:

- **Servidor VPS** (Linux)  
- **Nginx** como servidor web y reverse proxy  
- **Spring Boot** ejecutado como servicio del sistema  
- **React** compilado y servido como contenido estático  
- **MySQL** como base de datos  
- **Certificados SSL** (Let’s Encrypt)

---

## 20.2. Flujo General de Despliegue

1. El desarrollador sube cambios al repositorio (branch `main` o `release`).  
2. El pipeline ejecuta:
   - Tests  
   - Build del backend  
   - Build del frontend  
3. El servidor recibe los artefactos generados.  
4. Se actualizan:
   - Servicio Spring Boot  
   - Archivos estáticos del frontend  
5. Nginx recarga configuración si es necesario.  
6. El sistema queda operativo sin downtime.

---

## 20.3. Despliegue del Backend (Spring Boot)

- El backend se empaqueta como `.jar`.  
- Se ejecuta como servicio del sistema (`systemd`).  
- Logs gestionados por `journalctl`.  
- Variables sensibles en `.env` o variables de entorno:
  - JWT_SECRET  
  - DB_USER  
  - DB_PASSWORD  

**Comando de despliegue típico (Unix / Linux):**

```bash
systemctl stop biblioteca.service
cp backend.jar /opt/biblioteca/
systemctl start biblioteca.service
```

---

## 20.4. Despliegue del Frontend (React)

- Se ejecuta `npm run build`.  
- El resultado se copia a `/var/www/biblioteca/`.  
- Nginx sirve los archivos estáticos.  
- Se configuran rutas SPA con `try_files`.

---

## 20.5. Configuración de Nginx

- Reverse proxy hacia Spring Boot en `localhost:8080`.  
- Certificados SSL automáticos con Let’s Encrypt.  
- Redirección HTTP → HTTPS.  
- Cache de contenido estático del frontend.

---

## 20.6. Estrategia de CI/CD

El pipeline incluye:

### **Integración Continua (CI)**  
- Ejecución de tests del backend  
- Linter y build del frontend  
- Análisis estático opcional (SonarQube)

### **Despliegue Continuo (CD)**  
- Copia automática del `.jar` al servidor  
- Reinicio controlado del servicio  
- Publicación del frontend  
- Notificación de despliegue exitoso

---

## 20.7. Estrategia de Versionado

- Versionado semántico: `MAJOR.MINOR.PATCH`  
- Tags en Git para cada release  
- Branches:
  - `main` → Producción  
  - `develop` → Integración  
  - `feature/*` → Nuevas funcionalidades  

---

## 20.8. Estrategia de Rollback

En caso de fallo:

1. Se restaura el `.jar` anterior.  
2. Se restaura la carpeta del frontend anterior.  
3. Se reinicia el servicio.  
4. Se revisan logs para diagnóstico.

---

## 20.9. Buenas Prácticas de Despliegue

- No desplegar directamente en horas de uso intensivo.  
- Mantener backups antes de cada release.  
- Registrar cada despliegue en logs de auditoría.  
- Automatizar todo lo posible para evitar errores humanos.


# 21. Estrategia de Backup y Recuperación

La estrategia de backup y recuperación garantiza que el sistema de Biblioteca Virtual pueda restaurarse ante fallos, pérdidas de datos, errores humanos o incidentes de seguridad.  
Incluye copias de seguridad de la base de datos, archivos digitales, configuraciones y mecanismos de restauración.

---

## 21.1. Objetivos del Backup

- Proteger la información crítica del sistema.  
- Permitir restauraciones rápidas y fiables.  
- Minimizar la pérdida de datos (RPO).  
- Reducir el tiempo de inactividad (RTO).  
- Cumplir buenas prácticas operativas y auditorías.

---

## 21.2. Elementos que deben respaldarse

1. **Base de datos MySQL**  
   - Usuarios  
   - Libros  
   - Préstamos  
   - Progreso de lectura  
   - Relaciones (autores, categorías, editoriales)

2. **Archivos digitales (PDFs)**  
   - Carpeta protegida del servidor  
   - Rutas internas no públicas

3. **Configuraciones del sistema**  
   - Archivos `.env`  
   - Configuración de Nginx  
   - Servicio systemd del backend  
   - Certificados SSL

4. **Frontend compilado**  
   - Carpeta `/var/www/biblioteca/`

---

## 21.3. Frecuencia de Backups

- **Base de datos:**  
  - Backup completo diario  
  - Backup incremental cada 6 horas (opcional)

- **Archivos digitales:**  
  - Backup semanal  
  - Backup inmediato cuando se suben nuevos archivos

- **Configuraciones:**  
  - Backup tras cada despliegue  
  - Backup mensual programado

---

## 21.4. Estrategia de Almacenamiento

Los backups se almacenan en:

- **Servidor local (VPS)** → Copia rápida  
- **Almacenamiento externo** (Google Drive, S3, o servidor remoto)  
- **Retención recomendada:**  
  - 30 días para backups diarios  
  - 6 meses para backups semanales  
  - 1 año para backups mensuales

---

## 21.5. Procedimiento de Backup de Base de Datos

Ejemplo de comando:

```bash
mysqldump -u usuario -p biblioteca > backup_$(date +%F).sql
```

Automatizado mediante `cron`:

```bash
0 3 * * * /scripts/backup_db.sh
```

---

## 21.6. Procedimiento de Backup de Archivos Digitales

```bash
rsync -av /opt/uploads/file/ /backups/pdf/
rsync -av /opt/uploads/cover/ /backups/cover/
```

---

## 21.7. Estrategia de Recuperación (Restore)

### Restaurar base de datos:

```bash
mysql -u usuario -p biblioteca < backup.sql
```

### Restaurar archivos digitales:

```bash
rsync -av /backups/pdf/ /opt/uploads/file/
rsync -av /backups/cover/ /opt/uploads/cover/
```

### Restaurar configuración:

- Copiar archivos de configuración  
- Reiniciar servicios:

```bash
systemctl restart nginx
systemctl restart biblioteca.service
```

---

## 21.8. Pruebas de Recuperación

Se recomienda realizar pruebas de restauración:

- Cada 3 meses  
- Tras cambios importantes en la arquitectura  
- Antes de auditorías  

---

## 21.9. Buenas Prácticas

- No almacenar backups en el mismo servidor sin copia externa.  
- Cifrar backups sensibles.  
- Registrar cada backup en logs de auditoría.  
- Verificar integridad de los archivos periódicamente.  


# 22. Riesgos y Mitigaciones

Esta sección identifica los principales riesgos asociados al desarrollo, despliegue y operación del sistema de Biblioteca Virtual, así como las estrategias de mitigación propuestas para reducir su impacto.  
Los riesgos se clasifican en: técnicos, operativos, de seguridad, de datos y de mantenimiento.

---

## 22.1. Riesgos Técnicos

### **Riesgo:** Fallos en el servidor o interrupciones del servicio  
**Impacto:** Alto  
**Mitigación:**  
- Monitoreo del servidor  
- Reinicios controlados  
- Backups frecuentes  
- Uso de logs para diagnóstico

---

### **Riesgo:** Errores en el backend (Spring Boot)  
**Impacto:** Medio  
**Mitigación:**  
- Tests automatizados  
- Manejo centralizado de excepciones  
- Revisión de logs tras cada despliegue

---

### **Riesgo:** Incompatibilidades entre versiones de dependencias  
**Impacto:** Medio  
**Mitigación:**  
- Control de versiones  
- Actualizaciones periódicas  
- Pruebas en entorno de staging

---

## 22.2. Riesgos de Seguridad

### **Riesgo:** Acceso no autorizado por token comprometido  
**Impacto:** Alto  
**Mitigación:**  
- Expiración corta del JWT  
- Rotación de claves  
- HTTPS obligatorio  
- Logs de intentos fallidos

---

### **Riesgo:** Escalada de privilegios  
**Impacto:** Alto  
**Mitigación:**  
- Validación estricta de roles  
- Reglas de negocio que impiden auto-modificación  
- Auditoría de acciones críticas

---

### **Riesgo:** Exposición de archivos digitales  
**Impacto:** Alto  
**Mitigación:**  
- No exponer rutas directas  
- Validación de préstamo activo  
- Almacenamiento en carpeta protegida

---

## 22.3. Riesgos de Datos

### **Riesgo:** Pérdida de información por fallo en la base de datos  
**Impacto:** Muy alto  
**Mitigación:**  
- Backups diarios  
- Backups externos  
- Pruebas de restauración trimestrales

---

### **Riesgo:** Datos inconsistentes por validaciones insuficientes  
**Impacto:** Medio  
**Mitigación:**  
- Validación en frontend y backend  
- Reglas de integridad en la base de datos  
- Excepciones específicas para duplicados y restricciones

---

## 22.4. Riesgos Operativos

### **Riesgo:** Despliegues fallidos  
**Impacto:** Medio  
**Mitigación:**  
- CI/CD automatizado  
- Rollback inmediato  
- Versionado semántico

---

### **Riesgo:** Sobrecarga del servidor  
**Impacto:** Medio  
**Mitigación:**  
- Optimización de consultas  
- Cache de contenido estático  
- Monitorización de recursos

---

## 22.5. Riesgos de Mantenimiento

### **Riesgo:** Falta de documentación técnica  
**Impacto:** Alto  
**Mitigación:**  
- Documentación completa (este documento)  
- Comentarios en código  
- Guías de onboarding

---

### **Riesgo:** Dependencia excesiva de un único desarrollador  
**Impacto:** Alto  
**Mitigación:**  
- Repositorio organizado  
- Documentación clara  
- Procesos estandarizados  
- Revisión de código por pares

---

## 22.6. Riesgos de Usuario

### **Riesgo:** Errores de uso o malentendidos  
**Impacto:** Bajo  
**Mitigación:**  
- Interfaz intuitiva  
- Mensajes de error claros  
- Validaciones en tiempo real

---

## 22.7. Matriz de Riesgos (Resumen)

| Riesgo | Probabilidad | Impacto | Mitigación |
|-------|--------------|---------|------------|
| Fallo del servidor | Media | Alta | Backups + monitoreo |
| Token comprometido | Baja | Alta | Expiración + HTTPS |
| Pérdida de datos | Baja | Muy alta | Backups externos |
| Despliegue fallido | Media | Media | CI/CD + rollback |
| Escalada de privilegios | Baja | Alta | Validación estricta |
| Inconsistencias de datos | Media | Media | Validaciones dobles |


# 23. Glosario Técnico

Este glosario reúne los términos técnicos, conceptos y siglas utilizados a lo largo del documento de Análisis, Arquitectura y Diseño del Sistema de la Biblioteca Virtual.  
Su objetivo es facilitar la comprensión del contenido y asegurar un lenguaje común entre desarrolladores, analistas, administradores y auditores.

---

## API (Application Programming Interface)
Conjunto de endpoints que permiten la comunicación entre el frontend y el backend mediante peticiones HTTP.

---

## Backend
Parte del sistema que gestiona la lógica de negocio, la seguridad, la base de datos y los servicios internos.  
En este proyecto está desarrollado con **Spring Boot**.

---

## Base de Datos Relacional
Modelo de almacenamiento basado en tablas relacionadas mediante claves primarias y foráneas.  
En este sistema se utiliza **MySQL**.

---

## BCrypt
Algoritmo de hashing utilizado para cifrar contraseñas de forma segura.

---

## CI/CD (Continuous Integration / Continuous Deployment)
Prácticas que automatizan la integración de código, ejecución de tests y despliegue del sistema.

---

## DTO (Data Transfer Object)
Objeto utilizado para transferir datos entre capas del sistema sin exponer entidades internas.

---

## Entidad
Representación de un objeto del dominio en la base de datos (Libro, Usuario, Préstamo, etc.).

---

## Endpoint
Ruta expuesta por la API que permite realizar operaciones mediante HTTP (GET, POST, PUT, DELETE).

---

## Firewall
Sistema que controla el tráfico de red permitiendo o bloqueando conexiones según reglas definidas.

---

## Frontend
Interfaz de usuario del sistema, desarrollada en **React**, que interactúa con el backend mediante la API.

---

## HTTPS
Protocolo seguro de comunicación que cifra los datos entre cliente y servidor.

---

## JWT (JSON Web Token)
Token firmado digitalmente que permite autenticar y autorizar usuarios en el sistema.

---

## JPA (Java Persistence API)
Especificación utilizada para mapear entidades Java con tablas de la base de datos.

---

## Lector Digital
Módulo que permite visualizar archivos PDF asociados a libros prestados.

---

## Logs
Registros de eventos del sistema utilizados para auditoría, diagnóstico y seguridad.

---

## MVC (Model-View-Controller)
Patrón arquitectónico que separa la lógica del negocio, la presentación y el control del flujo.

---

## Nginx
Servidor web y reverse proxy utilizado para servir el frontend y redirigir peticiones al backend.

---

## PDF
Formato de archivo utilizado para los libros digitales del sistema.

---

## Pipeline
Secuencia automatizada de pasos para construir, testear y desplegar el sistema.

---

## Préstamo
Entidad que representa la relación temporal entre un usuario y un libro, con estados como Solicitado, Activo, Devuelto o Expirado.

---

## Reverse Proxy
Componente que recibe peticiones del cliente y las redirige al backend, ocultando detalles internos.

---

## Rol
Nivel de permisos asignado a un usuario (USER, SUPPORT, ADMIN).

---

## SPA (Single Page Application)
Aplicación web que carga una sola página y actualiza su contenido dinámicamente sin recargar la página completa.

---

## Token
Cadena generada por el backend que identifica y autoriza a un usuario autenticado.

---

## VPS (Virtual Private Server)
Servidor virtual utilizado para alojar el sistema en producción.

---

## Validación
Conjunto de reglas que verifican que los datos ingresados por el usuario cumplen los requisitos del sistema.


# 24. Anexos

Los anexos incluyen material complementario que amplía, respalda o detalla aspectos técnicos del sistema de Biblioteca Virtual.  
No forman parte del cuerpo principal del documento, pero sirven como referencia para desarrolladores, auditores, administradores del sistema y futuros mantenedores.

---

## 24.1. Estructura del Proyecto Backend (Spring Boot)
```bash
/src
├── main
│   ├── java/com/biblioteca
│   │   ├── config
│   │   ├── controllers
│   │   ├── services
│   │   ├── repositories
│   │   ├── entities
│   │   ├── dataholders
│   │   ├── dtos
│   │   ├── mappers
│   │   ├── security
│   │   ├── validators
│   │   ├── parsers
│   │   ├── wrappers
│   │   └── exceptions
│   └── resources
│       ├── application.properties
│       └── static/
└── test
```

---

## 24.3. Scripts de Administración del Servidor

### Reiniciar backend:

```bash
systemctl restart biblioteca.service
```

### Ver logs:

```bash
journalctl -u biblioteca.service -f
```

### Renovar certificados SSL:

```bash
certbot renew
```

---

## 24.4. Configuración de Nginx (Ejemplo)

```bash
server {
   listen 80;
   server_name biblioteca.com;
   return 301 https://$host$request_uri;
}

server {
   listen 443 ssl;
   server_name biblioteca.com;

   ssl_certificate /etc/letsencrypt/live/biblioteca.com/fullchain.pem;
   ssl_certificate_key /etc/letsencrypt/live/biblioteca.com/privkey.pem;

   location / {
      root /var/www/biblioteca;
      try_files $uri /index.html;
   }

   location /api/ {
      proxy_pass http://localhost:8080/;
   }
}
```

---

## 24.5. Ejemplo de Archivo `.env` (Backend)

```bash
DB_USER=biblioteca
DB_PASSWORD=********
JWT_SECRET=***************
```

*(Nunca subir este archivo al repositorio.)*

---

## 24.6. Diccionario de Estados del Préstamo

| Estado      | Descripción |
|-------------|-------------|
| Solicitado  | El usuario ha pedido el préstamo |
| Activo      | El préstamo está en curso |
| Devuelto    | El usuario ha devuelto el libro |
| Expirado    | El préstamo superó la fecha límite |

---

## 24.7. Diagramas Exportados

Incluye:

- Diagrama ERD  
- Diagrama de clases  
- Diagrama de componentes  
- Diagrama de paquetes  
- Diagrama de despliegue  
- Diagramas de actividad y secuencia  

*(Se adjuntan como imágenes o PDFs en la entrega final.)*

---

## 24.8. Convenciones de Código

- Nombres de clases en **PascalCase**  
- Nombres de variables y métodos en **camelCase**  
- Endpoints en **kebab-case**  
- DTOs terminan en `InDto` y `OutDto`  
- Servicios terminan en `Service`  
- Repositorios terminan en `Repository`  

---

## 24.9. Convenciones de Commits (Git)

- `feat:` nueva funcionalidad  
- `fix:` corrección de errores  
- `docs:` documentación  
- `refactor:` mejora interna sin cambiar funcionalidad  
- `test:` pruebas  
- `chore:` tareas menores  

---

## 24.10. Información de Contacto del Equipo

- CODE-CAFE Development Team  
- Responsable técnico: Sebastián  
- Repositorio: (privado / interno)  
- Documentación: Wiki del proyecto  

---

# 24.11. Cierre del Documento

Este documento constituye la **referencia completa** del sistema de Biblioteca Virtual, abarcando:

- Requerimientos  
- Arquitectura  
- Diseño  
- Seguridad  
- Despliegue  
- Operación  
- Mantenimiento  

Su propósito es garantizar que el sistema pueda evolucionar, mantenerse y auditarse con claridad y eficiencia.

---

🖖 Larga vida y prosperidad en el desarrollo del proyecto. (Actualizado el 17/05/2026)




