A continuación se describe la aplicación de automatización que permite la ejecución de pruebas de regresión visual automaticamente.

## Arquitectura
La arquitectura de la aplicación es la siguiente:

![Arquitectura](https://github.com/matrejos/PRUEBAS_AUTOMATICAS_SM_AT_TALLER6/blob/master/Arquitectura.png)

## Funcionamiento
Cuando cualquier usuario da click en el boton "Generar Reporte", automáticamente se ingresa al sitio "https://matrejos.github.io/PRUEBAS_AUTOMATICAS_SM_AT_TALLER6/VRT_colorPallete-master/palette.html" y se genera una paleta de colores, se toma un screenshot, luego se genera una segunda paleta de colores y se toma otro screenshot. Con estas dos imágnes, la aplicación realiza una comparación haciendo uso de ResembleJS y genere una nueva imagen donde se muestran las diferencias.

## DEMO
A continuación se presenta un video en el cual se grabó el funcionamiento de la aplicación:
![Demo](https://github.com/matrejos/PRUEBAS_AUTOMATICAS_SM_AT_TALLER6/blob/master/ResembleJS.gif)

