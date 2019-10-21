# Entrega 2
## Nuevas Funcionalidades
* Carga de presupuesto a una orden de reparación
* Aprobación del presupuesto por parte del cliente
* Cerrar sesión

## Funcionalidades Existentes
* Ingresar al sistema E-Fix
* Crear una orden de reparación
* Visualizar todas las órdenes
* Buscar una orden
* Visualizar la información de una orden
* Cambiar el estado de una orden

## Modificaciones/Mejoras
* Ahora el Ingreso al sistema E-Fix maneja sesiones. No se pueden visualizar o hacer modificaciones en los datos si el usuario no se encuentra identificado. También se extendió esta funcionalidad con la posibilidad de cerrar sesión.
* Se desacopló la carga de presupuesto en un nuevo componente. Ahora se puede enviar el presupuesto, junto al diagnóstico y el costo de la reparación.
* Mejoras visuales en las cajas con información de una orden, y en sus Pop ups: Pantalla de información, Pantalla de carga de presupuesto y pantalla de cambio de estado. También en pantalla de creación de orden.
* Se agrego una pantalla para las rutas inexistentes, que te da la posibilidad de volver al login/home.
* Si se trata de acceder a la pantalla de login, estando logueado, se redirige a home.

## Casos de uso
![](https://raw.github.com/CamilaSosa96/e-fix-doc/master/./casosdeusov2.jpg)
* **Ingresar al sistema E-Fix:** El técnico puede ingresar al sistema desde la pantalla de Log In, ingresando su usuario y contraseña. Si los datos son erróneos, se notifica al usuario al respecto.
* **[NUEVO] Cerrar sesión:** El técnico puede cerrar la sesión utilizando el botón 'Salir' que se encuentra en la barra de navegación de la aplicación, esto lo llevará a la pantalla de ingreso.
* **Crear una orden de reparación:** Desde la pantalla de inicio, el técnico puede seleccionar la opción "Crear orden", la cual lo llevará a una pantalla en donde debe ingresar los datos correspondientes: 
    * Nombre, DNI e e-mail del cliente.
    * Tipo, marca, modelo y falla inicial del producto.
Es necesario completar todos los campos para que la orden pueda ser creada.
* **Ver todas las ordenes:** Desde la pantalla de inicio, el técnico puede seleccionar la opción "Ver todas las ordenes" que le mostrará una lista con todas las ordenes de reparación que se encuentran almacenadas en la base de datos del sistema.
* **Buscar una orden:** Desde la barra de navegación de la aplicación, es posible buscar una orden por su e-mail, ingresando un texto y tocando la lupa a la derecha de dicha barra para realizar la búsqueda. Se mostrará una lista de resultados, que son las órdenes cuyo e-mail contengan total o parcialmente el texto ingresado para la búsqueda.
* **Ver la información de una orden:** Desde las pantallas en las que se visualizan las órdenes, es posible mostrar toda la información de una orden, presionando su botón "Ver Información". Esto levantará una ventana con toda la información de la orden ingresada por el técnico a la hora de su creación, y además mostrará el ID de dicha orden (auto-generado por la base de datos) y el estado actual de la orden, junto a la fecha que fue modificado por última vez el mismo.
* **Cambiar el estado de una orden:** Desde las pantallas en las que se visualizan las órdenes, es posible cambiar el estado de una orden, presionando su botón "Cambiar estado". Esto nos llevará a una ventana en donde a través de un selector, es posible elegir a qué estado queremos cambiar, y con un botón "Aceptar" para aplicar y guardar este cambio.
* **[NUEVO] Cargar el presupuesto de una orden:** Desde las pantallas en las que se visualizan las órdenes, es posible cargar el presupuesto de una orden, presionando su botón "Cargar presupuesto". Esto nos llevará a una ventana en donde se podrá ingresar el diagnóstico del producto a reparar, y cuánto costaría su reparación. Al presionar "Aceptar", el estado de la orden cambiará a "Esperando aprobación de presupuesto" y los datos anteriormente ingresados se guardaran en la información de la orden.
* **[NUEVO] Aprobar reparación:** El cliente podrá aprobar o no una reparación, accediendo a un url con el formato "/budget/id/dni", en donde 'id' es el número de orden, y 'dni' el número de DNI del cliente. Al acceder a esta pantalla se le informará al cliente la falla del producto y el costo que tendría la reparación. El cliente puede presionar el botón 'Aceptar' para cambiar el estado de la orden a 'En reparación', o bien 'Rechazar' para cambiar el estado de la orden a 'Listo para retirar sin reparar'.

## Arquitectura
![](https://raw.github.com/CamilaSosa96/e-fix-doc/master/./arquitectura.jpg)