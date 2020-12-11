# CodeIgniter

![codeIgniter](https://cdn.iconscout.com/icon/free/png-256/codeigniter-1863553-1579761.png)

CodeIgniter es un framework desarrollado en Php  para la creación de cualquier tipo de aplicación web bajo Php. Es de código libre y de libre de uso para cualquier aplicación.

Además, Codeigniter contiene una serie de librerías que sirven para el desarrollo de aplicaciones web e implementa el proceso de desarrollo llamado Modelo Vista Controlador (MVC), que es un estándar de programación de aplicaciones, utilizado tanto para hacer sitios web como programas tradicionales. 

### ¿Porqué se decidió usar CodeIgniter sobre otras herramientas?
Las características que nos hicieron usar CodeIgniter para este proyecto fueron:
* Su **facilidad de instalación**, para instalarlo no se necesita acceso a líneas de comandos, simplemente tendremos que modificar editar un archivo para el acceso a la base de datos. En este aspecto, otros framework como Spring requerían el uso de Eclipse entre tras instalaciones que dificultan una correcta instalación.

* La **flexibilidad**, al ser un framework menos rígido, aunque sigue definiendo reglas  y maneras de trabajar específicas, son más recomendaciones a seguir que permiten adaptar este framework a nuestras necesidades, esto ayuda a que su curva de aprendizaje sea más sencilla al principio, y, al empezar de cero en este framework, esto era de vital importancia.

* **Ligereza.** El núcleo de CodeIgniter es muy ligero, lo que permite que el servidor no se sobrecargue interpretando o ejecutando grandes porciones de código. La mayoría de los módulos o clases que ofrece se pueden cargar de manera opcional, sólo cuando se van a utilizar, como no sabíamos la capacidad del servidor que se nos iba a proporcionar, esta cualidad era muy importante para que no se ralentizara la ejecución de la aplicación web de cara a los usuarios.

* Su **documentación tutorizada**, al igual que la flexibilidad ayuda a la hora de aprender a usar este framework, la documentación de CodeIgniter es fácil de seguir y de asimilar, porque está escrita en modo de tutorial, que para iniciarnos sin duda se agradece mucho.
Todos estos puntos han hecho que la elección de framework se decantara hacia CodeIgniter.

### [Enlace a la api de CodeIgniter](https://codeigniter.com/)


# Bootstrap
![bootstrap](https://www.troopsf.com/file/bootstrap-logo.png)

Bootstrap es un framework dedicado a front-end, gratuito para un desarrollo web más rápido y sencillo, incluye plantillas de diseño basadas en HTML y CSS para tipografía, formularios, botones, tablas, navegación, modales, carruseles de imágenes y muchos otros, así como complementos de JavaScript opcionales.
Bootstrap también le brinda la capacidad de crear fácilmente diseños responsives, es decir que se adaptan a la pantalla que esté usando el usuario, por ejemplo si el usuario usa un smartphone, la barra de navegación se transformará en un menú desplegable, ya que el espacio de la pantalla es menor que en un portatíl o monitor convencional.

### ¿Porqué se decidió usar Bootstrap?
Su facilidad de uso, cualquier persona con conocimientos de Html y Css puede empezar a usar Bootstrap.

* Sus **características responsive**, al implementar un sitio web, un diseño responsive es de vital importancia, Bootstrap nos proporciona las herramientas necesarias para crear una  aplicación web responsive y que sigue los estándares de calidad de hoy en día. 
* La **aproximación mobilefirst** que posee, en Bootstrap, los estilos mobile-first, esto quiere decir que primero se estructura pensando en la versión móvil que será la que menor cantidad de pantalla tendrá, esto permite que nunca se pierda información con el diseño, ya que siempre se puede mostrar más información en pantallas de mayor tamaño.
* Su **compatibilidad** con varios navegadores, Bootstrap en su versión 4 es compatible con la inmensa mayoría de los navegadores del mercado, a excepción de InternetExplorer en sus versiones 9 e inferiores. Esto es vital para que la práctica totalidad de los usuarios puedan acceder a nuestra aplicación web sin problemas.

La opción que optamos para usar Bootstrap 4 fue mediante CDN(Content Delivery Network), esto nos permite eliminar peso al proyecto, ya que no está físicamente en el proyecto, sino que se descarga de MaxCDN al visitar la aplicación, además, muchos usuarios ya tienen Bootstrap 4 descargado de acceder a otras páginas web, lo que hace la carga más rápida.   

## [Enlace a la api de Bootstrap](https://getbootstrap.com/)

# Sistema de almacenamiento
![MySQL](https://images.squarespace-cdn.com/content/v1/5a85f971010027c3e21d0f0d/1519327648321-2CTHKIYC7WW08GNTE02F/ke17ZwdGBToddI8pDm48kHhlTY0to_qtyxq77jLiHTtZw-zPPgdn4jUwVcJE1ZvWhcwhEtWJXoshNdA9f1qD7T-j82ScS_xjTqFYGqFrT72qZ_E0ELtHpOZiWcSG1QwIMeEVreGuQ8F95X5MZTW1Jw/mysqlLogo.png)

Para la persistencia de datos se consideró el uso de Firebase, una base de datos de Google que ofrece respuestas inmediatas y una fácil creación e inserción de tablas, además de una automatización del registro de usuarios. Sin embargo, su versión gratuita cuenta con un límite en la cantidad de consultas a la base de datos por día, haciendo el uso de esta imposible en un post-producción. Al final la opción escogida fue MySQL, por su rápido procesamiento, fiabilidad, facilidad de uso y flexibilidad .

### [Enlace a la web de MySQL](https://www.mysql.com/)

[Recursos analizados, pero no necesariamente implementados](https://github.com/Javierfs94/turismo-cordoba/wiki/Herramientas-Externas-y-Recursos-Investigados)

Otras herramientas usadas
* ​** VisualStudio code** como herramienta de codificación.
* **FontAwesome** para el uso de sus iconos en varias partes de la aplicación web.
* **Trello** para organizar el trabajo y coordinarnos.
* **GitHub**, para la creación de la wiki del proyecto así como el repositorio del código.
* **LibreOffice** para la redacción de la documentación.
* **XAMPP** para manejar la base de datos MySql, instalar PHP y Apache.



