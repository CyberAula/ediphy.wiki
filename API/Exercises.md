There is a special category of plugins called **Evaluation** that allows to insert exercises in Ediphy documents. These plugins have a special panel on the toolbar that make it possible to assign a maximum scor for the exercise out of the total of exercises inserted on the same view. Also, when inserting an instance of a plugin og this category, the viewer will show a submit button for correcting the answers and for the users to get their score and feedback.
In order to develop a plugin of this kind, you need to take into account that there needs to be an interface for the content author to establish the right answer to the exercise and for the final user to indicate what he or she thinks the right answer is. In order to do this, you can make use of the following functions and objects that arrive as props to `getRenderTemplate`:

### Editor

#### getRenderTemplate(state, props)
The plugin developer is in charge of displaying the exercise's interface and providing a way for the author to select the correct answer. This can be done through an HTML input of any kind, a button, etc. 
* **`props.exercises`**: This object contains the exercise information, including the established correct answer.
    * **`correctAnswer`**: Correct answer established by the author.
* **`props.setCorrectAnswer`**: This function allows to set a different correct answer. 

#### getConfig()
In this function you must provide a series of specific values for this category of plugins:
* **`category`**: The category that the plugin belongs to. It must be `evaluation`.
* **`defaultCorrectAnswer`**: Default correct answer of the plugin. 
* **`defaultCurrentAnswer`**:  Default selected answer for the plugin. It is the one that will be submitted if the user does not interact with it. You must assure a false positive will not happen in case the user does not introduce an aswer.

### Visor

#### getRenderTemplate(state, props)
In the viewer, the plugin's interface should show no answer and provide an interface for the users to provide their own. Once the exercise is complete you can show the correct answer.
* **`props.setAnswer`**: Function for recording the user's answer.
* **`props.exercises`**: This object contains the exercise information, including the established correct answer.
    * **`attempted`**: Whether the exercise has already been attempted or not.
    * **`score`**: Score that the user got for the exercise.
    * **`correctAnswer`**: Correct answer established by the author.
    * **`currentAnswer`**: Answer established by the user.

#### checkAnswer(current, correct, state)
This function will be called when the user hits the submit button of the page. If you do not provide it, it will correct it automatically regarding the type of the answer (whether it's a number, an array, etc), but you can provide your own correction function for your specific plugin.
The function receives as an argument the answer the user provided (`current`), the correct answer (`correct`), and the `state` of the box. You may calculate the score for the exercise and return a value ranging from 0 to 1.


It is important to mention that exercises can be complex plugins too. This is very common since it is useful that question statements and answers can have content from other plugins such as text and images. You can check the existing plugins as an example.