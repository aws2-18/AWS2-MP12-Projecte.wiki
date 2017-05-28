# Clonar repositorio GitHuB

Con este comando podemos copiar a nuestra máquina local cualquier repositorio público, **git clone** hace una copia exacta del último estado el proyecto alojado en un repositorio.

Comenzamos creando una carpeta en local

**_$ mkdir proyecto_**

Dentro del directorio iniciamos git

**_$ cd proyecto_**

**_$ git init_**

Con esto ya podemos proceder a clonar el repositorio de la siguiente manera


**_$git clone https://github.com/aws2-18/AWS2-MP12-Projecte.git_**

# Instalando dependencias con Composer

Lo primero que debes hacer luego de descargar un proyecto existente a tu maquina local y después de haber configurado tu virtualhost, es instalar las dependencias del proyecto con Composer.

Esto lo puedes hacer usando el siguiente comando en la consola, dentro de la carpeta raíz del proyecto:

**_$ composer install_**

De esta forma se instalarán todas las dependencias necesarias para el proyecto que fueron definidas en el archivo composer.json durante el desarrollo.

# Archivo de configuración de Laravel

Cada nuevo proyecto con Laravel, por defecto tiene un archivo .env con los datos de configuración necesarios para el mismo, cuando utilizamos un sistema de control de versiones como git, este archivo se excluye del repositorio por medidas de seguridad .

Existe un archivo llamado .env.example que es un ejemplo de como crear un el archivo de configuración, podemos copiar este archivo desde la consola con:

**_$ cp .env.example .env_**

De esta forma ya tenemos el archivo de configuración de nuestro proyecto.

Lo siguiente es editar el archivo .env y introducir la IP, el nombre, usuario y password.
PHP

**_$ sudo nano .env_**

**DB_HOST=localhost**

**DB_DATABASE=tu_base_de_datos**

**DB_USERNAME=root**

**DB_PASSWORD=12345**



# Creando un nuevo API key

Por medidas de seguridad cada proyecto de Laravel cuenta con una clave única que se crea en el archivo .env al iniciar el proyecto. En caso de que el desarrollador no te haya proporcionado están información, puedes generar una nueva API key desde la consola usando:

**_$ php artisan key:generate_**

# Base de datos y migraciones

Por lo general las bases de datos en los proyectos de Laravel se crean haciendo uso de las migraciones.

Si el proyecto que estas instalando tiene definida una base de datos para su funcionamiento, por ejemplo MySql, debes primero crearla en tu servidor local.

Desde la consola (usando MySql) podrías hacer algo similar a esto

**_mysql -uroot -psecret_**

root es tu usuario de base de datos y secret tu contraseña de MySql

Con esto habrás ingresado a la consola de MySql y desde ahí creas la base de datos con:

**_mysql> CREATE DATABASE tu_base_de_datos;_**

Finalmente estarás habilitado para ejecutar la migración desde la consola usando artisan

**_$ php artisan migrate_**

Si ademas el proyecto cuenta con seeders que requieras ejecutar puedes usar el siguiente comando:

**_$ php artisan migrate --seed_**

o

**_$ php artisan db:seed_**

# Puesta en marcha

Para levantar el servidor de Laravel podemos ejecutar en la consola dentro del directorio raíz del proyecto:

**_$ php artisan serve_**