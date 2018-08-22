![Índice](https://raw.githubusercontent.com/wiki/ging/ediphy/img/indice.jpg)
Utilizando Ediphy podrás crear material didáctico on-line de forma fácil y luego exportarlo para su publicación en la plataforma que desees.

A la izquierda de la aplicación encontrarás la zona correspondiente al índice, donde podrás ver y editar la estructura del documento.
Un documento puede tener distinto tipo de **vistas**:
 * **Páginas**: Son similares a una página web convencional, con contenido alineado y una barra de *scroll* vertical para desplazarse por el contenido de la página.
 * **Diapositivas**: Están basadas en los slideshows tradicionales. Conservan la relación de aspecto y su contenido es flotante y escala con la pantalla.
Las **secciones** son directorios para agrupar y organizar mejor el contenido. Pueden contener tanto páginas como diapositivas, así como subsecciones.

El elemento cuyo contenido estás visualizando y editando aparecerá con el fondo más oscuro. Para cambiar de vista, haz clic sobre el elemento que desees pasar a primer plano. Si el elemento sobre el que estás haciendo clic es una sección, esta se desplegará/replegará para ocultar o mostrar su contenido según te convenga.

Para editar la estructura del índice puedes usar la barra de iconos de la parte inferior. Presta especial atención al elemento que tienes seleccionado (en azul) porque las modificaciones que introduzcas se harán a partir de éste. Las posibles acciones son:
  * **Crear sección**: Crea una sección nueva en el índice. Si el elemento seleccionado es una sección, la nueva sección creada será descendiente de ella. Si el elemento seleccionado es una vista (página o diapositiva), se creará al mismo nivel que ésta. Si no hay ningún elemento seleccionado, la sección se creará en el primer nivel.
  * **Crear página**: Crea una página nuevo en el índice. Si el elemento seleccionado es una sección, la nueva página creada será descendiente de ella. Si el elemento seleccionado es una vista, se creará al mismo nivel que ésta. Si no hay ningún elemento seleccionado, la página se creará en el primer nivel.
  * **Crear diapositiva**: Crea una diapositiva nueva en el índice. Si el elemento seleccionado es una sección, la nueva diapositiva creada será descendiente de ella. Si el elemento seleccionado es una página, se creará al mismo nivel que ésta. Si no hay ningún elemento seleccionado, la diapositiva se creará en el primer nivel. Puedes crear una diapositiva en blanco o utilizar una de las plantillas propuestas; una vez creada podrás modificarla a tu gusto.
  * **Eliminar**: Borra el elemento selecionado tras pedir confirmación.

No te preocupes si creas un elemento en la zona equivocada; siempre puedes arrastrarlo y moverlo a donde quieras.

En la mitad inferior del índice hay una zona reservada a **Vistas contenidas**. Las vistas contenidas son páginas especiales que se crean desde algunos _plugins_, como se detallará más adelante. Puedes eliminarlas igual que las demás páginas, pero no puedes crearlas utilizando los botones anteriormente mostrados.

Puedes cambiar el nombre de todas las secciones y vistas (y también las vistas contenidas) haciendo doble clic sobre el nombre del elemento. 

Al hacer clic sobre una vista se puede ver y editar su contenido, que aparecerá en el canvas.
Llamamos canvas a la zona central de edición, que ocupa la mayor parte de la pantalla. Como se puede observar, en el canvas se encuentra el encabezado de la página.
Antes de presentar las distintas clases de contenido que puede tener una página o una diapositiva, podemos configurar la vista en la _toolbar_.
La _toolbar_ se sitúa a la derecha de todo de la aplicación. Haciendo clic en el icono de la tuerca podemos abrirla o cerrarla.

En la _toolbar_ de las páginas encontramos distintos paneles, cada uno con distintas opciones:
  * **Fondo**: Permite personalizar el fondo de la vista. En las páginas sólo podrás modificar el color. En las diapositivas podrás, además, escoger una imagen de fondo.
  * **Generales**: Permite configurar cómo se visualiza la vista en el índice.
      * **Incluir en el documento**: Si desactivas esta opción, la vista se convertirá en privada. Es decir, podrás editarla pero no se mostrará al previsualizar el documento o al exportarlo.
      * **Nombre de la página**: Modifica el nombre de la vista en el índice (equivalente al doble clic del que se habló antes).
  * **Cabecera**: Permite configurar la cabecera de la vista que se muestra en el canvas.
      * **Título documento**: Elige si deseas mostrar el título del documento en la cabecera de la vista. Recuerda que puedes modificar el título global del documento creado en la esquina superior izquierda de la aplicación, haciendo doble clic sobre el nombre o, si tienes activada esta opción el la _toolbar_ puedes editarlo haciendo doble clic sobre el título en el canvas.
      * **Titulo página/diapositiva**: Decide si deseas mostrar el título de la vista en la cabecera. Por defecto llevará el mismo título que en el índice, pero puedes modificarlo a tu gusto, tanto desde la _toolbar_ como desde el canvas.
      * **Subtítulo**: Decide si deseas mostrar un subtítulo bajo el título de la página en la cabecera. Puedes modificarlo a tu gusto, tanto desde la _toolbar_ como desde el canvas.
      * **Breadcrumb**: Muestra en la cabecera la jerarquía de secciones en las que se encuentra la vista actual.
      * **Nº de página/diapositiva**: Muestra en la cabecera el nº de página/diapositiva (introducir manualmente).
  * **Puntuación**: Si estás elaborando material educativo en el que te interese que exista una puntuación y un control del progreso de los alumnos, en esta sección podrás configurar cual es el peso de la página o diapositiva con respecto al total del documento. Por defecto, todas las vistas tienen un peso de 10.

   Una vez que ya has configurado tu vista estás listo para crear contenido en ella. Continúa en la siguiente sección para aprender como funcionan los _**Plugins**_.




