# Entrega 3
## Nuevas Funcionalidades
* Cuenta de usuario 'Admin'
* Dar de alta usuarios técnicos
* Cambiar contraseña
* Cambiar contraseña de otros usuarios (desde Admin)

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

## Modificaciones/Mejoras
* Una órden de reparación está asociada a el usuario (técnico) que la haya creado.
* Permisos: Los usuarios sólo pueden modificar (Cargar presupuesto / cambiar estado) de las órdenes que les pertenecen (a excepción del usuario 'Admin').
* Ahora las contraseñas se guardan cifradas en la base de datos. También 'Usuario' y 'Contraseña' son case sensitive a la hora de identificarse en el sistema.
* El tipo de 'DNI' en una orden fue cambiado a String.
* Pantalla para cuando se trata de acceder al presupuesto de una orden que no existe.
* Diálogo de confirmación de la decisión del usuario al momento de aprobar una reparación.
* Alerta de advertencia si se trata de cargar un presupuesto con alguno de los dos campos vacíos.
* Mejoras en las vistas de pantalla de carga de presupuesto, pantalla de cambio de estado, pantalla de ruta inválida, alertas y pantalla de aprobación de presupuesto.

## Casos de uso
![](https://raw.github.com/CamilaSosa96/e-fix-doc/master/./casosdeusov3.png)
* **[NUEVO] Usuario Admin:** Se puede ingresar a la cuenta de usuario admin a través de [Usuario: Admin, Contraseña: root]. Este usuario tiene todos los permisos sobre cualquier orden y también puede dar de alta usuarios regulares. 
* **[NUEVO] Crear Usuario:** El usuario Admin puede dar de alta a un usuario regular, utilizando el botón 'Crear nuevo usuario' que se presenta en la pantalla de inicio. Se levantará una ventana en donde se deberán ingresar el nombre de usuario y la contraseña del nuevo usuario a crear. Luego presionar el botón 'Crear' para hacer efectiva el alta.
* **[NUEVO] Cambiar contraseña:** Un usuario puede cambiar su contraseña presionando el botón con el ícono de llave que se encuentra en el lado derecho de la barra de herramientas. Se levantará una ventana en dónde deberá ingresar su contraseña actual, y dos veces su nueva contraseña. Si los datos son correctos, se lo llevará a la pantalla de log in para que inicie sesión con su nueva contraseña.
* **[NUEVO] Cambiar contraseña de otro usuario:** El usuario Admin puede cambiar la otro usuario desde la pantalla de cambio de contraseña. Allí tendrá un componente extra en donde se encuentra esta funcionalidad. Deberá ingresar su contraseña, el nombre del usuario a realizar el cambio, y la contraseña nueva de este. Si los datos son correctos será notificado al respecto. También se le notificará si es que el usuario no existe.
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

## Arquitectura
![](https://raw.github.com/CamilaSosa96/e-fix-doc/master/./arquitectura.jpg)