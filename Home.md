# Propósito

**Qubo reparaciones** es una plataforma web, diseñada para que como administrador puedas crear y gestionar los pedidos de reparación de aparatos electrónicos. Esto incluye hacer el seguimiento en la cadena de reparadores y el manejo de presupuesto mediante mail con el cliente.

Esta aplicación está pensada para cualquier pequeña y mediana cadena de venta y reparaciones de aparatos electrónicos que busque mayor organización en sus reparaciones, trackeo de las tareas, y manejar más cuestiones propias en la gestión de un comercio que vende y repara productos electrónicos.

# Funcionalidades del sistema

### Como administrador

* Cuentas para usuario administrador
* Crear cuentas para técnicos
* Crear sucursales(?)
* Asignar técnicos a sucursales(?)
* El sistema debe avisar al administrador de los cambios de estado seleccionados para las ordenes elegidas.

### Como Técnico 
* Cargar los datos de un cliente nuevo. 
 > Nombre y apellido. 
 > Celular. 
 > Dirección(opcional). 
 > Mail(opcional).
* Crear un producto.
 > Nombre. Marca. Modelo. Nro de serie. Pulgadas(opcional). (???)
* Crear un pedido de reparación que tiene:
 > Producto. Cliente. Fecha de creación. Costo tentativo. Técnico que registra. Técnico que lo tiene actualmente. Detalle. Estado `CREADO`
* Agregar un presupuesto a un pedido de reparación. El presupuesto contiene:
 > Fecha de finalización. Si tiene la aceptación del cliente. Seña(opcional). Costo final. Detalle.
* Puede cambiar el estado del pedido de reparación entre lo siguientes:
* `CREADO` (Cuando se crea el pedido de reparación)
* `EN REVISION` (Acá se asigna un técnico y no cambia hasta no tener presupuesto o retirar sin reparar)
* `PRESUPUESTADO` (Esperando aceptación o no de presupuesto)
* `RETIRA SIN REPARAR` (Cuando no se acepta el presupuesto y se retira)
* `EN REPARACION` (Cuando el presupuesto fue aprobado)
* `REPARADO` (Listo par entregar)
* `ENTREGADO` (Cuando es entregado al cliente)
* Borrar o modificar los pedidos.
* Borrar o modificar los presupuestos.
* Listar todos los pedidos, filtrarlos y ordenarlos por fecha, cliente, producto, y estado.
* Fragmentar el costo entre lo que va al técnico y queda en la sucursal

# Funcionalidades futuras
* Control de stock
* Setear stock mínimo
* Inventario
* Ventas
* Reportes de ventas
* Reportes por productos
* Enviar boleto a la AFIP