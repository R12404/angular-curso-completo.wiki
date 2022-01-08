event binding nos permite escuchar los eventos de nuestros componentes html, por ejemplo cuando pulsamos las letras de nuestro teclado, cuando damos click con nuestro raton, cuando presionamos una pantalla, etc.

Esto es similar al onclick en jacascript
Mirar ejemplo en el componente de personas en el (click) = 'agregarPersona()'

Para capturar informacion proporcionada a un elemento de tipo input lo hacemos de la siguiente manera dar un even al input de la siguiente manera (input) = 'modificarPersona($event)' el '$event' es la variable que se utiliza en angular para capturar la informacion de un input text o cualquier elemento html que proporcione informacion y querramos capturarla