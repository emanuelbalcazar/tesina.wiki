## Requisitos previos

* NodeJS 10.X o superior [Página de descarga](https://nodejs.org/es/)
* RabbitMQ [Página de descarga](https://bintray.com/rabbitmq/debian/rabbitmq-server)
* PostgreSQL [Página de descarga](https://www.postgresql.org/download/)
* AdonisJS [Página de descarga](https://adonisjs.com/)

## Preparación

### Configurar Google CSE

El sistema hace uso del buscador personalizado de Google, para ello deberá crear un buscador en [https://cse.google.com/cse/all](https://cse.google.com/cse/all).

Al crear un buscador, Google le brindará un ID de buscador único junto con su key necesarios para poder hacer uso del mismo desde llamadas http. Dichos datos deben ser incorporados en el .env de `search-engine` para poder ejecutar las búsquedas.

Al acceder a la configuración del buscador, podrá ver varios parámetros como el nombre, descripción, idioma, etc. Una configuración muy importante es incorporar los sitios web en donde se realizaran las búsquedas para que así se pueda pre-filtrar los resultados por sitios específicos.

![Google CSE Config](https://github.com/emanuelbalcazar/tesina/blob/master/documentacion/imagenes/google-cse-config.png)

Actualmente los sitios con los que se trabaja son:

* https://diariocronica.com.ar
* https://www.eldiarioweb.com
* https://www.diariojornada.com.ar
* https://www.elpatagonico.com
* https://www.elchubut.com.ar
* https://radio3cadenapatagonia.com.ar
* https://diariolaportada.com.ar
* https://www.red43.com.ar

### Configurar RabbitMQ

Las aplicaciones hacen uso de RabbitMQ para comunicarse entre si, para ello deberá realizar las siguientes configuraciones:

1. Crear el virtualhost `tesina` con el comando: `rabbitmqctl add_vhost tesina`
2. Verificar que efectivamente el virtualhost fue creado con: `rabbitmqctl list_vhosts`
3. Agregar el usuario de RabbitMQ por defecto al virtualhost con todos los permisos: `rabbitmqctl set_permissions -p tesina guest ".*" ".*" ".*"`

## Instalación

1. Clonar el proyecto `https://github.com/emanuelbalcazar/tesina.git`.
2. Moverse a la carpeta raiz del proyecto `cd tesina`.
3. Ejecutar el comando `./tesina.sh install` para instalar las dependencias de nodejs en todas las aplicaciones.

## Despliegue

1. Crear el archivo .env en las carpetas `server`, `search-engine` y `crawl-extractors`, utilizar el `.env.example` como ejemplo completando los datos indicados en cada ejemplo incluyendo los parametros de conexión a la base de datos, conexión a RabbitMQ y claves de Google CSE previamente obtenidas.
2. Ejecutar el comando `./tesina.sh migrate` para crear las tablas en la base de datos.
3. Ejecutar el comando `./tesina.sh seed` para cargar la base de datos con los datos iniciales necesarios para el funcionamiento de las aplicaciones.
4. Ejecutar el comando `npm start` en las carpetas `server`, `search-engine` y `crawl-extractors` para levantar cada aplicación.

## Verificación

Para verificar si las aplicaciones están ejecutando, acceda desde el navegador a las siguientes rutas por defecto de las aplicaciones para comprobar si su api rest se encuentra activa.

* Server `http://127.0.0.1:8000/`
* Search Engine `http://127.0.0.1:8001/api/`
* Crawl Extractors `http://127.0.0.1:8002/api/`

En cualquier caso, las aplicaciones mostraran un mensaje al comenzar su ejecución indicando que workers estan activos, esta es otra manera de verificar que las aplicaciones estan ejecutando y lograron conectarse a RabbitMQ.
