Para facilitar el manejo de comandos, se incluyo un script llamado `tesina.sh` en la raiz del proyecto, dicho script agrupa una serie de comandos de utilidad necesarios para facilitar la instalación y el uso del sistema.
Los comandos disponibles son:

* `./tesina.sh install` - instala las dependencias npm de todas las aplicaciones.
* `./tesina.sh migrate` - crea las tablas en la base de datos segun esten configurados en `server/database/migrations`.
* `./tesina.sh seed` - carga los datos iniciales en la base de datos para el setup iniciar del sistema.
* `./tesina.sh config` - muestra en la linea de comandos las opciones disponibles de configuración del sistema, como periodicidad del planificador, cantidad de request limite a Google, cantidad de workers disponibles, etc.
