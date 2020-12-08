# Diseño Base de datos

* usuarios: almacena la información relevante a las cuentas y datos personales de los usuarios.

* empresas: contiene la información de la empresa, como su valoración, nombre y quién es su gerente.

* establecimientos: contiene la información del lugar donde la empresa desarrolla su actividad. 

* establecimientos_tiene_dependientes: contiene la información del lugar donde la empresa desarrolla su actividad. 

* perfil: contiene la información de la experiencia y nivel del usuario cliente.

* ofertas: contiene la información de las ofertas y sorteos publicadas por las empresas.

<img src="https://embed.creately.com/zwPfbR1Nr3y?type=svg">

<img src="https://embed.creately.com/zwPfbR1Nr3y?type=svg">



# Modelo Vista Controlador (MVC)
CodeIgniter se basa en el patrón de desarrollo Model-View-Controller. MVC es un enfoque de software que separa la lógica de la aplicación de la presentación. En la práctica, permite que sus páginas web contengan un mínimo de secuencias de comandos, ya que la presentación es independiente de las secuencias de comandos PHP.

* **El modelo** representa sus estructuras de datos. Normalmente, sus clases de modelo contendrán funciones que le ayudarán a recuperar, insertar y actualizar información en su base de datos.
* **La Vista** es la información que se le presenta a un usuario. Una vista normalmente será una página web, pero en CodeIgniter, una vista también puede ser un fragmento de página como un encabezado o pie de página. También puede ser una página RSS o cualquier otro tipo de “página”.
* **El controlador** actúa como intermediario entre el modelo, la vista y cualquier otro recurso necesario para procesar la solicitud HTTP y generar una página web.

![Imagen MVC](https://upload.wikimedia.org/wikipedia/commons/6/63/ModeleMVC.png)