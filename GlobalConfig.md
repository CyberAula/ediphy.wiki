In the app state some parameters are gathered that affect the global configuration of the course. These parameters can be edited through the provided interface for this purpose: in the Menu >> Global Configuration. Editable properties are the following:

* **`title`**: Course title.
* **`author`**: Course auther.
* **`descripción`**: Course description.
* **`canvasRatio`**: Aspect ratio for the `slides`. It can be 4/3 or 16/9
* **`visorNav`**: Visor navigation. It has two parts:
    * **`player`**: Navigation keys in the visor (`true` or `false`).
    * **`sidebar`**: Lateral navigation bar in the visor (`true` or `false`)
* **`language`**: Language code of the course. Example: `es` for Spanish.
* **`trackProgess`**: Monitoring course visualization progress (`true` or `false`).
* **`age`**: Recomended age range
    * **`min`**: Minimum age
    * **`max`**: Maximum age
* **`context`**: Context where course is located. It can take either one of these values: `school`, `higher education`, `training` or `other`.
* **`rights`**: Course license. [Ver](https://creativecommons.org/licenses/?lang=en).
* **`keywords`**: Keywords to find the course. Example `['biology', 'secundary', 'genetics', 'anatomy']`
* **`typicalLearningTime`**: Typical learning time
    * **`h`**: Number of hours.
    * **`m`**: Number of minutes.
    * **`s`**: Number of seconds.
* **`version`**: Course version. Example: `'1.0.0'`. Transparent for the user.
* **`status`**: Course state. One of these values: `draft`, `final` , `revised`, `unavailable`.
* **`structure`**: Course structure. Always `linear`.
* **`difficulty`**: Course difficulty. One of these values: `very easy`, `easy`, `medium`, `difficult`, `very difficult`.

The following example of the complete `globalConfig` object:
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

Many properties are inherited from the de facto standard of the e-learning sector ([SCORM](https://www.adlnet.gov/public/uploads/SCORM_Users_Guide_for_Programmers.pdf)).
