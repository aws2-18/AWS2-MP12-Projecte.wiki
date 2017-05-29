<h2>Índice</h2>
<ol>
<li>Introduccion
<ul><li>¿Porque hemos elegido un portal multimedia?</li></ul></li>
<li>Tecnologia utilizada</li>
<li>Especificaciones iniciales</li>
<li>Arquitectura del sistema</li>
<li>Diagrama de la base de datos</li>
<li>Sprints
<ul><li>Primer sprint</li>
<li>Segundo sprint</li>
<li>Tercer sprint</li>
<li>Cuarto sprint</li></ul></li>
<li>Lineas de futuro</li>
<li>Indicendias</li>
</ol>
<h2>1. Introducción</h1>
<h3>¿Porque hemos elegido un portal multimedia?</h3>
El motivo por el cual elegimos realizar un portal multimedia fue que eramos conscientes de que se quedaba lejos de los conocimientos que teníamos en el momento de decidirlo, lo veíamos como una buena idea pero realmente "no teníamos ni idea" de como se harían muchas cosas, era una manera de obligarnos a aprender, a buscar información y de toda la que hay extraer la que nos servia, una manera de trabajar que creemos que se parece a la de una empresa profesional.
<h3>Que nos ha aportado realizar este proyecto</h3>
Lo que nos ha aportado realizar este proyecto sin duda ha sido mejorar mucho nuestro conocimiento con el Laravel, librerías de JS, mejorar en el trabajo con equipo, y sobretodo algo que creemos que nos ha aportado mucho ha sido el haber trabajado con otro compañero de otra "disciplina", de sistemas.
<h2>2. Tecnologías utilizadas</h2>
<table>
<thead>
<tr>
<th>Tipo</th>
<th>Elementos</th>
</tr>
</thead>
<tbody>
<tr>
<td>Requerimientos técnicos</td>
<td>Mysql, Navegador Web, Php, AWS, Apache</td>
</tr>
<tr>
<td>Lenguajes</td>
<td>PHP,JS-XML(Ajax),HTML5,CSS3</td>
</tr>
<tr>
<td>Herramientas</td>
<td>DropZone, Sublime Text 3, GitHub, Mailtrap, Freenom</td>
</tr>
<tr>
<td>Framework</td>
<td>Laravel 5.4</td>
</tr>
</tbody>
</table>
<h2>3. Especificaciones iniciales</h2>
<a href="https://github.com/aws2-18/AWS2-MP12-Projecte/wiki/Documento-de-epecificaciones-AWS2-MP12">Clic aquí</a>
<h2>4. Arquitectura del sistema</h2>
Contamos con dos arquitecturas, una que es la del compañero de Sistemas que es la siguiente:
![imagen1](https://cloud.githubusercontent.com/assets/19407187/26533570/e4746c5c-441a-11e7-9b71-67f23ee31915.png)
Y la nuestra que es utilizando Amazon Web Service.
<h2>5.  Diagrama de tablas de la base de datos </h2>

![bbdd](https://cloud.githubusercontent.com/assets/19407187/26533602/8b804296-441b-11e7-9927-4a8680447276.PNG)
Las relaciones las hemos hecho mediante un ORM que ofrece Laravel, que es Eloquent. (ORM = Object Relational Mapping).
belongsTo(1-1)
hasMany(1-N)
<h5>Tabla gallery</h5>

![galleryrelation](https://cloud.githubusercontent.com/assets/19407187/26533764/df8c6336-441d-11e7-819f-136f1f8f3269.PNG)

<h5>Tabla Likes</h5>

![likerelation](https://cloud.githubusercontent.com/assets/19407187/26533769/e53b47e8-441d-11e7-871e-7e1029d4a269.PNG)

<h5>Tabla Videos</h5>

![videosrelation](https://cloud.githubusercontent.com/assets/19407187/26533771/e7e28628-441d-11e7-9064-dc3d4a1013d4.PNG)

<h5>Tabla Users</h5>

![userrelations](https://cloud.githubusercontent.com/assets/19407187/26533770/e672db6c-441d-11e7-84f3-a15e39ec5dd2.PNG)

<h5>Tabla images</h5>

![imagerelation](https://cloud.githubusercontent.com/assets/19407187/26533768/e3632652-441d-11e7-869f-4e661eb4c7f9.PNG)

<h2>Sprints</h2>
<ol>
<ul><li>Primer sprint</li>
<p>Lluís crea el proyecto de Laravel, crea las rutas básicas, hace la view de contacto, el registro y el login.</p>
<p>Victor hace el product backlog, el navbar y el footer.</p>
<li>Segundo sprint</li>
Lluís hace el perfil del usuario, puede editar editar su información y puede subir imagenes y videos(nosotros decidimos en la carpeta que se guardan y con que nombre).
Victor investigacion de como guardar imagenes, etc.
<li>Tercer sprint</li>
Lluis hace el like y dislike. Mostrar imagenes(las de usuario) y view que muestran todos los videos.
Victor hace el diseño de la view de cada video. Hace que el usuario pueda hacer una galeria con fotos. Implementa Dropzone con Lightbox.
<li>Cuarto sprint</li>
Lluís creacion de usuario Admin, creacion de las funcionalidades CRUD del Admin, implementación del Slider. Ayuda al compañero de sistemas con la instalación de proyecto en sus maquinas virtuales, pulir Responsive de las views que hemos utilizado CSS porque no podiamos hacer el bootstrap adaptable, guia para el administrador en github, memoria del proyecto y investigación de mcamara para multilenguajes.
Victor Navbar del usuario Admin, cambio definitivo de diseños de views, guia para un usuario normal en github, guia de instalacion, presentación en canvas, investigación para usar dropzone con videos.
</ul></ol>