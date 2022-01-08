https://angular.io/guide/interpolation

Ejemplo de interpolacion en angular

currentCustomer = 'Maria';
ageCustomer: number = 28;
private name: string = 'Pablo'; (Cuando tenemos un atributo privado para llamarlo en el concepto de interpolacion lo hacemos a través de un metodo GET

get name(): string {
return this.name }


<h3> current customer: {{ currentCustomer }} </h3>
<p> age: {{ ageCustomer + 2 }} </p> (Aquí tambien podemos realizar expresiones matematicas. Solo si el valor que estamos mandando a llamar en la interpolacion es númerico)
<p> Name: {{ name() }} </p> (Esto se utiliza cuando tenemos un atributo privado)

Con interpolacion no solo podemos acceder a atributos de una clase, sino tambien a id de elementos html

