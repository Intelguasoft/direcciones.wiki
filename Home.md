# DireccionesApp - Back-end server

Para desarrollar nuestra aplicación utilizaremos como _back-end_ **NodeJS** utilizando **Express** como _Infraestructura web rápida, minimalista y flexible para **Node.js**_

Todo el desarrollo se llevara a cabo utilizando [TypeScript](http://www.typescriptlang.org/#download-links) en su version 3.4.5

## Comenzemos:

Lo primero que debemos tener en cuenta es la estructura de carpetas que formaran nuestra app, por el momento es la siguiente, puede que en algun momento se agrege o actualice, razon alguna para simpre estar pendiente de esta sección:

```bash
<root-dir>  # Carpeta raíz del proyecto, en nuestro caso la carpeta se llama 'direcciones'
    |--src/  # Carpeta en la que esta todo el codigo fuente en TS
    |    |--index.ts  # Punto de entrada de la aplicación
    |    |--server/ # Carpeta para la creación y configuración del servidor
    |    |    |--Server.ts
    |    |--config/  # Carpeta para la configuración de la app
    |    |    |--config.ts
    |    |--models/  # Carpeta para los modelos de datos
    |    |    |--<model-1>.ts
    |    |    |--<model-2>.ts
    |    |    |--<model-3>.ts
    |    |    |--<model-n>.ts
    |    |--routes/  # Carpeta para las rutas o controladores
    |    |    |--index.ts
    |    |    |--<route-1>.ts
    |    |    |--<route-2>.ts
    |    |    |--<route-n>.ts
    |
    |--package.json # Configuración de NodeJS por medio de NPM
    |--tsconfig.js # Configuración de TypeScript

```