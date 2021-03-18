Bienvenido al Proyecto BSALE. En esta documentación podrás conocer la descripción, estructura y contenido del proyecto BSALE, el cual ha sido desarrollado bajo modelo cliente/servidor.




***
# Directorio
El directorio jerárquico del repositorio.


```
BSALE_APP
   /css/             --- Directorio donde se encuentra el archivo principal con los estilos CSS. 
   /img/             --- Directorio donde se alojan las imágenes.
   /js/              --- Directorio donde se encuentra el archivo Javascript utilizado para determinar y controlar las funcionales del aplicativo.
   /server/              --- Directorio Principal donde se encuentran todos los directorios y archivos del servidor.
       /api-docs/        --- Directorio donde se aloja el archivo (.json) que maneja la documentación de la API.
       /db/              --- Directorio donde se encuentra el archivo Javascript utilizado para establecer la conexión hacia la base de datos mysql.
       /routes/          --- Directorio donde se encuentra el archivo Javascript utilizado para configurar y establecer las rutas http, que permiten la 
                             obtención y transformación de la data que retorna desde la base de datos.
       index.js          --- Archivo principal donde se levanta e inicializa el servidor.
   index.html        --- Archivo principal del aplicativo que renderiza la interfaz para el usuario.
   .gitignore        --- Archivo de Git en donde se especifican los directorios y/o archivos que no serán considerados para subir al repositorio cloud.
   .env              --- Archivo que almacena las Variables de Entorno
   package-lock.json --- Archivo que contiene el árbol y versiones de las dependencias que son requeridos por nuestro servidor.
   package.json      --- Archivo que contiene las dependencias y script que son requeridos por nuestro servidor.

```

***



# 🏡 Cliente
## _FrontEnd_
El desarrollo por el lado del **Cliente** ha sido realizado principalmente con **Javascript (Vanilla), HTML, CSS** y adicionalmente 03 Librerías externas (Animate CSS, Font Awesome, GoogleFonts) con el propósito de brindar características mas enriquecidas hacía la experiencia de usuario.

📂**Directorio**

```
BSALE_APP
   /css/             --- Directorio donde se encuentra el archivo principal con los estilos CSS. 
   /img/             --- Directorio donde se alojan las imágenes.
   /js/              --- Directorio donde se encuentra el archivo Javascript utilizado para determinar y controlar las funcionales del aplicativo.
   index.html        --- Archivo principal del aplicativo que renderiza la interfaz para el usuario.


```
 📄 **Configuración Interfaz** `Archivo /bsale_app/index.html`

En este archivo se encuentra la estructura HTML que es renderizada mediante el navegador para ser visualizada por el Usuario, además de la importación de Librerías externas.



 📄 **Configuración Apariencia y Diseño CSS** `Archivo /bsale_app/css/style.css`

En este archivo se define la mayor apariencia gráfica de nuestra App. Aquí se especifica el diseño de color, tamaño, posición y comportamiento de los elementos definidos en la estructura HTML. Gran parte de la distribución de elementos, han sido procesados bajo las propiedades `flexbox`.

_**Extracto de código CSS**_
```css
*{
    padding: 0;
    margin: 0;
    box-sizing: border-box;
    font-family: 'Montserrat', sans-serif;
    overflow: hidden;
}
.container{
    width: 100%;
    /* height: 100%; */
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    align-content: center;
}
.bar-header{
    position: fixed;
    top: 0;
    width: 100%;
    height: 50px;
    display: flex;
    flex-direction: row;
    justify-content: space-between;
    align-items: center;
    align-content: center;
    padding: 0px 15px;
    background: #f5f5f5;
}
.logo{
    display: flex;
    flex-direction: row;
    justify-content: space-between;
    align-items: center;
    align-content: center;
}
```




 📄 **Configuración Funcionalidades App** `Archivo /bsale_app/js/app.js`

En este archivo se encuentran las funcionalidades principales de la App. Aquí están desarrolladas las funciones (Javascript Vanilla) tales para consumir nuestra API y desplegar los datos hacia la interfaz.

**Capturando el Evento Click en Botón Buscar**

_**Extracto de código 1**_
```javascript
const btn_search = document.querySelector("#searchItems")
btn_search.addEventListener('click', (event)=>{
event.preventDefault();
const search = document.querySelector("#input_search");
    // Si el input donde se ingresa el texto de busqueda esta vacio, El sistema alertará un mensaje.
    if(search.value == ""){
        alert('Debe Ingresar algun texto para realizar la Busqueda');
        search.focus();
        return;
    }
    select_categories.value ="";
    loadData();
    fetch(url+'api/products/'+search.value,{
        method:"GET",
        headers: headers_http
    }).then((resp) =>{
        return resp.json();
    }).then((data) => {
        showProducts(data);
        search.value="";
    }).catch((error)=>{
        console.log("Error",error)
    });
})
```




***
# 💻 Servidor
## _BackEnd_
El desarrollo por el lado del **Servidor** ha sido realizado con tecnología **NodeJS**, utilizando sus módulos de **_express, dotenv, mysql, swagger_**.
Estos módulos son instalados con el Administrador de Paquetes Node (NPM) a través de su linea de comando `npm install "nombre modulo"`.

* **Express**: 
Módulo que permite agregar características exclusivas para la creación y modelado de un servidor API.
[Documentación Oficial ](https://expressjs.com/es/)

* **dotEnv**: 
Módulo que permite establecer y cargar variables de entorno a utilizar en nuestro servidor. Lo anterior con objetivo de proteger credenciales sensibles para la conexión y comunicación del servidor hacia otros servicios.
[Documentación Oficial ](https://www.npmjs.com/package/dotenv)

* **Mysql**: 
Módulo que permite crear la conexión y comunicación hacia bases de datos tipo MySql.
[Documentación Oficial ](https://www.npmjs.com/package/mysql)

* **Swagger**: 
Módulo que permite documentar los recursos que posee una API REST a través de una interfaz.
[Documentación Oficial ](https://swagger.io/docs/specification/about/)



📂 **Directorio**
```
BSALE_APP
   /server/            --- Directorio Principal donde se encuentran todos los directorios y archivos del servidor.
     /api-docs/        --- Directorio donde se aloja el archivo (.json) que maneja la documentación de la API.
     /db/              --- Directorio donde se encuentra el archivo Javascript utilizado para establecer la conexión hacia la base de datos mysql.
     /routes/          --- Directorio donde se encuentra el archivo Javascript utilizado para configurar y establecer las rutas http, que permiten la 
                           obtención y transformación de la data que retorna desde la base de datos.
     index.js          --- Archivo principal donde se levanta e inicializa el servidor. 
```



 📄 **Configuración Servidor** `Archivo /server/index.js`

Se encarga de levantar el servidor. Aquí se han aplicado configuraciones básicas las cuales son:
* **Middleware**, quien se encarga de analizar las peticiones antes de ejecutarlas. Por ejemplo, si no existe una ruta en particular, podemos retornar lo que se estime relevante hacia el cliente (Ej. Error 404, Ruta no encontrada).
*  **Router**, mediante el enrutador, podemos definir cuales serán las rutas disponibles y las que puede acceder el cliente (Ej. www.dominio.cl/productos).
* **Puerto**, el puerto puede ser definido por el servicio donde subiremos nuestro App, sin embargo, en caso de que exista un conflicto se define un puerto alternativo 3005.



```javascript
const express = require("express");
const app = express();
const path = require('path');
const swaggerUI = require('swagger-ui-express')
const swaggerDoc = require(__dirname +"/api-docs/api.json")
const router = require(path.join(__dirname+'/routes/index'));

// Configuraciones
app.set('port', process.env.PORT || 3005);
app.set('json spaces',2)
app.use(express.json());
app.use(express.urlencoded({extended: false}))


// Se establece una ruta estatica para renderizar pagina de inicio 
app.use(express.static(process.cwd()));

// Routes API
app.use('/api', router);
app.use('/api-docs', swaggerUI.serve, swaggerUI.setup(swaggerDoc))

// Middleware
app.use((req, res, next) => {
  res.status(404).send("404 No Encontrado");
  });

// Servidor Iniciado
app.listen(app.get('port'), () => {
    console.log(`Servidor BSALE http://localhost:${app.get('port')}`);
});
```



 📄 **Configuración Rutas** `Archivo server/routes/index.js`

Se encarga de manejar las rutas y peticiones HTTP configuradas para nuestra App.

_**Extracto de código 1**_

Aquí una petición simple de tipo `GET` a la ruta `www.dominio.cl/products`. Dentro de la función se realiza la `query `que consulta a la base de datos.
```javascript
// Consultas a Productos 

// Todos los productos
router.get('/products',(req,res)=>{
    const sql = 'SELECT p.*, c.id AS id_category, c.name AS category FROM category c INNER JOIN product p ON c.id = p.category';
    mysql.query(sql, (error, results)=>{
        if(error) throw error
        if(results.length > 0){
            res.json(results);
        }else{
            res.json([])
        }
    })
})
```

_**Extracto de código 2**_

Aquí una petición con "parámetro" de tipo `GET` a la ruta `www.dominio.cl//products/categories/`. Mediante la variable `:id` definida en la ruta o Url, podemos extraer el valor que nos permitirá aplicar un filtro en el resultado de los datos a obtener. Dentro de la función se realiza la `query `que consulta a la base de datos.

```javascript
// Buscar productos por categoria
router.get('/products/categories/:id',(req,res)=>{
    const {id} = req.params;
    let add_query="";
    if(id && id > 0){
        add_query =  `WHERE c.id = ${id}`;
    }
    const sql = `SELECT p.*, c.id AS id_category, c.name AS category FROM category c INNER JOIN product p ON (c.id = p.category) ${add_query}`;
    mysql.query(sql, (error, results)=>{
        if(error) throw error
        if(results.length > 0){
            res.json(results);
        }else{
            res.json([])
        }
    })
})
```



 📄 **Configuración Conexión Base de Datos** `Archivo server/db/conection.js`

Este archivo es importado en las Rutas (`/server/routes/index.js`). Se encarga de configurar la conexión y comunicación hacia la base de datos Mysql. Para llevar a cabo lo anterior, se han protegido las credenciales de acceso a través de Variables de entorno definidas en el archivo `.env` ubicado en la raíz del proyecto `bsale_app/`. 

_**Extracto de código 1**_

```javascript
const mysql = require('mysql');
require('dotenv').config()


const connection = mysql.createConnection({
    host: process.env.HOST,
    user: process.env.USER_DB,
    password: process.env.PASSWORD_DB,
    database: process.env.DB_NAME,
});

connection.connect(error=>{
    if(error) throw error;
    console.log("Conexion a Base de Datos Correctamente!")
});

module.exports = connection;
```



 📄 **Configuración Documentación API** `Archivo server/api-docs/api.json`

Se encarga de configurar la documentación de la API REST y en donde están incluidas las rutas que maneja nuestro servidor. Este archivo permite especificar los requisitos de una Ruta, así como establecer la "data respuesta" que retornará, códigos http, tipo de datos, formato y estructura de la respuesta de datos, etc. El módulo de Swagger utiliza este archivo para luego generar una interfaz de usuario que permite interactuar/testear la API.

_**Animación de Ejemplo**_
![](https://www.itdo.com/blog/content/images/2019/08/swagger-default-sandbox-error-handling.gif)

Para mayor información apoyarse en la [Documentación Oficial ](https://swagger.io/specification/)




# Deploy
El Deploy de la aplicación debe ser ejecutado en un entorno con ejecución de NodeJS. Lo anterior es requerido debido a que el desarrollo del Servidor necesita instalar los módulos especificados _(dependencies)_ en el archivo **`package.json`** e inicializar el servicio del mismo.

```json
{
  "name": "bsale_app-master",
  "version": "1.0.0",
  "description": "Ejercicio BSALE",
  "main": "./server/index.js",
  "scripts": {
    "start": "node ./server/index.js",
    "dev": "nodemon ./server/index.js"
  },
  "author": "Mauricio Ormazabal",
  "license": "ISC",
  "devDependencies": {
    "nodemon": "^2.0.7"
  },
  "dependencies": {
    "dotenv": "^8.2.0",
    "express": "^4.17.1",
    "mysql": "^2.18.1",
    "swagger-ui-express": "^4.1.6"
  }
}
```




# Ambiente de Desarrollo
Este ambiente puede ser ejecutado mediante NPM bajo la configuración de scripts **"`dev`"** de nuestro archivo **`package.json`**.

```sh
npm run dev
```

