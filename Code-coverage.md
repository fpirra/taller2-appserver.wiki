# Pasos para visualizar 

1) Compilar el servidor como se indica en el apartado de instalacion

2) Una vez compilado, ejecutar la siguiente linea, estando situados en la carpeta 'build':

> lcov --capture --directory tests/ --output-file coverage.info

Esto lo que hará es generar un archivo con la información recolectada.

4) Luego, vamos a generar una visualización en html, también situados en la carpeta 'build':

> genhtml coverage.info --output-directory out

5) Por ultimo, visualizamos el reporte generado:

> google-chrome out/index.html 

 