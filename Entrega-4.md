# Entrega 4
## Nuevas Funcionalidades
* Autorizar envío de mail (desde Admin)
* Editar preferencias de envio (desde Admin)
* Editar información (desde Admin) 

## Funcionalidades Existentes
* Ingresar al sistema E-Fix
* Cerrar sesión
* Crear una orden de reparación
* Visualizar todas las órdenes
* Buscar una orden
* Visualizar la información de una orden
* Cambiar el estado de una orden
* Carga de presupuesto a una orden de reparación
* Aprobación del presupuesto por parte del cliente
* Dar de alta usuarios técnicos
* Cambiar contraseña
* Cambiar contraseña de otros usuarios (desde Admin)

## Modificaciones/Mejoras
* Ahora la creación, cambio de estado y envío de presupuesto de una orden, envían un correo al cliente notificando esta actualización (siempre y cuando el envío de email haya sido autori)

## Casos de uso
![](https://raw.github.com/CamilaSosa96/e-fix-doc/master/./actualizarimagen.png)
* **[NUEVO] Autorizar envío de mail:** El usuario Admin puede autorizar a E-FIX a enviar correos a los clientes cuando se actualicen los estados de sus órdenes. Desde la barra de herramientas, seleccionar el ícono de 'configuración'. En la pantalla de configuración, seleccionar 'Autorizar correo para envío de mail'. Allí se encuentra la funcionalidad y el instructivo para que el administrador autorize a E-FIX a usar una cuenta de gmail. 
* **[NUEVO] Editar preferencias de envío:** El Admin puede elegir qué actualizaciones de estado se le notifiquen al cliente. Desde la pantalla de configuración, puede seleccionar una serie de casillas con los distintos estados que puede tener una orden. Si la casilla está tildada, significa que se le notificará al cliente cuando su orden esté en dicho estado.
* **[NUEVO] Editar información:** Desde la pantalla de configuración, el usuario Admin puede editar la información de la empresa (nombre, correo electrónico y teléfono), esta información será utilizada en los correos que se le envien a los clientes.
* **Usuario Admin:** Se puede ingresar a la cuenta de usuario admin a través de [Usuario: Admin, Contraseña: root]. Este usuario tiene todos los permisos sobre cualquier orden y también puede dar de alta usuarios regulares. 
* **Crear Usuario:** El usuario Admin puede dar de alta a un usuario regular, utilizando el botón 'Crear nuevo usuario' que se presenta en la pantalla de inicio. Se levantará una ventana en donde se deberán ingresar el nombre de usuario y la contraseña del nuevo usuario a crear. Luego presionar el botón 'Crear' para hacer efectiva el alta.
* **Cambiar contraseña:** Un usuario puede cambiar su contraseña presionando el botón con el ícono de llave que se encuentra en el lado derecho de la barra de herramientas. Se levantará una ventana en dónde deberá ingresar su contraseña actual, y dos veces su nueva contraseña. Si los datos son correctos, se lo llevará a la pantalla de log in para que inicie sesión con su nueva contraseña.
* **Cambiar contraseña de otro usuario:** El usuario Admin puede cambiar la otro usuario desde la pantalla de cambio de contraseña. Allí tendrá un componente extra en donde se encuentra esta funcionalidad. Deberá ingresar su contraseña, el nombre del usuario a realizar el cambio, y la contraseña nueva de este. Si los datos son correctos será notificado al respecto. También se le notificará si es que el usuario no existe.
* **Ingresar al sistema E-Fix:** El técnico puede ingresar al sistema desde la pantalla de Log In, ingresando su usuario y contraseña. Si los datos son erróneos, se notifica al usuario al respecto.
* **Cerrar sesión:** El técnico puede cerrar la sesión utilizando el botón 'Log Out' que se encuentra en la barra de navegación de la aplicación, esto lo llevará a la pantalla de ingreso.
* **Crear una orden de reparación:** Desde la pantalla de inicio, el técnico puede seleccionar la opción "Crear orden", la cual lo llevará a una pantalla en donde debe ingresar los datos correspondientes: 
    * Nombre, DNI e e-mail del cliente.
    * Tipo, marca, modelo y falla inicial del producto.
Es necesario completar todos los campos para que la orden pueda ser creada.
* **Ver todas las ordenes:** Desde la pantalla de inicio, el técnico puede seleccionar la opción "Ver todas las ordenes" que le mostrará una lista con todas las ordenes de reparación que se encuentran almacenadas en la base de datos del sistema.
* **Buscar una orden:** Desde la barra de navegación de la aplicación, es posible buscar una orden por su e-mail, ingresando un texto y tocando la lupa a la derecha de dicha barra para realizar la búsqueda. Se mostrará una lista de resultados, que son las órdenes cuyo e-mail contengan total o parcialmente el texto ingresado para la búsqueda.
* **Ver la información de una orden:** Desde las pantallas en las que se visualizan las órdenes, es posible mostrar toda la información de una orden, presionando su botón "Ver Información". Esto levantará una ventana con toda la información de la orden ingresada por el técnico a la hora de su creación, y además mostrará el ID de dicha orden (auto-generado por la base de datos) y el estado actual de la orden, junto a la fecha que fue modificado por última vez el mismo.
* **Cambiar el estado de una orden:** Desde las pantallas en las que se visualizan las órdenes, es posible cambiar el estado de una orden, presionando su botón "Cambiar estado". Esto nos llevará a una ventana en donde a través de un selector, es posible elegir a qué estado queremos cambiar, y con un botón "Aceptar" para aplicar y guardar este cambio.
* **Cargar el presupuesto de una orden:** Desde las pantallas en las que se visualizan las órdenes, es posible cargar el presupuesto de una orden, presionando su botón "Cargar presupuesto". Esto nos llevará a una ventana en donde se podrá ingresar el diagnóstico del producto a reparar, y cuánto costaría su reparación. Al presionar "Aceptar", el estado de la orden cambiará a "Esperando aprobación de presupuesto" y los datos anteriormente ingresados se guardaran en la información de la orden.
* **Aprobar reparación:** El cliente podrá aprobar o no una reparación, accediendo a un url con el formato "/budget/id/dni", en donde 'id' es el número de orden, y 'dni' el número de DNI del cliente. Al acceder a esta pantalla se le informará al cliente la falla del producto y el costo que tendría la reparación. El cliente puede presionar el botón 'Aceptar' para cambiar el estado de la orden a 'En reparación', o bien 'Rechazar' para cambiar el estado de la orden a 'Listo para retirar sin reparar'.