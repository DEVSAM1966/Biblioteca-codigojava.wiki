# FICHERO POM.XML

## 1. Estructura general del proyecto

El proyecto está construido con:

-    Java 17

-    Spring Boot 3.3.6

-    Spring Data JPA

-    MySQL

-    MapStruct 1.5.5.Final

-    Lombok

-    Maven

Spring Boot 3.3.x requiere Jakarta EE 10, por lo que todas las anotaciones JPA deben venir de jakarta.persistence.

## 2. Dependencias principales
### Spring Web
```xml
<artifactId>spring-boot-starter-web</artifactId>
```
Para exponer controladores REST.

### Spring Data JPA
```xml
<artifactId>spring-boot-starter-data-jpa</artifactId>
```
Para acceso a base de datos con Hibernate 6.

### Validación
```xml
<artifactId>spring-boot-starter-validation</artifactId>
```
Para anotaciones como @NotNull, @Size, etc.

### MySQL Driver
```xml
<artifactId>mysql-connector-j</artifactId>
```
Conectar la aplicación con una BD MySQL.

### Lombok
```xml
<artifactId>lombok</artifactId>
```
Reduce código repetitivo (getters, setters, constructores).

### MapStruct
```xml
<artifactId>mapstruct</artifactId>
```
Para convertir entidades ↔ DTOs.

## 3. Procesadores de anotaciones (MapStruct + Lombok)

Este bloque fue uno de los puntos más delicados:

```xml
<annotationProcessorPaths>
    <path>
        <groupId>org.mapstruct</groupId>
        <artifactId>mapstruct-processor</artifactId>
        <version>${org.mapstruct.version}</version>
    </path>
    <path>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <version>1.18.30</version>
    </path>
    <path>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok-mapstruct-binding</artifactId>
        <version>0.2.0</version>
    </path>
</annotationProcessorPaths>
```

### Problemas encontrados

- **MapStruct no generaba los mappers**  
  → Faltaba `lombok-mapstruct-binding`.

- **Conflictos entre Lombok y MapStruct**  
  → Se resolvió añadiendo el *binding* en el orden correcto.

- **Errores de compilación en IntelliJ**  
  → Se solucionó con **Maven → Reload project**.

---

### Decisión

Se mantiene **MapStruct 1.5.5.Final** porque:

- Es estable  
- Compatible con **Java 17**  
- Compatible con **Spring Boot 3.3.x**


## 4. Propiedades del proyecto

```xml
<java.version>17</java.version>
<org.mapstruct.version>1.5.5.Final</org.mapstruct.version>
```

### Problemas encontrados

-    MapStruct 1.6.x no es estable con Java 17 + Lombok.

-    Spring Boot 3.3.x requiere mínimo Java 17.


## 5. Buenas prácticas para colaboradores

**Importar siempre anotaciones JPA desde:**

```java
jakarta.persistence.*
```

**No usar anotaciones de Hibernate salvo casos avanzados:**

```java
org.hibernate.annotations.*
```

**No modificar el orden de los annotation processors**


**Si MapStruct deja de generar código:**
- Revisar `target/generated-sources/annotations` 
- Ejecutar `mvn clean compile` 
- Recargar Maven en IntelliJ (Maven → Reload Project)


**Si aparece un aviso de soporte OSS:**

-  No es un error

-  No afecta al proyecto

-  Solo indica ciclo de vida de Spring Boot


##  7. Resumen de los problemas que resolvimos

### Tabla de problemas, causas y soluciones

| Problema                     | Causa                               | Solución                               |
|------------------------------|--------------------------------------|------------------------------------------|
| 3.3.5+ no funciona           | Maven no acepta operadores           | Usar versión exacta **3.3.6**            |
| MapStruct no generaba mappers | Falta de binding con Lombok         | Añadir `lombok-mapstruct-binding`        |
| Errores en `findById`        | Tipos de ID inconsistentes           | Alinear entidad, repositorio y servicio  |
| Anotaciones JPA incorrectas  | Se usaba Hibernate en vez de Jakarta | Importar desde `jakarta.persistence`     |
| Aviso de soporte OSS         | Fin de ciclo de Spring Boot 3.3.x    | Ignorar o actualizar a **3.4.x**         |
