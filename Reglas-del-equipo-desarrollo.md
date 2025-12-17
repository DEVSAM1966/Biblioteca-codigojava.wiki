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

