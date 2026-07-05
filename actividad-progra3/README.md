¿Para qué sirve el archivo package.json?

Package.json registra la informacion de dependencias de librerias que use, cada una con su version exacta.
Luego si llevo el proyecto a otro lado lo puedo volver a correr haciendo un npm install, y esto va a buscar
todas las librerias declaradas, bajarlas e instalarlas.

Tambien guarda los metadatos del proyecto.


¿Qué diferencia notaron entre ejecutar un archivo directamente con Node.js y levantar el servidor de React?


En Node.js el archivo se ejecuto directamente en la terminal de linux. Si quiero hacer algun cambio tengo que editar
el archivo App.js y volver a ejecutar el comando de "node App.js".

Con React, el codigo se ejecuto en el servidor, pudiendo verlo a traves del navegador. Los cambios hechos en el codigo de
App.jsx se vieron automaticamente en el navegador sin necesidad de hacer un refresh, fue inmediato.


.
Gaston Gayoso Cuesta.
