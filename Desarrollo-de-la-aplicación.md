# Diseño de la base de datos
A la hora de plantear el proyecto, la base de datos sufrió muchos cambios, pero al final logramos trazar un esquema que nos permitió el desarrollo del proyecto, esto no quiere decir que no cambie si en un futuro se encuentran nuevas necesidades o mejoras.
![Diseño de la base de datos](https://github.com/Javierfs94/turismo-cordoba/blob/master/imagenes_wiki/Dise%C3%B1oBd.PNG)

# Metodología de desarrollo

La aplicación esta diseñada siguiendo la arquitectura modelo-vista-controlador, es decir, los elementos de la vista dependen del controlador, que a su vez llama al modelo para que este realice las consultas y devuelva los datos de la base de datos.
![Esquema modelo-vista-controlador](https://github.com/Javierfs94/turismo-cordoba/blob/master/imagenes_wiki/mvc.png)
* ### Estructura del proyecto
El proyecto ha sido organizado por rol de usuario, por ejemplo, las vistas que se mostraran a cada usuario son independientes la una de la otra, esto aparte de darnos mayor personalización asegura la web contra posibles fallos ya que si por ejemplo fallara la vista de los dependientes, todos los demás usuarios podrían seguir usando la aplicación sin problemas mientras se soluciona el fallo.

![Esquema modelo-vista-controlador](https://github.com/Javierfs94/turismo-cordoba/blob/master/imagenes_wiki/estructura.PNG)

A la hora de desarrollar se ha trabajado usando el modelo-vista-controlador ya mencionado, ahora vamos a ver más en detalle de qué se encarga cada parte:

* ### Modelo
Es el encargado de recibir, modificar e insertar la información desde y hacia la base de datos, en este ejemplo podemos ver como la función get_ofertas(), selecciona todos los datos de la tabla ofertas y los devuelve, esto será enviado al controlador que a su vez se los enviará  a la vista con las modificaciones correspondientes para su correcto funcionamiento.

![Modelo](https://github.com/Javierfs94/turismo-cordoba/blob/master/imagenes_wiki/modelo.PNG)

* ### Vista
Esta es la capa que estará en contacto con los usuarios finales de la aplicación, en este ejemplo se ve el uso de Bootstrap con la etiqueta thead así como el manejo de la información que nos devuelve el controlador. En este caso, la información de las ofertas viene en un objeto y deben ser mostradas mediante un foreach.
![Modelo](https://github.com/Javierfs94/turismo-cordoba/blob/master/imagenes_wiki/vista.PNG)

* ### Controlador
Es el encargado de coordinar los datos del modelo con lo mostrado en la vista, en este ejemplo vemos como asigna a la variable Oferta, mediante la nomenclatura propia de CodeIgniter, los datos que nos devuelve el modelo en la función comprobarFechasOfertas(), estos datos será luego procesados en la vista como se ha visto anteriormente. Pero los controladores no solo sirve para pasar los datos, como podemos ver la función canjear comprueba que de todos los campos que se envían, a la función sumar_puntos() no les llegue el de tipo email, evitando así posibles fallos y controlando el envío de datos.
![Controlador](https://github.com/Javierfs94/turismo-cordoba/blob/master/imagenes_wiki/controlador.PNG)