## Características
La aplicación se diseño con las siguientes características
* Configuración asistida: la aplicación debe poder ejecutarse sin necesidad de modificar el código fuente. Para esto se implemento una clase destinada a almacenar distintas configuraciones (o parámetros) y una lógica de validación para solicitar los parámetros básicos de funcionamiento desde el mismo sitio web. La implementación de un administrador para estos parámetros quedó fuera del alcance del proyecto. Sin embargo, es posible eliminarlos o modificarlos desde el shell Python.
* Simplicidad: un elemento importante en el diseño funcional de la aplicación, fue mantenerla lo más simple posible. Para esto se diseño una única página donde siempre se mostrara el menú del día y el usuario (Ana) solo tuviera que ingresar las opciones del día. Adicionalmente a la carga de opciones de menú, desde esta misma página, Ana puede realizar el envío de los recordatorios. No se implemento un acceso a las elecciones de los usuarios debido a que esto no era un requerimiento.
* Validaciones: adicionalmente a la restricción horaria para la elección de las opciones de menú, se implementó una restricción de modificación para estas opciones una vez iniciado el envío de recordatorios. También se implementó una validación al obtener el listado de usuarios de Slack.
* Ejecución asíncrona: el envío asíncrono se resolvió usando el paquete asyncio permitiendo reducir el tiempo de respuesta de la acción de envío. Una vez que Ana inicia el envío asíncrono se le muestra un mensaje indicando que se inicio el proceso, pero no se implementó ninguna funcionalidad para refrescar este mensaje de forma automática. Sin embargo, si Ana refresca la página, el mensaje se actualizará si los envíos se completaron. Al evaluar otras opciones para la implementación de esta característica, se encontraron alternativas mucho más completas pero que comprometían el tiempo de entrega.
## Estructura del proyecto
A medida que se avanzó con el proyecto, el conocimiento del lenguaje y del framework, fui ordenando las diferentes clases y sus funcionalidades. Sin embargo, a medida que conocía más estos elementos encontré que quedó mucho por mejorar. El resumen de la estructura de archivos y directorios es:
```bash
+---cgv
|   |   settings.py
|   |   urls.py
\---meal
    |   admin.py
    |   apps.py
    |   forms.py
    |   models.py
    |   parameters.py
    |   slack.py
    |   tests.py
    |   urls.py
    |   views.py
    +---templates
    |   +---meal
    |   |       base_site.html
    |   |       day-menu-vote.html
    |   |       index.html
    |   |       settings.html
    |   |
    |   \---registration
    |           logged_out.html
    |           login.html
```
## Diagramas
Para resumir el funcionamiento de la aplicación y el modelo de datos elaboré dos diagramas de secuencia y generé el modelo de datos usando django-extensions y GraphViz.
### Modelo de datos
![Modelo de datos](https://github.com/cgvdiit/biwiser-test/blob/master/cgv/diagramas/meal_model.png)
### Diagramas de secuencia
* Ana
![Secuencia para Ana](https://github.com/cgvdiit/biwiser-test/blob/master/cgv/diagramas/Ana.png)
* Usuario
![Secuencia para un usuario](https://github.com/cgvdiit/biwiser-test/blob/master/cgv/diagramas/Usuario.png)