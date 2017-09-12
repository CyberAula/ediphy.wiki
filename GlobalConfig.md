En el estado de la aplicación se recogen algunos parámetros que afectan a la configuración global del curso. Estos parámetros se pueden editar a través de la interfaz proporcionada para este fin: en Menú >> Configuración Global. Las propiedades esditables son las siguientes:

* **`title`**: Título del curso.
* **`author`**: Autor del curso.
* **`descripción`**: Descripción del curso.
* **`canvasRatio`**: Aspect ratio para las `slides`. Puede valer 4/3 o 16/9
* **`visorNav`**: Navegación en el visor. Consta de dos partes:
    * **`player`**: Flechas de navegación en el visor (`true` o `false`).
    * **`sidebar`**: Barra lateral de navegación en el visor (`true` o `false`)
* **`language`**: Código del idioma del curso. Ejemplo: `es` para español.
* **`trackProgess`**: Monitorizar progreso del curso en visualización (`true` o `false`).
* **`age`**: Rango de edad recomendada
    * **`min`**: Edad mínima
    * **`max`**: Edad máxima
* **`context`**: Contexto en el que se ubica el curso. Puede tomar uno de estos valores: `school` (colegio), `higher education` (universidad), `training` (formación) u `other` (otro).
* **`rights`**: Licencia del curso. [Ver](https://creativecommons.org/licenses/?lang=es).
* **`keywords`**: Palabras clave para encontrar el curso. Ejemplo `['biología', 'secundaria', 'genética', 'anatomía']`
* **`typicalLearningTime`**: Tiempo típico de aprendizaje
    * **`h`**: Número de horas.
    * **`m`**: Número de minutos.
    * **`s`**: Número de segundos.
* **`version`**: Versión del curso. Ejemplo: `'1.0.0'`. Transparente al usuario por ahora.
* **`status`**: Estado del curso. Uno de estos valores: `draft` (borrador), `final` (terminado), `revised` (revisión), `unavailable` (no disponible).
* **`structure`**: Estructura del curso. Siempre es lineal (`linear`)
* **`difficulty`**: Dificultad del curso. Uno de estos valores: `very easy` (muy fácil), `easy` (fácil), `medium` (dificultad media), `difficult` (difícil), `very difficult` (muy difícil).

A continuación un ejemplo del objeto `globalConfig` completo:
```javascript
globalConfig: {
	title: 'Curso de biología',
	author: 'Profe',
	description: 'Biología para principiantes. En este curso se hace una introducción teórica al ...',
	canvasRatio: 16 / 9,
	visorNav: {
		player: true,
		sidebar: true
	},
	trackProgess: true,
	age: {
		min: 0,
		max: 100
	},
	context: 'school',
	rights: "Public Domain",
	keywords: [],
	typicalLearningTime: {
		h: 0,
		m: 0,
		s: 0
	},
	version: '1.0.0',
	status: 'draft',
	structure: 'linear',
	difficulty: 'easy'
}
```

Muchas propiedades son heredadas del estándar de facto en el sector de e-Learning ([SCORM](https://www.adlnet.gov/public/uploads/SCORM_Users_Guide_for_Programmers.pdf)).
