# E-FIX
### E-FIX es un gestor de órdenes de reparación cuyo objetivo es facilitar la documentación del proceso del servicio de reparación de un producto. Está pensado para que sea utilizado tanto por una persona que hace reparaciones de forma particular, como por una gran empresa de reparaciones.

## Características
### * Cuentas de usuario para cada técnico, un usuario administrador con más privilegios.
### * Poder crear órdenes de reparación con los datos del producto y del cliente.
### * Gestionar estas órdenes (buscarlas, borrarlas, modificarlas).
### * Cambio de estado de las órdenes. Una orden puede tener los siguientes estados: 
    - [Recibido] (El producto fue ingresado al sistema)
    - [Esperando aprobación de presupuesto] (Ya se revisó el producto y se le envía al cliente cuánto costaría repararlo)
    - [En reparación] (Si el presupuesto fue aprobado por el cliente)
    - [Listo para retirar sin reparar] (Si el presupuesto no fue aprobado por el cliente)
    - [Reparado] (Luego de completada la reparación)
    - [Reparación cancelada] (El cliente retiró su producto sin reparar) 
    - [Entregado] (El proceso de reparación terminó, el producto fue devuelto al cliente y se cobró la reparación)
### * Notificación por email al cliente ante cualquier cambio de estado. 
### * Email especial con link en donde se detalla la falla del producto, y elegirá si quiere aprobar el presupuesto.


## Posibles características futuras:
### * Administrar clientes (con historial de las reparaciones que se hicieron para el mismo).
### * Guardar logs de las actividades de cada usuario (técnico).
### * Generar archivo imprimible con la información de la orden, para entregar al cliente.


## Ejemplo de uso de la aplicación
### * El cliente viene con un producto descompuesto. El técnico se loguea en el sistema, y carga los datos del producto y del cliente. Se crea la orden de reparación.
### * Eventualmente el técnico revisa el producto e identifica la falla. Vuelve al sistema, busca la órden de reparación y cambia su estado, enviando la notificación al email del cliente con el link para que apruebe o no el presupuesto de la misma.
### * Si el cliente no lo aprueba, el estado cambiará automáticamente a  "Para retirar sin reparar", y volverá al lugar a retirar su producto.
### * Si el cliente lo aprueba, el estado cambiará automáticamente a "En reparación". Notificado de esto, el técnico procederá a reparar el producto.
### * Luego de que el producto sea reparado, el técnico cambiará el estado de la orden a "Reparado". Esto notificará al cliente que su producto está listo para retirar.
### * El cliente irá a retirar el producto, pagará por el servicio. El técnico cambia el estado de la orden a "Entregado".