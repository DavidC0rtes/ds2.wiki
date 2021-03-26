# Credenciales de acceso
En esta parte explico lo que hace `src/api/db.js` para que todos estemos en la misma página.
Como en el proyecto anterior la manera que me parece más comoda y conveniente es un archivo dónde se tengan los datos de acceso, este archivo es secreto y no se sube al repositorio.

1. Crean un archivo llamado `.env` en la raíz del proyecto, es decir sin entrar a ninguna carpeta.
```
TYPEORM_CONNECTION=postgres
TYPEORM_URL=esta parte la encuentran en heroku, todos tienen acceso.
TYPEORM_DRIVER_EXTRA={"ssl":"no-verify"}
```



