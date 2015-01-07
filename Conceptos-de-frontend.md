### Layout Layout: 
<p>es un grupo de Blocks organizados en forma de arbol </p>

### Block Block es: 
<p>todo modelo que tiene el metodo toHtml </p>

### Template: 
Lo archivos phtml solo deberian contener

1. Codigo HTML/CSS/Javascript
1. Llamadas de echo
1. Estructuras de control e iteracion
1. Llamdas a los metodos del Block

Cualquier otro codigo php mas complicado que la lista debe ser puesto en los metodos del lock.

### Fallback <p> Es la habilidad que tiene magento para buscar un template (archivo phtml) de forma ascendente, es decir primero busca el archivo en el tema configurado en el backend, luego en el tema default del paquete y finalmente en el paquete base </p>