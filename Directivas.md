Una directiva nos permite modificar la informaciòn que mostramos en nuestra plantilla

# DIRECTIVA NGIF

La directiva "ngIf" nos permite de manera condicional podamos agregar contenido a nuestra plantilla basado en una condicion. Si la condicion es verdadera, entonces se muestra cierto contenido, pero si la condicion es falsa entonces se oculta ese contenido. Mirar ejemplo en mi-primera-app componente de personas.

Agregar un else a la directiva ngIf esto lo hacemos a través de un identificador para que se reconozca a linea de codigo que debe segir en caso de que no se cumpla la condición, ejemplo:
<span *ngIf="mostrar; else sinPersona">{{ mensaje}} con el titulo de: {{titulo}}</span> 
<ng-template #sinPersona>No se ha agregado ninguna persona</ng-template>

# DIRECTIVA NGFOR
Nos permitira iterar sobre un arreglo y mostrar sus elementos si asi lo deseamos 
Mirar ejemplo en la app de listado de Personas, componente de app


 
