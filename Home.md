<p align="justify">
  Lorem ipsum
</p>


# Introducción {style=text-align:center}
 el cliente x tiene actualmente 10 años con su tienda de abarrotes, en ella  tiene diferentes empleados trabajando y atendiendo,a el cliente x le interesa tener un sistema que le permita saber el inventario de productos que se tiene, clasificar los productos por categoría, las ventas que se generan, los productos que se venden diariamente y la cantidad de ganancias que el empleado debe tener al final del día, así como los gastos que se generan, y la impresión de un comprobante  que le permita a un cliente comprobar lo que a comprado.
# Objetivos
desarrollar un sistema que le permita al cliente x realizar todas las tareas solicitadas de manera mas fácil, eficaz y ágil, de esta forma tener control y administración total de su tienda.
conocer las ganancias que genera diariamente
el inventario que se tiene
clasificar sus productos por categoría
conocer los productos que se venden
y un comprobante que le permita a un cliente conocer lo que compre y sus gatos.
# Descripción del problema
# Requerimientos
# Prototipado 
## Usuarios
### Pantalla para agregar usuarios 
![Pantalla Agregar Usuario](https://github.com/tecc2/AppTiendita/blob/master/images/Pantallas%20apptiendita/Usuarios/agregar_usuario.png)
1. Este botón se deberá presionar para poder agregar a un nuevo usuario. Procedimiento: sp_usuarios_nuevo

### Pantalla para buscar usuarios
![Pantalla Buscar Usuario](https://github.com/tecc2/AppTiendita/blob/master/images/Pantallas%20apptiendita/Usuarios/buscar_usuario.png)
1. Este botón se deberá presionar para poder buscar a un usuario. Procedimiento: sp_usuarios_buscar

### Pantalla para eliminar un usuario
![Pantalla Eliminar Usuario](https://github.com/tecc2/AppTiendita/blob/master/images/Pantallas%20apptiendita/Usuarios/eliminar_usuario.png)
1. Este botón se deberá presionar para poder buscar a un usuario. Procedimiento: sp_usuarios_buscar
2. Este botón se deberá presionar para poder eliminar a un usuario. Procedimiento: sp_usuarios_eliminar

### Pantalla para login de usuarios
![Pantalla Login Usuario](https://github.com/tecc2/AppTiendita/blob/master/images/Pantallas%20apptiendita/Usuarios/login_usuario.png)
1. Este botón se deberá presionar para que el usuario pueda ingresar. Procedimiento: sp_usuarios_existe

### Pantalla para modificar usuarios
![Pantalla Modificar Usuario](https://github.com/tecc2/AppTiendita/blob/master/images/Pantallas%20apptiendita/Usuarios/modificar_usuario.png)
1. Este botón se deberá presionar para poder buscar un usuario. Procedimiento: sp_usuarios_buscar
2. Este botón se deberá presionar para poder modificar un usuario. Procedimiento: sp_usuarios_modificar

### Pantalla para mostrar usuarios
![Pantalla Mostrar Usuarios](https://github.com/tecc2/AppTiendita/blob/master/images/Pantallas%20apptiendita/Usuarios/mostrar_usuario.png)
1. Cuando se cargue este datagrid deberá mostrar todos los usuarios registrados. Procedimiento: sp_usuarios_lista

## Productos
### Pantalla para agregar productos
![Pantalla Agregar Producto](https://github.com/tecc2/AppTiendita/blob/master/images/Pantallas%20apptiendita/Productos/agregar_productos.png)
1. Este boton se debera presionar para poder agregar un producto. Procedimiento: sp_productos_nuevo

### Pantalla para buscar productos
![Pantalla Buscar Productos](https://github.com/tecc2/AppTiendita/blob/master/images/Pantallas%20apptiendita/Productos/buscar_producto.png)
1. Este boton se debera presionar para poder buscar un producto. Procedimiento: sp_productos_existe

### Pantalla para modificar productos
![Pantalla Modificar Producto](https://github.com/tecc2/AppTiendita/blob/master/images/Pantallas%20apptiendita/Productos/modificar_producto.png)
1. Este boton se debera presionar para poder buscar un producto. Procedimiento: sp_productos_existe
2. Este boton se debera presionar para poder modificar un producto. Procedimiento: sp_productos_modificar
### Pantalla para mostrar productos
![Pantalla Mostrar Productos](https://github.com/tecc2/AppTiendita/blob/master/images/Pantallas%20apptiendita/Productos/mostrar_productos.png)
1. Cuando se cargue este datagrid debera mostrar todos los productos que estan registrados. Procedimiento: sp_productos_lista 

## Cajas
### Pantalla para la apertura de la caja
![Pantalla Apertura Caja](https://github.com/tecc2/AppTiendita/blob/master/images/Pantallas%20apptiendita/Cajas/apertura_caja.png)
1. Este botón se deberá presionar para poder abrir una caja. Proceso: sp_cajas_nuevo

### Pantalla para el cierre de la caja
![Pantalla Cierre Caja](https://github.com/tecc2/AppTiendita/blob/master/images/Pantallas%20apptiendita/Cajas/cierre_caja.png)
1. Este botón se deberá presionar para cerrar una caja. Procedimiento: sp_cajas_modificar.
2. Este botón se deberá presionar para buscar una caja. Procedimiento: sp_cajas_existe 

### Pantalla para mostrar cajas
![Pantalla Mostrar Cajas](https://github.com/tecc2/AppTiendita/blob/master/images/Pantallas%20apptiendita/Cajas/mostrar_cajas.png)
1. Cuando se cargue esta data grid se mostraran todas las cajas que estén registradas. Procedimiento: sp_cajas_lista 

## Ventas
### Pantalla para agregar una nueva venta
![Pantalla Nueva Venta](https://github.com/tecc2/AppTiendita/blob/master/images/Pantallas%20apptiendita/Ventas/nueva_venta.png)
1. Este botón se deberá presionar para buscar un nuevo producto mediante el código de barras. Procedimiento: sp_productos_existe. 
2. Este botón se deberá presionar para agregar una nueva venta. Procedimiento: sp_ventas_nuevo.

## Movimientos de Caja
### Pantalla para agregar un nuevo movimiento de caja
![Pantalla Nuevo Movimiento de Caja](https://github.com/tecc2/AppTiendita/blob/master/images/Pantallas%20apptiendita/Movimiento%20de%20Caja/nuevo_movimiento_de_caja.png)
1. Este botón se deberá presionar para guardar un nuevo movimiento de caja. Procedimiento: sp_movimiento_caja_nuevo  
