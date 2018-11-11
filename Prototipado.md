<p align="justify">
  Lorem ipsum
</p>

# Introducción 
El presente proyecto que se esta desarrollando tiene la finalidad de poder en practica los aprendisajes obtenidos a los largo del desarrollo del semestre en la materia de Diseño e Implementacion de un Sistema de Informacion.
De esta forma los que desarrollan este proyecto podran adquirir experiencia y diversos conocimientos referentes a la creacion de un proyecto real, asi como tambien podran observar como resolver las diversas problematicas que se presentan en el desarrollo de este tipo de proyectos.

# Objetivo
Desarrollar un sistema que le permita al cliente realizar todas las tareas solicitadas de manera mas fácil, eficaz y ágil, de esta forma se logra tener control y administración total de los procedimientos que se desarrolan en su tienda. Otros objetivos son:
* Conocer las ganancias que genera diariamente
* Conocer el inventario que se tiene
* Clasificar sus productos por categoría
* Conocer los productos que se venden
* Generar comprobante que le permita a un cliente conocer lo que compre y sus gastos.

# Descripción del problema
El cliente “X” tiene 10 años con una tienda de abarrotes, donde hay diferentes empleados que la atienden. Al cliente le interesa saber el inventario de los productos que se tienen, clasificar por categorias, las ventas que se generan, los productos que se vendieron y la cantidad que el empleado deberia de tener al final de cada día así como los gastos que se pudieran hacer, la impresión de un comprobante que permita al cliente comprobar su compra. Los empleados no pueden
cambiar el precio del producto.
 
# Requerimientos
* Usuarios del sistema (Administrador)
1. Datos de los usuarios
2. Modificación y baja de los usuarios
3. Administración de los usuarios

* Movimientos de inventarios
1. Disminución de Stock
2. Aumento en el Stock
3. Modificación de precio de producto (Administrador) 

* Manejo de los inventarios 
1. Caracteristicas de los productos
2. Modificacion de datos de los productos
3. Stock de productos
4. Precio de Venta

* Ventas de productos
1. Encontrar rapidammente los productos
2. Manejar ticket de venta
3. Se pueden vender mas de un producto en un solo ticket
4. Calculo de IVA y Total
5. Impresion de los tickets de venta
6. Entrada a la caja

* Manejo de la Caja
1. Gastos de la caja
2. Balance de la caja
3. Cierre de la caja
4. Apertura de la caja

* Reportes 
1. Inventario 
2. Ventas dia, semana, mes  
3. Movimiento de caja por dia, caja
4. Gastos que se identifican

# Modelo de Datos
## Diagrama entidad Relacion
![Diagrama Entidad Relacion](https://github.com/tecc2/AppTiendita/blob/master/images/Diagrama.png)
## Normalizacion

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
