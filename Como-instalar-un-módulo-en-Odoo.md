# ¿Cómo instalar un módulo en Odoo?

Accederemos por SSH o por SFTP y buscaremos la siguiente ruta: 

`/usr/lib/python2.7/site-packages/odoo/addons/`

Dentro de este directorio, copiaremos la carpeta con los archivos del módulos, previamente descargados del portal https://apps.odoo.com o por él desarrollador. En ambos casos, siempre será un ZIP que tendremos que descomprimir y subir. 

Tras subir los archivos, comprobaremos que los permisos de usuario y grupo son correctos (En este caso, deberán ser "root").

Si quieres cambiar la ruta por defecto de los módulos (addons), [en este vídeo se explica cómo cambiar la ruta](https://www.youtube.com/watch?v=QZgBu4dBP6E). 
