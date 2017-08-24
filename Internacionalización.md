Toda la aplicación tiene acceso a la librería **i18next** de internacionalización. Las cadenas de texto traducidas se encuentran en la carpeta locales. Por el momento la aplicación se ofrece en inglés y castellano.
Los desarrolladores de plugins pueden definir sus cadenas de texto propias para su plugin en concreto, creando una carpeta `locales` con ficheros `en.js` y `es.js`.

Para importar la librería de traducción es necesario añadir la siguiente línea al principio del fichero javascript en el que deseemos usarla:
```javascript
import i18n from 'i18next';
```

 Un ejemplo de uso es el siguiente:
```javascript
i18n.t("clave")
```

En nuestros ficheros de `locales` habríamos definido previamente el valor en cada idioma de para la clave dada.