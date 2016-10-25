|  | |
|----------------------|-------------------------------------------|
|Id caso de uso:| R031 |
|Nombre caso de uso:| Crear item desde paquete turístico |
|Autor: | Sebastian Gamba |
|Actor:| Cliente |
|Resumen:| El Cliente autenticado podra crear items en su lista de deseo sin necesidad de ir a su detalle, sino desde el listado de paquetes (Trips). |
|Curso básico de eventos:| 1. El usuario ingresa a la aplicación por el R001. |
||2. La aplicacion inicia mostrado el listado de trips disponibles |
||3. El usuario selecciona la opcion "Add to whishlist". |
||4. El sistema redirige al usuario a una vista par aingresar los detalles del nuevo item. |
||5. Si el usuario selecciona la opcion cancelar, lo redirige a la lista de trips. |
||6. Si el usuario selecciona la opcion guardar, lo redirige a la lista de deseos del cliente en sesion con el nuevo item creado. |
|Caminos de excepción: | R31