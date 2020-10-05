## Requisitos previos

* NodeJS 10.X o superior [Página de descarga](https://nodejs.org/es/)
* RabbitMQ [Página de descarga](https://bintray.com/rabbitmq/debian/rabbitmq-server)
* PostgreSQL [Página de descarga](https://www.postgresql.org/download/)

## Instalación

1. Clonar el proyecto `https://github.com/emanuelbalcazar/tesina.git`.
2. Moverse a la carpeta raiz del proyecto `cd tesina`.
3. Ejecutar `npm install` en las carpetas `server`, `search-engine` y `crawl-extractors`.

## Despliegue

1. Crear el archivo .env en las carpetas `server`, `search-engine` y `crawl-extractors`, utilizar el `.env.example` como ejemplo completando los datos indicados en cada ejemplo.
2. Ejecutar el comando `npm start` en cada una de las carpetas `server`, `search-engine` y `crawl-extractors` para levantar las aplicaciones.
3. Para comprobar si esta todo ejecutándose acceda a los puertos por defecto 8000, 8001 y 8002 para comprobar el estado.