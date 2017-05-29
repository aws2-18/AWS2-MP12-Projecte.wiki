<h2>Índice</h2>
<ol>
<li><a href="https://github.com/aws2-18/AWS2-MP12-Projecte/wiki/Memoria-del-proyecto#1-introducci%C3%B3n">Introducción</a>
<ul><li><a href="https://github.com/aws2-18/AWS2-MP12-Projecte/wiki/Memoria-del-proyecto#porque-hemos-elegido-un-portal-multimedia">¿Porque hemos elegido un portal multimedia?</a></li></ul>
<li><a href="https://github.com/aws2-18/AWS2-MP12-Projecte/wiki/Memoria-del-proyecto#2-tecnolog%C3%ADas-utilizadas">Tecnología utilizada</a></li>
<li><a href="https://github.com/aws2-18/AWS2-MP12-Projecte/wiki/Memoria-del-proyecto#3-especificaciones-iniciales">Especificaciones iniciales</a></li>
<li><a href="https://github.com/aws2-18/AWS2-MP12-Projecte/wiki/Memoria-del-proyecto#4-arquitectura-del-sistema">Arquitectura del sistema</a></li>
<li><a href="https://github.com/aws2-18/AWS2-MP12-Projecte/wiki/Memoria-del-proyecto#5--diagrama-de-tablas-de-la-base-de-datos-">Diagrama de la base de datos</a></li>
<li><a href="https://github.com/aws2-18/AWS2-MP12-Projecte/wiki/Memoria-del-proyecto#6-sprints">Sprints</a>
<ul><li>Primer sprint</li>
<li>Segundo sprint</li>
<li>Tercer sprint</li>
<li>Cuarto sprint</li></ul></li>
<li><a href="https://github.com/aws2-18/AWS2-MP12-Projecte/wiki/Memoria-del-proyecto#7-lineas-de-futuro">Lineas de futuro</a></li>
<li><a href="https://github.com/aws2-18/AWS2-MP12-Projecte/wiki/Memoria-del-proyecto#8-incidencias">Indicendias</a></li>
<li><a href="https://github.com/aws2-18/AWS2-MP12-Projecte/wiki/Memoria-del-proyecto#9-conclusi%C3%B3n-final">Conclusión final</a></li>
</ol>
<h2>1. Introducción</h2>
Hemos realizado un portal multimedia en el cual el usuario puede subir vídeos, crear galerías y subir imágenes, visualizar vídeos, hacer like y dislike sobre ellos.
El admin puede hacer CRUD sobre todo.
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
<p>belongsTo(1-1)</p>
<p>hasMany(1-N)</p>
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

<h2>6. Sprints</h2>
<ol>
<ul><li>Primer sprint</li>

![1](https://cloud.githubusercontent.com/assets/19407187/26535098/929993ca-442a-11e7-8a0d-903a739a6621.PNG)

<p>Lluís: Crea el proyecto de Laravel, crea las rutas básicas, hace la view de contacto, el registro y el login.</p>
<p>Victor: Hace el product backlog, el navbar y el footer.</p>
<li>Segundo sprint</li>

![2](https://cloud.githubusercontent.com/assets/19407187/26535099/92b2935c-442a-11e7-8824-9ba1b6f40e64.PNG)

<p>Lluís: Hace el perfil del usuario, puede editar editar su información y puede subir imágenes y vídeos(nosotros decidimos en la carpeta que se guardan y con que nombre).</p>
<p>Victor: Investigación de como guardar imágenes, etc.</p>
<li>Tercer sprint</li>

![3](https://cloud.githubusercontent.com/assets/19407187/26535100/92bdc48e-442a-11e7-89d7-3d8fc8952960.PNG)

<p>Lluís: Hace el like y dislike. Mostrar imágenes(las de usuario) y view que muestran todos los vídeos.</p>
<p>Victor: Hace el diseño de la view de cada vídeo. Hace que el usuario pueda hacer una galería con fotos. Implementa Dropzone con Lightbox.</p>
<li>Cuarto sprint</li>

![4](https://cloud.githubusercontent.com/assets/19407187/26535101/92be4cce-442a-11e7-866d-c9a784b12f01.PNG)


<p>Lluís: Creación de usuario Admin, creación de las funcionalidades CRUD del Admin, implementación del Slider. Ayuda al compañero de sistemas con la instalación de proyecto en sus maquinas virtuales, pulir Responsive de las views que hemos utilizado CSS porque no podíamos hacer el bootstrap adaptable, guía para el administrador en github, memoria del proyecto y investigación de mcamara para multilenguajes.</p>
<p>Victor: Navbar del usuario Admin, cambio definitivo de diseños de views, guía para un usuario normal en github, guía de instalación, presentación en canvas, investigación para usar dropzone con vídeos.</p>
</ul></ol>
<h2>7. Lineas de futuro</h2>
Las líneas de futuro reales es continuar con el proyecto, con la incorporación de algún compañero mas. Queremos hacer de este proyecto un proyecto de amigos en el que desarrollar en el tiempo libre, para que llegue a ser una web 100% funcional. Nos gustaría investigar como usar el Dropzone con vídeos, conseguir el multilenguaje con el mcamara, una pasarela de pago, función de suscribirse, auto completar en el buscador, un sistema de categorías y filtrado de ellos, y un chat con retransmisión de imagen en directo.
<h2>8. Incidencias</h2>
Incidencias la verdad es que hemos tenido unas cuantas, ya que lo que hacíamos era nuevo para nosotros pocas cosas salían del tirón. La primera incidencia fue algo básico como el diseño, nos lo quisimos complicar mucho al principio, queríamos que tuviera un diseño muy diferente, nada de bootstrap todo picado a mano y luego vimos que por cuestión de tiempo iba a ser imposible.(Al final, hemos hecho cosas con CSS puro y otras con Bootstrap). Otra incidencia fue conseguir guardar la imagen con el nombre que queríamos en la carpeta que nosotros queríamos. (Se consiguió hacer, y lo mismo con vídeos, era algo indispensable). Otra incidencia fue implementar el dropzone, era algo de lo cual no teníamos la menor idea, mirando vídeos se consiguió, nos llevo mucho tiempo. (Se soluciono, luego se intento hacer lo mismo con vídeos pero no fue posible). También surgió alguna incidencia al hacer el Like y Dislike con Ajax, pero se soluciono bastante rápida.
<h2>9. Conclusión final</h2>
<p>Lluis: Pienso de que al principio del Proyecto pecamos de no tener experiencia, y perdimos mucho tiempo con el diseño de pequeñas cosas. (No digo que no sea importante cuidar los pequeños detalles en una web, al revés, creo que es algo que se tiene que tener muy encuenta, pero teníamos que hacer muchas cosas de funcionalidad que no sabíamos como empezar ni como se tendría que hacer.) A nivel de conocimientos creo que me ha servido para mucho, he aprendido mucho de Laravel, pese a que ha habido momentos de comerme bastante la cabeza, aun sabiendo lo que habría tenido por delante, si tuviera que elegir el proyecto lo volvería a elegir de nuevo. Algo que tengo seguro, es que voy a seguir desarrollando el proyecto. Por otro lado me ha gustado mucho trabajar con una persona de Sistemas, no solo por lo que he aprendido, si no porque estoy convencido que en un futuro, vamos a tener que trabajar con personas de otras disciplinas.
<p>Victor: Lo que se ha hecho ha sido nuevo para nosotros, me ha servido para aprender bastante y ha sido una experiencia enriquecedora, al trabajar con Sistemas hemos aprendido a trabajar en equipo y a solucionar problemas.</p>