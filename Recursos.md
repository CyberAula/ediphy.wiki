Los recursos del tema son las imágenes empleadas como fondo de diapositivas en las plantillas o las usadas en las instancias de plugin de imagen del tema. Estas imágenes se guardan en el directorio ```dist/<nombreDelTema>/```. Para mejorar la experiencia de usuario y la agilidad de la herramienta en la carga dinámica de recursos, se recomienda lo siguiente:
- Limitar el tamaño de las imágenes de fondo de las plantillas a 1920x1080 para el formato 16:9 y a 1440x1080 para el formato 4:3. 
- Para las imágenes por defecto de las instancias de plugin imagen, utilizar tamaños acordes al de la caja.
- Priorizar el uso de formato JPEG progresivo. Este formato permita una carga inicial rápida de la imagen que gana nitidez de forma dinámica hasta lograr la carga completa. Ten en cuenta que en este formato se pierden las posibles regiones transparentes de la imagen. En esos casos se recomienda el uso del formato PNG. 

## Script de compresión
Para agilizar el proceso de optimización de los recursos se provee un script de compresión de imágenes escrito en Python (```compress.py```). En futuras versiones de la herramienta se integrará todo el proceso de compresión dentro de la herramienta CLI. 