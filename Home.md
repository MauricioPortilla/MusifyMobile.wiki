## Descripción del proyecto
Este proyecto (Musify) tiene la finalidad de brindar el servicio de música por streaming a través de una aplicación móvil funcional para Android y iOS.

**Integrantes del equipo:**
* Cruz Portilla Mauricio
* Romero Peña Arturo Iván

**Documento del proyecto:**<br>
[Documento MusifyMobile](https://uvmx-my.sharepoint.com/:w:/g/personal/zs17013001_estudiantes_uv_mx/EQ2rJ4VHkzhKpcPGLWkKJIAB7y61kqQ5daGMtmoAjbPy8w?e=jSg40g)

***
## Administración de la configuración
* **Herramienta de control de versiones**<br>
Utilizamos GitHub como herramienta de control de cambios porque aquí almacenamos también los demás repositorios del proyecto y por la facilidad y lo intuitivo que es utilizarla, además de que es la herramienta más popular para control de cambios. Entre las ventajas que nos aporta se encuentra:<br>
Hacer seguimiento de cambios y mantener registros de revisiones. Lo que permite que se pueda regresar a versiones anteriores o compararlas.<br>
Permite dar seguimiento de errores, lo cual ayuda a mejorar la calidad del código al mantener el registro de errores detectados en el proyecto.<br>
Proporciona una estructura de búsqueda y clasificación eficiente.<br>
Tiene funciones como wikis, seguidores, me gusta, recursos compartidos, comentarios y feeds.<br>
Un visor de código que permite ver un archivo con la sintaxis del lenguaje correspondiente y también descargarlos. Además, destaca la sintaxis de más de 150 lenguajes de programación.<br>
Es una de las herramientas más populares de control de versiones por lo que cuenta con una amplia publicación de repositorios por parte de los usuarios. Lo que hace que tenga una gran comunidad. Tiene una interfaz gráfica muy buena e intuitiva. Todo esto hace que sea elegido ante otros controladores de versiones, también populares y muy completos, como GitLab y Azure.<br>
Permite trabajar en sistemas operativos Windows y Linux, entre otros, a diferencia de Ansible que no trabaja en Windows.<br>
Es un sistema de control de versiones distribuido, que en comparación con uno centralizado como Subversion que genera copias de trabajo del repositorio central y estas incluyen únicamente la versión más reciente, GitHub crea copias locales del repositorio donde se trabaja directamente y estas tienen el historial de cambios completo, además de que la autorización de acceso es total y solo se necesita conectividad a la red para la sincronización.<br>
Permite proyectos públicos y privados gratis.<br>
Permite proyectos privados, algo que, por ejemplo, SourceForce no permite.<br>
Para los proyectos públicos no hay límite de colaboradores, algo que muchos otros controladores de versiones hacen, pero en el caso de BitBucket tiene límite de 5.<br>
* **Herramienta de virtualización y despliegue**<br>
Utilizamos Docker para la virtualización a nivel de sistema operativo y para desplegar los servidores en contenedores. Entre las ventajas que nos aporta se encuentra:<br>
Necesita menos recursos para ejecutar la misma aplicación, ya que tiene menos requisitos de infraestructura.<br>
Permite que los miembros de un equipo trabaje en un entorno de paridad de producción, por lo que se reduce el tiempo desperdiciado en defectos y se puede regresar a una versión anterior con mayor facilidad.<br>
Permite crear imágenes de contenedores que se utilizan en cada paso del proceso de implementación, por lo que el tiempo desde la construcción hasta la producción es menor.<br>
Proporciona paridad, es decir, todas las imágenes se ejecutan igual sin importar el servidor o la computadora.<br>
Se puede crear una configuración propia y utilizarla para el despliegue.<br>
Portabilidad a múltiples plataformas.<br>
Proporciona aislamiento de los contenedores para que cada uno tenga sus propios recursos asignados, lo cual también proporciona seguridad al hacer que los contenedores no puedan acceder a otros.<br>
Además, con el uso de Docker Compose podemos definir ejecutar múltiples aplicaciones en contenedores a través de un archivo de configuración con el que se pueden iniciar varios servicios de manera más fácil con un solo comando, creando y desplegando nuestros servicios.<br>
* **Herramienta de prototipado**<br>
Utilizamos Pencil por la rapidez con la que se hacen prototipos y con un nivel de detalle aceptable.<br>
* **Herramienta de desarrollo UML**<br>
Utilizamos Enterprise Architect porque dispone de todas las opciones para crear cualquier diagrama UML y es una herramienta con la que tenemos buena experiencia.<br>
* **Herramienta para realizar pruebas**<br>
Utilizamos Postman para realizar pruebas de la API REST porque es fácil de utilizar y es gratuito. Haremos pruebas unitarias de la aplicación con ayuda de Flutter Test para comprobar que la implementación funciona como debe de ser.<br>
* **Herramienta para documentación del proyecto**<br>
Utilizamos OneDrive para la creación y edición, de manera colaborativa, del documento con toda la documentación del proyecto, donde se encuentran todo el proceso del desarrollo. Se utilizará esta herramienta para la documentación en un archivo de Word, ya que es muy útil para compartir archivos y llevar un control de los cambios que se realicen a un documento.<br>
***
## Tipos de usuario
En el contexto en que se basa Musify, existen 2 tipos de usuario:
* Consumidor de música: Persona que ingresa a la aplicación para reproducir música.
* Creador de contenido: Persona que tiene los mismos derechos que un Consumidor de música, pero que también puede publicar su propia música para que cualquier Consumidor de música pueda reproducirla.