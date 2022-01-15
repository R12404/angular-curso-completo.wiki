# Diferencias en local reference y two way binding 
Con two way binding podemos modificar la informacion del lado del componente y que esta información se refleje en nuestra plantilla y viceversa.

Local reference solo los permite enviar información de nuestra plantilla hacia nuestro componente.

# Local reference 
Local reference es similar es solo declarar un identificador a los elementos y cuando necesitemos procesarlos en un metodo solo los pasamos directamente desde la plantilla y luego especificamos su tipo y accedemos a sus valores.

Ejemplo: 

   <div class="form-group col-md-2">
      <label for="nombre" class="sr-only">Nombre</label>
      <input 
      type="text" 
      class="form-control" 
      id="nombre" 
      name="nombre" 
      placeholder="Nombre" 
      #nombreInput > (Esto es local reference)
    </div>

    <div class="form-group col-md-2">
      <label for="apellido" class="sr-only">Apellido</label>
      <input type="text" 
      class="form-control" 
      id="apellido" dsdsd
      name="apellido" 
      placeholder="Apellido" #apellidoInput > 
    </div>

    <div class="col">
      <button type="submit" class="btn btn-dprimary" (click) = 
      "agregarPersona(nombreInput, apellidoInput)">Agregar</button>
                    Aquí los pasamos como parametros 
    </div> 

# De esta manera los utilizamos en el metodo

    agregarPersona(nombreInput: HTMLInputElement, apellidoInput: HTMLInputElement){
    let persona1 = new Persona(nombreInput.value, apellidoInput.value);

# Existe otra forma de utilizar local reference sin necesidad de pasar los identificadores como parametros del metodo.

Esto se logra inplementando el concepto de viewchild
Ejemplo: 

 <div class="form-group col-md-2">
      <label for="nombre" class="sr-only">Nombre</label>
      <input 
      type="text" 
      class="form-control" 
      id="nombre" 
      name="nombre" 
      placeholder="Nombre" 
      #nombreInput > (Esto es local reference)
    </div>

    <div class="form-group col-md-2">
      <label for="apellido" class="sr-only">Apellido</label>
      <input type="text" 
      class="form-control" 
      id="apellido" dsdsd
      name="apellido" 
      placeholder="Apellido" 
      #apellidoInput > 
    </div>

    <div class="col">
      <button type="submit" class="btn btn-dprimary" (click) = 
      "agregarPersona()">Agregar</button>
                   Ya no los pasamos como parametros
    </div>

@ViewChild('nombreInput') nombre: ElementRef;
@ViewChild('apellidoInput') apellido: ElementRef;

agregarPersona2(){
let persona1 = new Persona(this.nombre.nativeElement.value, this.apellido.nativeElement.value);
}
