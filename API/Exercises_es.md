Existe una categoría especial de plugins llamada **Evaluación** que permite insertar en los documentos ejercicios evaluables. Estos plugins tienen un panel adicional en la barra de herramientas que permite asignar una puntuación máxima del ejercicio sobre el total de ejercicios insertados en una misma página. Además, al insertar un plugin de esta categoría, en el visor aparecerá un botón para poder corregir las respuestas y que el usuario pueda obtener su puntuación.
Para desarrollar un plugin de este tipo es necesario tener en cuenta que hay que establecer una interfaz para que el autor del contenido pueda establecer la respuesta correcta al ejercicio y para que el usuario final también pueda indicar la respuesta que cree que es correcta. Para ello se debe hacer uso de las siguientes funciones y objetos que llegan como props a `getRenderTemplate`:

### Editor

#### getRenderTemplate(state, props)
El desarrolldor de plugins se debe encargar de mostrar la interfaz del ejercicio y de proporcionar una forma de que el autor establezca la respuesta correcta. Esto puede hacerse mediante inputs de HTML, botones, etc. 

* **`props.exercises`**: Este objeto contiene información sobre el ejercicio:
    * **`correctAnswer`**: Respuesta correcta establecida por el autor.
* **`props.setCorrectAnswer`**: Esta función permite indicar la respuesta correcta.

#### getConfig()
En esta función debes proporcionar una serie de valores específicos de esta categoría de plugins:

* **`category`**: La categoría a la que pertenece el plugin. Debe ser `evaluation`.
* **`defaultCorrectAnswer`**: Respuesta correcta por defecto del plugin.
* **`defaultCurrentAnswer`**:  Respuesta marcada por defecto del plugin. Es la que se marcará si el usuario no interactúa. Debe asegurarse que no se obtendrá un falso positivo si no introduce ninguna respuesta.

### Visor

#### getRenderTemplate(state, props)
En el visor, la interfaz del plugin no debe mostrar la respuesta correta sino permitir que los usuarios proporcionen la suya propia. Una vez que el ejerccio se haya completado se puede mostrar la respuesta correcta.

* **`props.setAnswer`**: Esta función permite indicar la respuesta del usuario.
* **`props.exercises`**: Este objeto contiene información sobre el ejercicio:
    * **`attempted`**: Indica si el ejercicio ha sido ya enviado para corrección.
    * **`score`**: Puntuación obtenida por el ejercicio.
    * **`correctAnswer`**: Respuesta correcta establecida por el autor.
    * **`currentAnswer`**: Respuesta establecida por el usuario.

#### checkAnswer(current, correct, state)
Esta función se llama cuando el usuario aprieta el botón de corregi la página. Si no proporcionas esta función, por defecto se corregirá el ejercicio en función del tipo de variable que sea la respuesta (si es un nº, un array, etc.), pero puedes sobreescribirla y proveer tu propia función de corrección para cada plugin específico. La función recibe como argumentos la respuesta proporcionada por el usuario (`current`), la respuesta correcta (`correct`), y el estado (`state`) de la caja. Puedes calcular la puntuación en función de estos valores y devolver un valor entre 0 y 1.


Es importante mencionar que los ejercicios pueden ser plugins complejos también. Esto es muy común ya que es útil que las preguntas y respuestas de los ejercicios puedan tener contenido que provenga de otros plugins como texto e imágenes. Consulta los plugins existentes para ver un ejemplo de esto.