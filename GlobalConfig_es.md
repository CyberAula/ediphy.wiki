En el estado de la aplicación se recogen algunos parámetros que afectan a la configuración global del documento. Estos parámetros se pueden editar a través de la interfaz proporcionada para este fin: en Menú >> Configuración Global. Las propiedades esditables son las siguientes:

* **`title`**: Título del documento.
* **`author`**: Autor del documento.
* **`descripción`**: Descripción del documento.
* **`canvasRatio`**: Aspect ratio para las `slides`. Puede valer 4/3 o 16/9
* **`visorNav`**: Navegación en el visor. Consta de dos partes:
    * **`player`**: Flechas de navegación en el visor (`true` o `false`).
    * **`sidebar`**: Barra lateral de navegación en el visor (`true` o `false`)
    * **`keyBindings`**: Maneja la navegación con las flechas del teclado (`true` o `false`)
* **`language`**: Código del idioma del documento. Ejemplo: `es` para español.
* **`trackProgess`**: Monitorizar progreso del documento en visualización (`true` o `false`).
* **`age`**: Rango de edad recomendada
    * **`min`**: Edad mínima
    * **`max`**: Edad máxima
* **`context`**: Contexto en el que se ubica el documento. Puede tomar uno de estos valores: `school` (colegio), `higher education` (universidad), `training` (formación) u `other` (otro).
* **`rights`**: Licencia del documento. [Ver](https://creativecommons.org/licenses/?lang=es).
* **`keywords`**: Palabras clave para encontrar el documento. Ejemplo `['biología', 'secundaria', 'genética', 'anatomía']`
* **`typicalLearningTime`**: Tiempo típico de aprendizaje
    * **`h`**: Número de horas.
    * **`m`**: Número de minutos.
    * **`s`**: Número de segundos.
* **`version`**: Versión del documento. Ejemplo: `'1.0.0'`. Transparente al usuario por ahora.
* **`status`**: Estado del documento. Uno de estos valores: `draft` (borrador), `final` (terminado), `revised` (revisión), `unavailable` (no disponible).
* **`structure`**: Estructura del documento. Siempre es lineal (`linear`)
* **`difficulty`**: Dificultad del documento. Uno de estos valores: `very easy` (muy fácil), `easy` (fácil), `medium` (dificultad media), `difficult` (difícil), `very difficult` (muy difícil).
* **`minTimeProgress`**: Tiempo mínimo que el usuario tiene que permanecer en una página para considerarse completa.
* **`thumbnail`**: Miniatura del documento.

A continuación un ejemplo del objeto `globalConfig` completo:
```javascript
globalConfig: {
	title: 'Documento de biología',
	author: 'Profe',
	description: 'Biología para principiantes. En este documento se hace una introducción teórica al ...',
	canvasRatio: 16 / 9,
	visorNav: {
		player: true,
		sidebar: true,
		keyBindings: true
	},
	trackProgess: true,
	age: {
		min: 0,
		max: 100
	},
	context: 'school',
	rights: "public",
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
	thumbnail: '',
	structure: 'linear',
	minTimeProgress: 10
}
```

Muchas propiedades son heredadas del estándar de facto en el sector de e-Learning ([SCORM](https://www.adlnet.gov/public/uploads/SCORM_Users_Guide_for_Programmers.pdf)).
