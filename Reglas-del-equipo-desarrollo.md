# Flujo de trabajo con Git

Nuestro flujo de trabajo con Git sigue una estrategia de ramas estructurada para mantener el código organizado y fácil de mantener. Así es como funciona:

## Crear una rama de funcionalidad

Cuando empieces una nueva funcionalidad o una corrección de errores, crea una nueva rama a partir de `develop`.  
Los nombres de las ramas deben ser descriptivos y usar *kebab-case*, por ejemplo:  

- `add-user-authentication`  
- `fix-login-bug`

```bash
git checkout develop
git pull origin develop
git checkout -b add-user-authentication
```

## Trabajar en tu funcionalidad

Haz commits regularmente con mensajes claros. Mantén los commits pequeños y centrados en una única tarea.

```bash
git add .
git commit -m "Añadir autenticación JWT para usuarios"
```

## Fusionar en develop

Una vez que la funcionalidad esté completa y probada localmente, abre un pull request (PR) para fusionar tu rama de funcionalidad en develop. Después de la revisión de código y la aprobación, fusiona la rama.


## Fusionar en main

Periódicamente, después de que varias funcionalidades se hayan integrado y probado en develop, fusiona develop en main. Esto mantiene main estable y listo para producción.

## Nomenclatura de los nombre de las clases Java, interfaces, enums

- Usamos PascalCase (o UpperCamelCase) para los nombres de las clases java: PalabraPalabraPalabra.

- La primera letra mayúscula, el resto en minúscula (aplicar esta norma a cada palabra del conjunto del nombre de la clase).

- La norma en Java es:  1º la entidad (en plural), 2º la capa (en singular)

## Ejemplo

Un archivo que contiene una función de repositorio (capa en singular) para la entidad authors (en plural):

```java
AuthorsRepository.java
```

## Nomenclatura de las variables, métodos, campos de las entidades

- Usamos camelCase, primera palabra en minúscula, las siguientes con mayúscula inicial.

- Nombre aclaratorio que indica que hace (método), que contiene (variable).


Ejemplo de variable y método:
```java
int numeroDeUsuarios;
void calcularPromedio() {}
```

Ejemplo de uso camelCase para los campos de la capa entities:
```java
@Entity
public class Usuario {

    private Long id;
    private String nombreCompleto;
    private LocalDate fechaRegistro;
    private boolean activo;
}
```

## Uso de Issue

Se creará Issues para las tareas pendientes de realizar por el equipo.  La persona del equipo que coja una issue deberá asignársela y una vez que se complete, deberá ser cerrada.


