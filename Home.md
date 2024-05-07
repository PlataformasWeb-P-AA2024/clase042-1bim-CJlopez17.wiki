# Instalación de CouchDB através de comando clásico y através de Docker. 
## Instalación a través de comando clásico
Mediante la documentación dad por la pagina [DevOps Tutorials - VegaStack](https://vegastack.com/tutorials/how-to-install-couchdb-on-ubuntu-22-04/), pudimos dar instalación a la base datos CouchDB usando los siguientes comando que son necesario: 
### Actualizar el sistema 
Este paso es necesario para tener al dia nuestro sistema para así evitar posibles errores.
#### Comando
`sudo apt update`
### Instalación de las dependencias
Para poder instalar el CouchDB primero es necesario instalar las dependencias. 
#### Comando
`sudo apt install -y curl apt-transport-https gnupg`
### Habilitación del repositorio CouchDB
Ahora habilitaremos el repositorio de CouchDB e importaremos la clave GPG 
#### Comando 
`curl https://couchdb.apache.org/repo/keys.asc | gpg --dearmor | sudo tee /usr/share/keyrings/couchdb-archive-keyring.gpg >/dev/null 2>&1`
### Instalar CouchDB
Una vez hayamos realizado todos estos pasos instalaremos el CouchDB
#### Comando 
`sudo apt install -y couchdb`
Una ves realizado este paso tendremos que configurar la contraseña y para poder acceder. 
### Verificación
Si todo salió bien podemos ejecutar le siguiente comando:
`curl http://127.0.0.1:5984/
si obtenemos la siguiente salida es que todo esta yendo bien:
`Output
{
  "couchdb":"Welcome",
  "version":"3.2.2",
  "git_sha":"ff0feea20",
  "uuid":"4589130c33b0dae4c166330463542ad4",
  "features":[
    "access-ready",
    "partitioned",
    "pluggable-storage-engines",
    "reshard",
    "scheduler"
  ],
  "vendor":{
    "name":"The Apache Software Foundation"
  }
}`