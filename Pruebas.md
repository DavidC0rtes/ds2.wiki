En caso de que nos pidan pruebas, adapté un poco el proyecto, creé una carpeta dentro del backend llamada `tests` para contener todo lo relacionado a pruebas del backend, si hacemos pruebas del front-end estas tendrían que estar dentro de `front`

# Generalidades
Para hacer las pruebas escogí [jest](https://jestjs.io/) y [supertest](https://github.com/visionmedia/supertest#readme), porque la sintaxis me parece entendible :man_shrugging: , voy a explicar un poco la sintaxis del test que hice y ojalá sirva para los demás si nos toca hacer
```javascript
const typeorm = require('typeorm')
const supertest = require('supertest')
const app = require('../app')
const User = require('../entity/Usuarios')
const bcrypt = require('bcrypt')
const config = require('../utils/config')

const api = supertest(app) // <-- importante
let control = null 
```

Esta función `beforeAll`, es lo primero que se ejecuta y pues por lo general se hace para 
limpiar la bd antes de que empiecen los tests, o en este caso, hacer la conexión.
```javascript 
beforeAll(async () => {
    // Por alguna razón toca crear la conexión acá, así en app.js la hayamos creado :man_shrugging: 
    await typeorm.createConnection(config.DBNAME)
    control = require('../controllers/Control')
})
```

El bloque `describe` agrupa tests, lo ideal es que agrupe tests que sucedan en un mismo escenario, o que prueben cosas parecidas.
```javascript
describe('cuando hay inicialmente un usuario en la db', () => {
    // la palabra clave 'test' define un test...
    test('un usuario mal hecho devuelve http 400', async () => {
        const invalidUser = {
            username: 'bad',
            password: '42'
        }
        
       // Simulamos una petición POST a /api/users y se le envía
       // el objeto invalidUser como cuerpo de la petición.
        await api
            .post('/api/users')
            .send(invalidUser)
            .expect(400) // Al finalizar la petición jest espera que el servidor devuelva un error http 400
    })
})
```

Al finalizar de correr todos los tests
```javascript
afterAll(async () => {
    await typeorm.getConnection(config.DBNAME).close()
})
```
Jest tiene un montón de funciones más, las pueden revisar en los docs. 

Ahora mismo, hay un problema que no he logrado solucionar, si corren el proyecto con `npm test` se darán cuenta, tampoco entiendo por qué tenemos que volver a especificar la conexión, es probable que ambos estén relacionados. 

