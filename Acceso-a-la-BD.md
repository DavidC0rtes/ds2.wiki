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
También pueden usar la db que quieran por si forman otra de prueba en localhost o en algún otro lado, [hay muchas más opciones](https://typeorm.io/#/using-ormconfig/using-environment-variables) que uno le puede pasar.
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
# Crear una entidad (tabla)
Las entidades van dentro de `src/api/entity`, es un archivo por cada entidad y su nombre empieza en mayúsculas. Los ejemplos de https://github.com/typeorm/javascript-example son bastante claros, algo que a mí no me pareció tan claro son los campos que son llaves foráneas, en el caso de la tabla usuarios:
```javascript
...
columns: {
   id: {...},
   activo: {...}
},
relations: {
   id_info: {...},
   id_rol: {...}
}
...
```
Es decir, los campos que no son llaves foráneas van en `columns` los que sí son van en `relations`.
[Link al diagrama relacional](https://dbdiagram.io/d/604c115bfcdcb6230b23eff7)