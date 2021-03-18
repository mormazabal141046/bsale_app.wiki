Bienvenido al Proyecto BSALE. En esta documentación podrás conocer la descripción, estructura y contenido del proyecto BSALE, el cual ha sido desarrollado bajo modelo cliente/servidor.




***
# Directorio
El directorio jerárquico del repositorio.


***


# Cliente
## _FrontEnd_
El desarrollo por el lado del **Cliente** ha sido realizado principalmente con **Javascript (Vanilla), HTML, CSS** y adicionalmente 03 Librerías externas (Animate CSS, Font Awesome, GoogleFonts) con el propósito de brindar características mas enriquecidas hacía la experiencia de usuario.

```
BSALE_APP
   /css/             --- Directorio donde se encuentra el archivo principal con los estilos CSS. 
   /img/             --- Directorio donde se alojan las imágenes.
   /js/              --- Directorio donde se encuentra el archivo Javascript utilizado para determinar y controlar las funcionales del aplicativo.
   index.html        --- Archivo principal del aplicativo que renderiza la interfaz para el usuario.
```


***
# Servidor
## _BackEnd_
El desarrollo por el lado del **Servidor** ha sido realizado con tecnología **NodeJS**, utilizando sus módulos de **_express, dotenv, mysql, swagger_**.
Estos módulos son instalados con el Administrador de Paquetes Node (NPM) a través de su linea de comando `npm install "nombre modulo"`.

### * Express
Módulo que permite agregar características exclusivas para la creación y modelado de un servidor API.
[Documentación Oficial ](https://expressjs.com/es/)

### * dotEnv
Módulo que permite establecer y cargar variables de entorno a utilizar en nuestro servidor. Lo anterior con objetivo de proteger credenciales sensibles para la conexión y comunicación del servidor hacia otros servicios.
[Documentación Oficial ](https://www.npmjs.com/package/dotenv)

### * Mysql
Módulo que permite crear la conexión y comunicación hacia bases de datos tipo MySql.
[Documentación Oficial ](https://www.npmjs.com/package/mysql)

### * Swagger
Módulo que permite documentar los recursos que posee una API REST a través de una interfaz.
[Documentación Oficial ](https://swagger.io/docs/specification/about/)


