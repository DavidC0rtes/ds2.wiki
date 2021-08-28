# Credenciales de acceso
En esta parte explico lo que hace `src/api/db.js` para que todos estemos en la misma página.
Como en el proyecto anterior, la manera que me parece más cómoda y conveniente es un archivo dónde se tengan los datos de acceso, este archivo es secreto y no se sube al repositorio.

Crean un archivo llamado `ormconfig.yml` en la raíz del proyecto, es decir sin entrar a ninguna carpeta, que contenga esto:
```yaml
local:
    type: 'postgres'
    url: 'postgres://user:password@localhost/nombre-base-de-datos'
    synchronize: true
    entities: ['./entity/*.js']

produccion:
    type: 'postgres'
    url: 'ver heroku'
    ssl: 'no-verify'
    entities: ['./entity/*.js']

pruebas:
    name: "pruebas"
    type: 'postgres'
    url: 'ver heroku'
    ssl: 'no-verify'
    entities: ['./entity/*.js']
    synchronize: true
```
## ¿Por qué?
Para adaptar el proyecto a un ambiente de pruebas (dado el caso que nos las pidan), lo mejor es tener una bd a parte de pruebas para no tocar los datos en prod. Sin embargo, typeorm no soporta la definición de múltiples conexiones en un `.env` pero si en otros archivos de configuración, probé varios y el que me pareció más entendible fue el de arriba.

No solo es útil para pruebas, también sirve para cambiar rápidamente entre bds, simplemente abren el archivo `/utils/config.js`
```javascript
const ConnectionNameHash = {
    'test': 'local', // npm test
    'production': 'default', // npm start 
    'development': 'local', // npm run dev, si quieren usar la db en heroku, cambiar local por produccion
}
```
`ConnectionNameHash` mapea ambientes de node a nombres de conexión que typeorm usará:
- Si el proyecto se ejecuta con `npm start` typeorm buscará la conexión de nombre `default`, nunca hagan esto cuando esten desarrollando.
- Si el proyecto se ejecuta con `npm run dev` typeorm buscará la conexión con nombre `local` o `produccion` depende lo que tengan.
- Si el proyecto se ejecuta con `npm test` busca una conexión con nombre local.


# Probar la conexión
`npm run dev` dentro de `api/`, si todo sale bien aparece el mensaje "API corriendo en el puerto 3001"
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

Las llaves foráneas se implementan de acuerdo a la relación, typeorm soporta uno-a-uno, uno-a-muchos/muchos-a-uno y muchos-a-muchos, todas se definen de manera similar, consistiendo de un objetivo ("target"), siendo este la tabla al otro lado de la relación, un tipo ("one-to-one", "one-to-many/many-to-one", "many-to-many"), y dependiendo de la relación, un joinColumn/joinTable, la cual contiene las llaves foráneas y un inverso de la relación ("inverseSide").

Uno-a-uno:
La mas simple, solo es especificar el objetivo, el tipo y el joinColumn en la entidad que tiene la llave foránea, ejemplo con las entidades Usuarios.js e Informacion_personal.js:
```javascript
...
relations: {
   id_info: {
       target: "Informacion_personal", // el nombre de la tabla información personal en la base de datos
       type: "one-to-one",
       joinColumn: true // la columna con la llave foránea que referencia a la id en la tabla objetivo
   }
}
...
```
Desde el lado de la entidad Informacion_personal.js se vería así:
```javascript
...
relations: {
   id_info: {
       target: "Usuarios", // el nombre de la tabla usuarios en la base de datos
       type: "one-to-one" 
   }
}
...
```
El joinColumn solo va definido en una de las entidades en la relación, la que contiene la llave foránea.

Uno-a-muchos/Muchos-a-uno:
Ambas se usan, es decir, si una entidad es de un tipo la otra entidad es del tipo opuesto, ejemplo con Usuarios.js y Factura.js
Desde el lado de Usuarios:
```javascript
...
relations: {
    factura: {
        target: "Facturas",  // Nombre de la tabla objetivo en la base de datos
        type: "one-to-many", //Tipo de la relacion
        inverseSide: "Usuarios" //Nombre de la tabla al lado opuesto de la relación, es igual al "target" en Factura.js
    }
}
...
```
En Factura.js:
```javascript
...
relations: {
    usuario: {
        target: "Usuarios",  // Nombre de la tabla objetivo en la base de datos
        type: "many-to-one", //Tipo de la relacion, notese que es la opuesta a la definida en Usuarios.js
        joinColumn: true // La columna con la llave foránea que referencia a la tabla objetivo.
    }
}
...
```
Muchos-a-muchos: 
Se define una joinTable dentro de la cual van las joinColumns, ejemplo con Categorias.js y Sedes.js:
```javascript
...
relations: {
    sede: {
        target: "sede", 
        type: "many-to-many",
        joinTable: {                     //Tabla que relaciona ambas entidades
            name: "categoria_sede",      
            joinColumn: {               //Columna que referencia a la tabla categorias
                name: "id_categoria"   
            },
            inverseJoinColumn: {       //Columna que referencia a la tabla sedes
                name: "id_sede"
            },
        },
        inverseSide: "categorias"
    }
}
...
```
En sedes:
```javascript
...
relations: {
    categoria: {
        target: "categorias", 
        type: "many-to-many",    
        joinColumn: {               //Columna que referencia a la tabla categorias
            name: "id_sede"   
        },
        inverseSide: "sedes"
    }
}
...
```
Notese que se puede definir un nombre a la joinColumn, esto evita los nombres raros generados por defecto. También se pueden añadir otras propiedades a la relación tales como nullable, cascade, etc.