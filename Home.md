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
* Si todo lo anterior a ido bien, push de nuevo a GitHub para actualizar la versión.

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
Utilizaremos la versión [Community de Docker](https://www.docker.com/community-edition). Únicamente, reseñar que debemos darle por lo menos 4GiB de RAM, ya que solamente con los [requisitos de Sonarqube](https://docs.sonarqube.org/display/SONAR/Requirements) necesitaremos 2GiB para funcionar más 1GiB libre.

Podemos configurar la cantidad de memoria disponible para Docker en Settings > Advanced > Memory

![Configurar memoria docker](https://github.com/jesuslcorominas/Android-CI/blob/master/images/docker_memory.jpg)

Obviamente, cuantos más recursos podamos dejar disponibles para Docker, mejor.

### docker-compose
Levantaremos todos los contenedores docker con un único comando. Con él, se descargarán las imágenes necesarias, se crearán los contenedores y se lanzarán las distintas aplicaciones.
Todo el compose se basa en el fichero creado por [galexandre](https://github.com/galexandre) y que puedes encontrar en su [repositorio de GitHub](https://github.com/galexandre/docker-jenkins-sonarqube). Este monta los contenedores de Jenkins y de SonarQube. Se le ha agregado parte del Dockerfile de [AckeeDevOps](https://github.com/AckeeDevOps/jenkins-android-docker-slave/blob/master/Dockerfile) que instala el SDK de Android y las build-tools necesarias para compilar el proyecto. También se utiliza el docker-compose del servidor SMTP de [namsi](https://github.com/namshi/docker-smtp)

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

### Pasos previos
#### Sonarqube

#### Google Developers Console

#### Google Play

## Jenkins

#### Plugins
#### Configuración
#### Credenciales

## Tarea Jenkins
### General
### Build
### Ejecutar
### Acciones para ejecutar después

***
