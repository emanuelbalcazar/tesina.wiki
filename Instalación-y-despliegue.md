## Requisitos previos

* NodeJS 10.X o superior [Página de descarga](https://nodejs.org/es/)
* RabbitMQ [Página de descarga](https://bintray.com/rabbitmq/debian/rabbitmq-server)
* PostgreSQL [Página de descarga](https://www.postgresql.org/download/)
* AdonisJS [Página de descarga](https://adonisjs.com/)

## Instalación

1. Clonar el proyecto `https://github.com/emanuelbalcazar/tesina.git`.
2. Moverse a la carpeta raiz del proyecto `cd tesina`.
3. Ejecutar `npm install` en las carpetas `server`, `search-engine` y `crawl-extractors`.

## Despliegue

1. Crear el archivo .env en las carpetas `server`, `search-engine` y `crawl-extractors`, utilizar el `.env.example` como ejemplo completando los datos indicados en cada ejemplo incluyendo los parametros de conexión a la base de datos.
2. Ejecutar el comando `./tesina.sh install` para instalar las dependencias de nodejs en todas las aplicaciones.
3. Ejecutar el comando `./tesina.sh migrate` para crear las tablas en la base de datos.
4. Ejecutar el comando `./tesina.sh seed` para cargar la base de datos con los datos iniciales necesarios para el funcionamiento de las aplicaciones.
