## Página de login
  * El email corresponde al nombre de usuario "Manu" y la contraseña cualquiera con algún carácter, no se ha realizado una implementación de Spring-security con JWT por cuestiones de tiempo. Por lo que para poder demostrar el funcionamiento de la aplicación he optado por esta opción y queda pendiente para una futura versión. Si entramos con otro nombre de usuario, no podremos ver los pedidos de "Manu" pero si podremos crear nuevos y ver los del nuevo usuario.
![imagen](https://user-images.githubusercontent.com/36452194/59570505-62977580-9099-11e9-97f6-6c659dbdde17.png)

## Funcionamiento global
* Navegación primaria:
  * En la parte inferior disponemos de otro menú de "Tabs" que nos cambiará el tipo de recurso o funcionalidad que deseamos utilizar.
* Navegación secundaria:
  * En la parte superior disponemos de un menú de "Tabs" que nos permitirá filtrar los recursos que son visibles en la página. Por ejemplo, en la creación de pedidos, podremos filtrar el tipo de plato para añadir( Primer plato, Postre, ...)

## Crear pedido
![imagen](https://user-images.githubusercontent.com/36452194/59570554-5c55c900-909a-11e9-8712-aa0b52ecef66.png)
  * En la parte superior tendremos mediante botones todos los platos disponibles filtrados por el tab seleccionado. Al pulsarlo se añadirá a la parte superior de la tabla.
  * En la parte centrar dispondremos de una tabla con todos los platos seleccionados con su nombre, unidades, precio unitario y precio total. Como última columna ofrecemos acciones rápidas como incrementar/decrementar la cantidad de unidades o borrar todas las unidades del pedido.
  * En la parte inferior, aparecen 3 botones para confirmar el pedido(nos pide confirmación y obtendremos su id), cancelar la comanda y el último que nos informa del precio total del pedido.
  * Se ha optado por esta disposición de botones ya que el escenario es una cafetería y he buscado que disponga de todas las opciones necesarias a golpe de click como mucho 2. 
  * Si la lista de platos es muy grande, habría que rediseñar la botonera de platos si los dispositivos tienen una pantalla demasiado pequeña. Pero normalmente la oferta no suele ser muy elevada por tipo de plato.

## Carta
![imagen](https://user-images.githubusercontent.com/36452194/59570654-e94d5200-909b-11e9-961d-3176c6079588.png)
  * Aquí se muestran todos los platos disponibles en la carta, pudiendo filtrarlos para mostrar algún tipo en concreto.
  * En el botón marrón podremos crear nuevos platos, al pulsarlo nos cargará un Modal con un formulario para añadir la información. Al crearse, se mostrará al usuario que dicho plato se ha creado, pero no se cerrará el modal por si quiere seguir añadiendo nuevos platos. Al cerrar el modal, se recargará la lista con todos los platos añadidos.
![imagen](https://user-images.githubusercontent.com/36452194/59570681-56f97e00-909c-11e9-859b-ecbd5dee2873.png)
  * En la tabla centrar, toda la información de los platos más las opciones de actualizar(carga el modal de creación con los datos autocompletados) y nos muestra la opción de actualizar.

## Mis pedidos
![imagen](https://user-images.githubusercontent.com/36452194/59570739-20703300-909d-11e9-8638-b11705cb6e05.png)
  * Aquí podremos ver todos los pedidos creados por el usuario y ver su estado actual.
  * Los pedidos creados antes de las 11:00 tendrán fecha de creación y entrega igual, el resto la entrega será para el día siguiente.
  * Debemos tener en cuenta los estados y sus transiciones disponibles:
    * Estados: (EMITIDO, ENTREGADO, PAGADO Y CANCELADO)
    * Transiciones:
      * EMITIDO a ENTREGADO: proceso automático en servidor(no disponible al usuario).
      * EMITIDO a CANCELADO: corresponde la acción de la cruz roja. Debemos tener en cuenta que solo podremos cancelar si el pedido corresponde al día actual.(Fecha de entrega).
      * ENTREGADO a PAGADO: corresponde con la acción de la tarjeta morada.
      * El resto de transiciones no están permitidas.
  * Todos los pedidos dispondrán de una acción adicional que mostrará la información asociada a dicho pedido. 
![imagen](https://user-images.githubusercontent.com/36452194/59570816-3500fb00-909e-11e9-8118-325aed4b79ec.png)