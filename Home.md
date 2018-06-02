# Android-CI
Guía para montar un entorno de integración continua para Android sobre [Docker](https://www.docker.com/).

## Introducción
En está guía se dará una explicación práctica para, desde cero, montar un entorno de integración continúa para Android con [Jenkins](https://jenkins.io/). 

La tarea a ejecutar realizará los siguientes pasos:

* Descargar el código fuente desde un repositorio de GitHub.
* Aumentar la versión del ejecutable y compilar la aplicación.
* Chequeo estático del código fuente con [SonarQube](https://www.sonarqube.org/).
* Firma del APK generado.
* Subida del APK a Google Play en el canal alpha.
* Envío de emails al equipo de desarrollo notificando el estado de la tarea de Jenkins.
* Si todo lo anterior ha ido bien, push de nuevo a GitHub para actualizar la versión.

### AVISO
Está guía no pretende ser la mejor manera de montar un servidor de integración. Sólo es una explicación resultado de los problemas que me he ido encontrando al montarlo y cómo los he solventado. Estoy seguro de que hay mil formas mejores de hacerlo.

Usa el código o los comandos que aquí aparecen bajo tu responsabilidad. No me hago responsable de cualquier daño que pueda causar en tu aplicación o código fuente.

## Entorno
Trabajaremos sobre contenedores Docker, lo que nos permitirá tener un entorno funcionando rápidamente y con pocos pasos. No es objeto de esta guía explicar el manejo de Docker y sólo veremos los comandos básicos que nos permitirán tener los contenedores corriendo.

Nuestro entorno de trabajo contará con los siguientes contenedores:
* Jenkins: Servidor de integración continua.
* SonarQube: Encargado del análisis estático del código.
* [PostgreSQL](https://www.postgresql.org/) : Base de datos para almacenar los resultados de Sonarqube
* Servidor SMTP: Servidor de correo para enviar las notificaciones.
* [Nginx](http://nginx.org/): Proxy para redirigir las peticiones al resto de contenedores.

### Instalación
Utilizaremos la versión [Community de Docker](https://www.docker.com/community-edition). Únicamente, reseñar que debemos darle por lo menos 4GiB de RAM, ya que solamente con los [requisitos de Sonarqube](https://docs.sonarqube.org/display/SONAR/Requirements) necesitaremos 2GiB para funcionar más 1GiB libre. Podemos saber los recursos que se están consumiendo a través del comando:

`docker stats`

Podemos configurar la cantidad de memoria disponible para Docker en `Settings > Advanced > Memory`. Obviamente, cuantos más recursos podamos dejar disponibles para Docker, mejor.

También tenemos que compartir con Docker la unidad desde la que vayamos a levantar los contenedores para que se puedan montar correctamente los volúmenes de nuestras aplicaciones. Esto lo haremos desde `Settings > Shared Drives`.

### docker-compose
Levantaremos todos los contenedores docker con un único comando. Desde la línea de comandos, situándonos en la carpeta docker, ejecutaremos:

`docker-compose up -d`

Con esto, se descargarán las imágenes necesarias, se crearán los contenedores y se lanzarán las distintas aplicaciones. Además, se descargará el [SDK de android](https://developer.android.com/studio/) y las build-tools necesarias para compilar el proyecto, además de aceptar las distintas licencias de estas.
Todo el compose se basa en el fichero creado por [galexandre](https://github.com/galexandre) y que puedes encontrar en su [repositorio de GitHub](https://github.com/galexandre/docker-jenkins-sonarqube). Este monta los contenedores de Jenkins y de SonarQube. Se le ha agregado parte del Dockerfile de [AckeeDevOps](https://github.com/AckeeDevOps/jenkins-android-docker-slave/blob/master/Dockerfile) que instala el SDK de Android y las build-tools. También se utiliza el docker-compose del servidor SMTP de [namsi](https://github.com/namshi/docker-smtp).

Por último, se le asigna una ip fija a cada uno de los contenedores para luego poder hacer referencia a ellos fácilmente desde Jenkins. Podemos ver, entre otra información, la ip de cada contenedor con el comando:

`docker inspect [NOMBRE_DOCKER]`

#### Nginx (opcional)
Utilizaremos nginx como proxy inverso para redirigir nuestras peticiones a Jenkins o Sonarqube sin tener que exponer los puertos de estas aplicaciones. La idea es tener en nuestro dominio expuestos Únicamente los puertos 80 para las peticiones http y 443 para https y que las peticiones que entren por /jenkins vayan al puerto 8080 y las que entren por /sonarqube al 9000.

También montaremos un volumen que enlace con el fichero docker/nginx/nginx.conf con el fichero de configuración de nginx, con lo que no hará falta entrar al contenedor para modificar su configuración.

`volumes:  - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro`

#### SMTP (opcional)
Crearemos un servidor SMTP para el envío de correos electrónicos al equipo de desarrollo para notificarles el estado de la ejecución de la tarea de Jenkins. Simplemente configuraremos el servidor para que haga uso del puerto 25. 

Podemos ver más opciones de configuración en el repositorio original de [namsi](https://github.com/namshi/docker-smtp)
#### Sonarqube
SonarQube nos permitirá realizar un análisis del código en busca de posibles fuentes de bugs, duplicidades, código innecesario, etc. 

Configuraremos SonarQube en el puerto 9000 y levantará también un contenedor de PostgreSQL necesario para guardar los datos de los análisis realizados.

#### Jenkins
Por último, tendremos un contenedor Jenkins configurado en el puerto 8080 para realizar la tarea de descarga y compilación del código fuente y firma y publicación del APK generado.

En el fichero /docker/jenkins/Dockerfile indicamos el war de Jenkins que se va a descargar, indicado en la línea 37 en la varíable `JENKINS_VERSION`. Si queremos modificar la versión a descargar, podemos ir a la [página de descarga](https://jenkins.io/download/) oficial y seleccionar la que queramos. Si cambiamos la versión, debemos cambiar también el parámetro `JENKINS_SHA` definido en este mismo fichero. Tendremos que calcular el SHA del war, para lo cual podemos hacer uso de la herramienta [File Checksum Integrity Verifier](https://www.microsoft.com/en-us/download/details.aspx?id=11533) de Microsoft. Descargamos la herramienta y el war y ejecutamos el siguiente comando para obtener su hash:

`fciv -sha1 [FILE_NAME]`

También en el fichero Dockerfile podemos encontrar la descarga del SDK de Android y de las build-tools, siendo aquí donde podremos modificar la versión a descargar. 

### Pasos previos
Una vez lanzado el `docker-compose` tendremos nuestro entorno preparado, pero antes de crear la tarea Jenkins configuraremos el proyecto en SonarQube y en la consola de desarrolladores de Google y de Google Play para poder publicar el apk automáticamente.

#### Sonarqube
Nos conectaremos a SonarQube desde /sonarqube e iniciaremos sesión para poder crear nuestro proyecto. Por defecto, [las credenciales de SonarQube](https://docs.sonarqube.org/display/SONAR/Authentication) son admin/admin. 

Una vez iniciada la sesión, nos pedirá que creemos un token para el acceso anónimo. Lo creamos, por ejemplo, dándole nuestro nombre de dominio y lo apuntamos, ya que no podremos volver a verlo. Si no, deberíamos eliminar este y crear otro desde `administration > security > tokens`.

Una vez tengamos el token, crearemos un proyecto en `administration > project > management > create`.

#### Google Developers Console

#### Google Play

## Jenkins
Accederemos a través de /jenkins. Lo primero que nos pedirá será una clave que se mostró en el log de Docker al crear el contenedor. Podemos volver a verla con el comando:

`docker logs [NOMBRE_DOCKER]` 

En este caso, si no modificamos el docker-compose, será jenkins. Si no, podemos ver los contenedores que tenemos levantados a través del comando:

`docker ps -a`

Una vez con la contraseña, nos pedirá que creemos una primera cuenta de administrador y, una vez creada, ya accederemos a la aplicación propiamente dicha.

#### Plugins
#### Configuración
#### Credenciales

## Tarea Jenkins
### General
### Build
### Ejecutar
### Acciones para ejecutar después

## Documentación y enlaces de interés
