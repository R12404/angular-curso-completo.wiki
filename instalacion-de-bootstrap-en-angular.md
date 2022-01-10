https://getbootstrap.com/ 
En el anterior link se encuentra toda la documentacion de cómo usar bootstrap

Para manejar bootstrap en angular primero debemos instalar bootstrap en nuestros modulos de node (node_modules).

# Pasos para instalar bootstrap en un proyecto angular
1- Sobre el proyecto abrir una terminal de comandos
2- Ejecutar el siguiente comando npm install bootstrap --save (el --save es para que se guarde en la carpeta de node_modules de nuestro proyecto).
3- Si la version de bootstrap es menor a la 5, entonces, installar los paquetes de jquery y popper.js a través de los comandos: npm install jquery --save y npm install popper.js --save
4- Podemos instalar todo en una sola linea a través del comando: npm i bootstrap jquery popper.js --save
5- Ir a angular.json y buscar el apartado de style y scripts, luego proporcionar los nuevos cambios de la siguiente manera: 
"styles": [
  "src/styles.css",
  "node_modules/bootstrap/dist/css/bootstrap.min.css" (Esto es lo que agregamos)
 ],
"scripts": [
  "node_modules/jquery/dist/jquery.slim.min.js", (Esto solo será necesario si tenemos una version de bootstrap menor a 5)
  "node_modules/popper.js/dist/umd/popper.min.js" (Esto solo será necesario si tenemos una version de bootstrap menor a 5)
  "node_modules/bootstrap/dist/js/bootstrap.min.js"
]
