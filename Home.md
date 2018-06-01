# Android-CI
Guía para montar un entorno de integración continua para Android sobre [Docker](https://www.docker.com/).

## Introducción
En está guía se dará una explicación práctica para, desde cero, montar un entorno de integración continúa para Android con [Jenkins](https://jenkins.io/). 

La tarea a ejecutar realizará los siguientes pasos:

* Descargar el código fuente desde un repositorio de GitHub.
* Aumentar la versión del ejecutable y compilar la aplicación.
* Chequeo estático del código fuente con [Sonarqube](https://www.sonarqube.org/).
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
* Sonarqube: Encargado del análisis estático del código.
* Postgres: Base de datos para almacenar los resultados de Sonarqube
* Servidor SMTP: Servidor de correo para enviar las notificaciones.
* Nginx: Proxy para redirigir las peticiones al resto de contenedores.

### Instalación

### docker-compose

### Notas

## Sonarqube

## Google Developers Console
## Google Play
## Jenkins

### Plugins
### Configuración
### Credenciales
### Configuración del proyecto
### Ejecutar
### Acciones para ejecutar después
