ATRIBUTOS
-nombre: orden secuencial en la creacion
-fecha :se añade en los constructores de las clases heredadas
-realizada: por defecto no

 *OrdenReparacion:
-dronAReparar: dron que se ha estropeado
-estados anterior y posterior a ejecutar la orden

*OrdenSupervision:
-area: Area a supervisar(se genera aleatoriamente)
-encontrado=Se rellena en la funcion ejecutarOrden

FUNCIONES
- ejecutarOrden  *OrdenReparacion : aleatoriamente el dron estropeado se va a arreglar o no va a tener arreglo, guarda el estado posterior del dron y cambia la orden a realizada

-ejecutarOrden *OrdenSupervision: en el area a supervisar aleatoriamente se va a encontrar un posible hallazgo que se guarda en encontrado