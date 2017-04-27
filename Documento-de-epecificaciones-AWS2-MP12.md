# Especificaciones: portal multimedia

Crear un portal en el cual ofreceremos contenido propio y los propios usuarios podrán subir su contenido. (Tipo Youtube).


## Proyecto 

El portal multimedia se realizara con el Framework Laravel.

## El cliente: Que es un portal multimedia?

Un portal Multimedia de Internet es un sitio web que ofrece al usuario, de forma fácil e integrada, el acceso a una serie de recursos y de servicios relacionados a un mismo tema. Incluye como su propio nombre indica contenido multimedia.

## La aplicación

Perfiles:

Tenemos varias caras de la aplicación.

* Visitante (sin autentifiación).

* Usuario (con autentifiación).

* Usuario administrador.

Especificacions:

    1. Visitante (sin autentificación): 

         1. Pueden visualiza los vídeos e imágenes. 

    2. Usuario (con autentificación):

         1. Pueden buscar y visualiza los vídeos y imágenes.
         2. Pueden hacer comentarios.
         3. Puede denunciar los comentarios.
                  * Las denuncias generan automaticamente un email automatico al responsable del canal y al
                    administrador.
         4. Pueden subir contenido (Vídeos e imágenes).
         5. El perfil de usuario tendra una foto de perfil, información personal (A elección del usuario), comentarios   
            realizados.
         6. Me gusta y no me gusta.
         7. Consultar visualizaciones.
         8. Ver comentarios tipo news feed, con búsqueda aleatoria i/o orden cronológico.
      

Podemos distinguir varias views/vistas de la aplicación:

**Vista home:** Visualizar el contenido de vídeos e imágenes. (Común Visitante/Usuario).

**Vista albums:** Visualizar los albums. (Común Visitante/Usuario).

**Vista vídeo:** Visualizar el vídeo, los comentarios , "Me gusta" y "No me gusta". (Común pero con diferentes funcionalidades si eres Visitante o Usuario).

**Vista álbum:** Mostrara las fotos del álbum, los comentarios, "Me gusta" y "No me gusta". (Común pero con diferentes funcionalidades si eres Visitante o Usuario).

**Vista contacto:** Habrá un formulario de contacto para el usuario. (Común)

**Vista categorías:** Se podrá filtrar el contenido por categorías. (Común)

**Vista filtraje categorías:** Se mostrara el contenido una vez filtrado. (común)

**Vista perfil:** El usuario podrá ver y editar la información de su perfil. (Usuarios con autentificación).

**Vista chat:** Habrá un chat en el cual los usuarios podrán hablar entre ellos. (Usuarios con autentificación).

## Especificaciones funcionales

**Especificaciones para los Visitantes/Usuarios**

**Especificaciones para los Usuarios Administradores**

**Especificaciones comunes**
1. Visualización reponsive para dispositivos estándar y móviles  (PC, smartphone, tablet).
   1. Especialmente para la visualización de los vídeos.
2. Diseño y usabilidad.
3. Se debe prever un sistema de contingencia por si falla internet, el servidor, etc. (Recuperación de informes en PDF imprimibles en un backup o enviados automáticamente por correo, etc.).

## Especificaciones no-funcionales

La aplicación se realizara:

* En lenguaje PHP y JavaScript.
* Con el framework Laravel.

*         Reducción  de costos y tiempos en el desarrollo y mantenimiento.
*         Curva de aprendizaje relativamente Baja (en comparación con otros framework Php).
*         Flexible y adaptable no solo al MVC Tradicional (Modelo vista controlador) sino que para reducir código propone usar “Routes with clousures”.
*         Buena y abundante documentación sobre todo en el sitio oficial.
*         Posee una amplia comunidad  y foros.
*         Es modular y con una amplio sistemas de paquetes y drivers con el que se puede extender la funcionalidad de forma 
*         Fácil, robusta y segura.