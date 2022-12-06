# Información del equipo de desarrollo
[Ver equipo de desarrollo](https://github.com/lmaero/MISW4204-CloudConversionTool/wiki#integrantes)

# Contexto del problema

Una nueva compañía de cloud denominada cloud conversion tool (ver ejemplo similar real en
https://www.online-convert.com/) desea crear una aplicación web que será ofrecida gratuitamente a
usuarios de internet para que estos puedan subir abiertamente diferentes formatos multimedia de
archivos y cambiarles su formato o realizar procesos de compresión.
El modelo general de funcionamiento de la aplicación se basa en crear una cuenta en el portal web y
acceder al administrador de archivos. Una vez la cuenta ha sido creada, el usuario puede subir archivos y
solicitar el cambio de formato de estos para descargarlos. La aplicación web le permite a un usuario
convertir archivos multimedia en línea de un formato a otro, seleccionando únicamente el formato
destino.

La aplicación permite convertir entre los formatos de audio:
MP3 - FLAC - OGG - WAV – AIFF - OPUS

# Requerimientos / Criterios de aceptación

1. (6%) Desarrollar y exponer un servicio REST (POST) para crear una cuenta de usuario en la aplicación. Para crear una cuenta se deben especificar los campos: usuario, correo electrónico y contraseña. El correo electrónico debe ser único en la plataforma dado que este se usa para la autenticación de los usuarios en la aplicación.

2. (6%) Desarrollar y exponer un servicio REST (POST) para iniciar sesión en la aplicación web, el usuario provee el correo electrónico/usuario y la contraseña con la que creó la cuenta de usuario en la aplicación. La aplicación retorna un token de sesión si el usuario se autenticó de forma correcta, de lo contrario indica un error de autenticación y no permite utilizar los recursos de la aplicación.

3. (6%) Desarrollar y exponer un servicio REST (GET) para listar todas las tareas de conversión de un usuario, el servicio entrega el identificador de la tarea, el nombre y la extensión del archivo original, a qué extensión desea convertir y si está disponible o no. El usuario debe proveer el token de autenticación para realizar dicha operación.

4. (15%) Desarrollar y exponer un servicio REST (POST) para subir y cambiar el formato de un archivo. El usuario debe proveer el archivo que desea convertir, el formato al cual desea cambiarlo y el token de autenticación para realizar dicha operación. El archivo debe ser almacenado en la plataforma, se debe guardar en base datos la marca de tiempo en el que fue subido el archivo y el estado del proceso de conversión (uploaded o processed). Cuando el archivo se termina de procesar se debe notificar al usuario vía correo electrónico.

5. (6%) Desarrollar y exponer un servicio REST (GET) para obtener la información de una tarea de conversión específica. El usuario debe proveer el token de autenticación para realizar dicha operación.

6. (5%) Desarrollar y exponer un servicio REST (GET) que permite recuperar/descargar el archivo original o el archivo procesado de un usuario.

7. (10%) Desarrollar y exponer un servicio REST (PUT) para cambiar el nuevo formato de conversión de un archivo que esté disponible en la aplicación. Si el estado del proceso de conversión es “processed”, se debe actualizar el estado a “uploaded”, y borrar el archivo procesado anteriormente. El usuario debe proveer el identificador de la tarea, indicar el nuevo formato y el token de autenticación para
realizar dicha operación. Cuando el archivo se termina de procesar se debe notificar al usuario vía correo electrónico.

8. (6%) Desarrollar y exponer un servicio REST (DELETE) para borrar el archivo original y el archivo convertido de un usuario, si y solo si el estado del proceso de conversión es Disponible. El usuario debe proveer el identificador de la tarea y el token de autenticación para realizar dicha operación.

9. (5%) Documento de arquitectura de la aplicación.

10. (5%) Colecciones, documentación y escenarios de pruebas en POSTMAN.

# Arquitectura Inicial - Entrega 1

## Modelo de contexto
![ContextDiagram](https://user-images.githubusercontent.com/60992168/197397956-19eb084e-48cf-483c-a39a-bc70e3e9b48a.jpg)

## Modelo de dominio
![Class Diagram](https://user-images.githubusercontent.com/60992168/197397960-9f0f7dab-b226-4689-a694-821a25f2895e.jpg)

## Modelo de despliegue
![Deployment Diagram](https://user-images.githubusercontent.com/60992168/197397974-d62cf751-8a73-438c-84a8-7fb009336d1a.jpg)

## Modelo de Componentes
![Component Diagram](https://user-images.githubusercontent.com/60992168/197397990-b7925feb-d721-4735-9057-a87dec7902e3.jpg)

# Arquitectura Despliegue Básico en Nube Pública - Entrega 2

## Modelo de contexto
![ContextDiagram](https://user-images.githubusercontent.com/60992168/199146816-0a2d6b4a-0d2a-4b34-b335-a14b063ec60d.jpg)

## Modelo de dominio
![Class Diagram](https://user-images.githubusercontent.com/60992168/199146803-480a9447-6703-4775-891e-87dc3f51ea6b.jpg)

## Modelo de despliegue
![Deployment Diagram](https://user-images.githubusercontent.com/26640034/201806033-2be0b0ec-7093-47cb-9a15-5a0c76851819.jpg)


## Modelo de Componentes
![Components Diagram](https://user-images.githubusercontent.com/26640034/201806073-d920cadd-de7a-4209-87a9-b4602dda5429.jpg)


# Sistema de Conversión Cloud - Escalabilidad en la Capa Web - Entrega 3

## Modelo de contexto
![ContextDiagram](https://user-images.githubusercontent.com/60992168/199146816-0a2d6b4a-0d2a-4b34-b335-a14b063ec60d.jpg)

## Modelo de dominio
![Class Diagram](https://user-images.githubusercontent.com/60992168/199146803-480a9447-6703-4775-891e-87dc3f51ea6b.jpg)

## Modelo de despliegue
![Deployment Diagram](https://user-images.githubusercontent.com/26640034/201805511-b45d7a8c-a194-4b64-9609-8c0f9f1b15f7.jpeg)


## Modelo de Componentes
![Components Diagram](https://user-images.githubusercontent.com/26640034/201805527-6082a9fb-1400-40e2-87bd-31f0d42c6624.jpeg)

# Sistema de Conversión Cloud - Escalabilidad en la Capa Worker - Entrega 4

## Modelo de contexto
![ContextDiagram](https://user-images.githubusercontent.com/60992168/199146816-0a2d6b4a-0d2a-4b34-b335-a14b063ec60d.jpg)

## Modelo de dominio
![Class Diagram](https://user-images.githubusercontent.com/60992168/199146803-480a9447-6703-4775-891e-87dc3f51ea6b.jpg)

## Modelo de despliegue

<img width="850" alt="Deployment Diagram" src="https://user-images.githubusercontent.com/26640034/203214698-a52d88f0-ed51-4871-b92d-c8d819d91151.png">


## Modelo de Componentes
![Components Diagram](https://user-images.githubusercontent.com/26640034/201805527-6082a9fb-1400-40e2-87bd-31f0d42c6624.jpeg)


# Sistema de Conversión Cloud - Sistema de conversión Cloud-Despliegue PaaS - Entrega 5

## Modelo de contexto
![ContextDiagram](https://user-images.githubusercontent.com/60992168/199146816-0a2d6b4a-0d2a-4b34-b335-a14b063ec60d.jpg)

## Modelo de dominio
![Class Diagram](https://user-images.githubusercontent.com/60992168/199146803-480a9447-6703-4775-891e-87dc3f51ea6b.jpg)

## Modelo de despliegue
<img width="697" alt="Deployment Diagram" src="https://user-images.githubusercontent.com/26640034/205805766-3838420a-3422-4d77-bc1a-84b048141c7e.png">



## Modelo de Componentes
![Components Diagram](https://user-images.githubusercontent.com/26640034/201805527-6082a9fb-1400-40e2-87bd-31f0d42c6624.jpeg)