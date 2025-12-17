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

## Nomenclatura de archivos

- Usamos kebab-case para los nombres de archivo: palabra-palabra-palabra.

- No se utilizan letras mayúsculas.
    
- Antes de la extensión del archivo, indicamos qué tipo de archivo es (normalmente según la carpeta a la que pertenece).

## Ejemplo

Un archivo que contiene una función de utilidad para validar correos electrónicos se llamaría:

```bash
validate-email.utility.ts
```

## Uso de Issue

Se creará Issues para las tareas pendientes de realizar por el equipo.  La persona del equipo que coja una issue deberá asignarsela y una vez que se complete, deberá ser cerrada.


