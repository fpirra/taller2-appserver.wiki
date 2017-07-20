# Instrucciones

Descargar el repositorio completo

> sudo git clone https://github.com/fpirra/taller2-appserver.git

Dirigirse a la carpeta root del proyecto

> cd taller2-appserver

Construir la imagen Docker

> sudo docker build .

Luego, ejecutar la imagen con:

> sudo docker run -p 9900:9900 <id_imagen>

Para verificar que este todo corriendo correctamente, ingresar en la pagina:

> localhost:9900

Extra: Para ejecutar por puerto 80, pero que internamente utiliza el 9900, podria darse el caso en que usemos AWS, podemos ejecutar sudo docker run -p 80:9900 <id_imagen>

