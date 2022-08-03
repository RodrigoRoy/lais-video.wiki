## Contexto

Para modificar el proyecto es necesario usar Javascript. Se emplea Node, MongoDB, Express y Vue como stack para el desarrollo. El proyecto originalmente fue creado usando vue-cli, por lo que muchas pre-configuraciones fueron establecidas de esta manera.

## Ejecutar modo de desarrollo

Instalar dependencias (si no se ha hecho):

```sh
npm install
```

Ejecutar entorno de desarrollo

```sh
npm run dev
```

La versión de desarrollo se ejecutará en: ```http://localhost:8080/lais-video```

```localhost``` puede ser la IP donde se ejecuta el proyecto. ```8080``` es el primer puerto libre que se ocupa por default, 8081 si el anterior está ocupado y así sucesivamente. ```lais-video``` es el subdirectorio (publicPath) configurado en vue.config.js

## Compilación

Después de realizar cambios y/o pruebas, se compila con:

```sh
npm run build
```

Al concluir, el directorio `/dist` contendrá la versión compilada del front-end, lista para copiarse a un servidor web como Apache o Nginx.

## Producción

El back-end del proyecto requiere ejecutarse como un proceso que está a la espera de consultas del API. Una manera fácil es usando `forever`:

```sh
forever start ruta/a/directorio/dev-server/index.mjs
```