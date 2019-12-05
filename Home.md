# Cómo utilizar el Plugin


_1)_  El plugin se ejecuta presionando su icono en la barra de herramientas

![](https://raw.githubusercontent.com/usig/pluginQGIsnormalizadorCABA/master/Imagenes%20Uso/1.png)


_2)_ Si no hay capas cargadas o ningún proyecto abierto aparecerá el siguiente mensaje solicitándolo

![](https://raw.githubusercontent.com/usig/pluginQGIsnormalizadorCABA/master/Imagenes%20Uso/2.png)

_3)_ Por lo que se tendrá que cargar un archivo csv de la siguiente manera:
Clickeamos el siguiente icono

![](https://raw.githubusercontent.com/usig/pluginQGIsnormalizadorCABA/master/Imagenes%20Uso/3.png)

Y luego elegimos el archivo CSV a normalizar (el nombre del archivo no debe tener caracteres especiales)

![](https://raw.githubusercontent.com/usig/pluginQGIsnormalizadorCABA/master/Imagenes%20Uso/4.png)

Seleccionar el Archivo

![](https://raw.githubusercontent.com/usig/pluginQGIsnormalizadorCABA/master/Imagenes%20Uso/5.png)

_4)_ Es muy importante elegir correctamente el delimitador del archivo para no tener problemas más adelante

![](https://raw.githubusercontent.com/usig/pluginQGIsnormalizadorCABA/master/Imagenes%20Uso/6.png)

_5)_ Una vez cargado darle a “añadir”

![](https://raw.githubusercontent.com/usig/pluginQGIsnormalizadorCABA/master/Imagenes%20Uso/7.png)

_6)_ La capa tiene que quedar de esta manera

![](https://raw.githubusercontent.com/usig/pluginQGIsnormalizadorCABA/master/Imagenes%20Uso/8.png)

_7)_ Luego le clickear al icono del Plugin

![](https://raw.githubusercontent.com/usig/pluginQGIsnormalizadorCABA/master/Imagenes%20Uso/9.png)

_8)_ Aparecerá el siguiente widget donde tendremos que seleccionar la capa a normalizar. Siempre aparecerá una capa por defecto. 

![](https://raw.githubusercontent.com/usig/pluginQGIsnormalizadorCABA/master/Imagenes%20Uso/10.png)

En caso de seleccionar una capa que no pertenezca a un archivo csv aparecerá el siguiente mensaje

![](https://raw.githubusercontent.com/usig/pluginQGIsnormalizadorCABA/master/Imagenes%20Uso/11.png)

El nombre del archivo no debe poseer caracteres especiales, de ser así se va solicitar que se cambie el mismo para normalizar

![](https://raw.githubusercontent.com/usig/pluginQGIsnormalizadorCABA/master/Imagenes%20Uso/12.png)

_9)_ Después de seleccionar la capa, se elige el campo correspondiente a la direcciones con las que se va a normalizar

![](https://raw.githubusercontent.com/usig/pluginQGIsnormalizadorCABA/master/Imagenes%20Uso/13.png)

_10)_ Luego de clickear a Aceptar, aparecerá el siguiente mensaje el cual indicará que el archivo se está normalizando. El proceso de normalizar puede tardar unos minutos.

![](https://raw.githubusercontent.com/usig/pluginQGIsnormalizadorCABA/master/Imagenes%20Uso/14.png)

En caso de haber seleccionado un campo incorrecto aparecerá el siguiente mensaje y se tendrá que seleccionar la capa y el campo nuevamente

![](https://raw.githubusercontent.com/usig/pluginQGIsnormalizadorCABA/master/Imagenes%20Uso/15.png)

En cambio, si el campo seleccionado fue el correcto, luego de unos minutos el plugin se solicitará seleccionar el sistema de referencias de coordenadas

![](https://raw.githubusercontent.com/usig/pluginQGIsnormalizadorCABA/master/Imagenes%20Uso/16.png)

_11)_ Por último, aparecerá el widget que indica que la normalización ha sido completada, además de indicar la cantidad de errores que hubo en los registros (en caso de que haya una dirección errónea) y la ruta correspondiente al archivo normalizado

![](https://raw.githubusercontent.com/usig/pluginQGIsnormalizadorCABA/master/Imagenes%20Uso/17.png)

La capa y archivo normalizado tienen el mismo nombre que la capa original solo que se le agrega la palabra “Normalizado” al final. La lista de capas quedará de la siguiente manera:

![](https://raw.githubusercontent.com/usig/pluginQGIsnormalizadorCABA/master/Imagenes%20Uso/19.png)

## Exportar archivo normalizado
Una vez se tiene el archivo normalizado lo seleccionamos y le damos click derecho

![](https://raw.githubusercontent.com/usig/pluginQGIsnormalizadorCABA/master/Imagenes%20Uso/20.png)

Seleccionar “Exportar” y “Guardar objetos como…”

![](https://raw.githubusercontent.com/usig/pluginQGIsnormalizadorCABA/master/Imagenes%20Uso/21.png)

### Archivo Shape
Seleccionar el formato “Archivo shape de ESRI”, elegir la ruta donde se guardará el archivo con el nombre deseado y verificar que el sistema de referencias de coordenadas correcto

![](https://raw.githubusercontent.com/usig/pluginQGIsnormalizadorCABA/master/Imagenes%20Uso/22.png)

Clickeamos en aceptar y se creará el archivo. Ahora, la lista de capas quedará de la siguiente forma

![](https://raw.githubusercontent.com/usig/pluginQGIsnormalizadorCABA/master/Imagenes%20Uso/23.png)

### Archivo GeoJson
Seleccionar el formato “GeoJSON”, se tiene que elegir la ruta donde se guardará el archivo con el nombre deseado y verificar que el sistema de referencias de coordenadas correcto

![](https://raw.githubusercontent.com/usig/pluginQGIsnormalizadorCABA/master/Imagenes%20Uso/24.png)

Clickear en aceptar y se creará el archivo. Ahora, la lista de capas quedará de la siguiente forma

![](https://raw.githubusercontent.com/usig/pluginQGIsnormalizadorCABA/master/Imagenes%20Uso/25.png)