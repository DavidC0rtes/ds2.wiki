# Credenciales de acceso
En esta parte explico lo que hace `src/api/db.js` para que todos estemos en la misma página.
Como en el proyecto anterior, la manera que me parece más cómoda y conveniente es un archivo dónde se tengan los datos de acceso, este archivo es secreto y no se sube al repositorio.

Crean un archivo llamado `.env` en la raíz del proyecto, es decir sin entrar a ninguna carpeta, que contenga esto:
```javascript
TYPEORM_CONNECTION=postgres
TYPEORM_URL=esta parte la encuentran en heroku, todos tienen acceso.
TYPEORM_DRIVER_EXTRA={"ssl":"no-verify"}
TYPEORM_ENTITIES=src/api/entity/*.js // Directorio donde van a estar las entidades (tablas) del proyecto.
TYPEORM_SYNCHRONIZE=true // Crea todas las entidades si no existen en la BD al momento de conectarse.
```
# Probar la conexión
```javascript
const typeorm = require('typeorm') // importar typeorm
// Función asíncrona para probar la conexión
const foo = async () => {
  const connection = await typeorm.createConnection() // acá typeorm lee lo que está en .env
  console.log(typeorm.getConnection()) // si todo sale bien esto imprime varias cosas
}
foo()
```




