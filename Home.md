# Introducción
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
![Pantalla Agregar Usuario](https://uc777059819e7256e8a6d4fe1f08.previews.dropboxusercontent.com/p/thumb/AAK0DDvz7wvv3rZVnkxGPln_4fCzUFmT8eVKfJcUSbEJJDvuxsxbnz_vkPRQUps-0e1jox_jHq86pEDbhWa1_uzo8LJf5ExjKwJIXlt881nHKhKDjk0Skdft_G2DQCWvL7ejLLwjUTyZmgFdrzhN3bYwoKWUzA18ZbsfeGBx5128UmWxvsAq9epUhcizj9I4L4jkc0btNBjOXaVRGzYQBX7l-e_MkzjGXG7TZ6Z9VkGU3g/p.png?size=1280x960&size_mode=3)
1. Este botón se deberá presionar para poder agregar a un nuevo usuario. Procedimiento: sp_usuarios_nuevo

### Pantalla para buscar usuarios
![Pantalla Buscar Usuario](https://uc2ca05247b52991ff7d283c9758.previews.dropboxusercontent.com/p/thumb/AAJM8n2zwWtwhxA1OLhter6jY4g-K5xC_25oZOy5-3Cpg5Q6ILn8rSw3oAqo6pEQK1AbfrHSaAcmkg4-8IsKwhecBYFy3IDFpRoCqe3hKpZbKocjJkoa9cRrqUytzze8y6BsbrkUQt0rMGq3bTDIFil-rnW7do2ycUKOLxFrYq8QUiDeMN45NQz2SkBfR6k080kcTOwjGifNQvxP8JMg-7C44fxDKFf9Id_3nZ06H4pdew/p.png?size=1280x960&size_mode=3)
1. Este botón se deberá presionar para poder buscar a un usuario. Procedimiento: sp_usuarios_buscar

### Pantalla para eliminar un usuario
![Pantalla Eliminar Usuario](https://uc1abbdefc87be5974415b233567.previews.dropboxusercontent.com/p/thumb/AAJba3kpOz24ALXxyP1ru07S6OcMREYfnhfjDSm7RJlk9Dt6TyfCZBOTHSdTRaTBpZC6NymZyCp5BbEu6j2p28TOU1L-yCSEeglY38_87b26hOphI70wZJFc0PohPpZAgscKKKOsEfKuSGV4d-9GcVMjqeuUdXWEq96kgxDMILj0gdg2JuJCw7hLmmcSC8-hi4hUleO9jp2B2x9NS1HwaGuSSDYt1134VN7uNgoB-hf6BA/p.png?size=1280x960&size_mode=3)
1. Este botón se deberá presionar para poder buscar a un usuario. Procedimiento: sp_usuarios_buscar
2. Este botón se deberá presionar para poder eliminar a un usuario. Procedimiento: sp_usuarios_eliminar

### Pantalla para login de usuarios
![Pantalla Login Usuario](https://uc6c3046fd1cd0eb9f00c90dbf9e.previews.dropboxusercontent.com/p/thumb/AAK0Zltd75LA0awgnQcoQ5F0xh5P2MK7859VCVKU8_TvhfwsPaJYNhB-A119h7PULmaWtXvNTFUKhVjfp_FoiKAbTmReyYOgtRqCy5gACFg_Va9BvPhK0boaI35sUQDe_VPiAmwM8y4wUO4inql6gySTdu6Vs9-tkAh9hrmJkuyxVNYCrZ9NCcfSxqP4OdPdG80glnAlHzQrW1ijJ-t2d4fDdeSkrd5nnwTBiF7WdOlk3g/p.png?size=1280x960&size_mode=3)
1. Este botón se deberá presionar para que el usuario pueda ingresar. Procedimiento: sp_usuarios_existe

### Pantalla para modificar usuarios
![Pantalla Modificar Usuario](https://uc5a134b6631e10675ea39cf67a8.previews.dropboxusercontent.com/p/thumb/AAKIlc7SwNVBKHGE6Hf5zkHVo2oMLhspk9wZjJNdizr3kekyqGwbTKysuraN7ID7W1l9dh6ffmG4QcN2sXg-XW12iUN8n4DHhV1f5HJQ9SdhXXBTjvZ3gekOqKNEW7vDPpzgQf94AxosKTVaU1_B5B0BQRYvzWb-Ei-ONtb3gTbImGrhPcRVLsS1bAn7KIfwt5g82aDgV2P4ECreVVK1tsV3RgZnC8QKcTZ_pee4XiC0CA/p.png?size=1280x960&size_mode=3)
1. Este botón se deberá presionar para poder buscar un usuario. Procedimiento: sp_usuarios_buscar
2. Este botón se deberá presionar para poder modificar un usuario. Procedimiento: sp_usuarios_modificar

### Pantalla para mostrar usuarios
![Pantalla Mostrar Usuarios](https://uc4aa1b8950756ef705fa2da115c.previews.dropboxusercontent.com/p/thumb/AAKA9AElP-drU-cq88r7QoG0PsEKQ9jCraY1XBHBWTanpNFaPIyD22hSUUEvA7am_9LSLTv4gJY6zxT3saXk2p5LkZkyP-dySHVelzmhsZkbukSBNImbeqHPsAQJcoitqNj_8W7Gnv_RPBqyElceoi8JG_EDftPJGY9kHA2IHIRo6PamGbdwXAv8ttmI84pAt4nuGmrQnmZ0RmJqItyybgHzuJiSVqMNuRJ62xQgkhBhxw/p.png?size=1280x960&size_mode=3)
1. Cuando se cargue este datagrid deberá mostrar todos los usuarios registrados. Procedimiento: sp_usuarios_lista

## Productos
### Pantalla para agregar productos
![Pantalla Agregar Producto](https://ucf5cde3e53f8ed4edc866af1e48.previews.dropboxusercontent.com/p/thumb/AAI-ahGXlJM24yxb06hD2YvMJ_Xw7tEDx4I9hnoOvU97Rr3ohKGnK1-GEmq7hRjqazyBURBSZfcdVLCc8CrvwG0T61lvAs4fyuiQjXEc84UuDNKnFoj-imyoxir10sRtj_tyGAQumUYFde5rW12c0fhJAyf7nIOFyHCj2nOB5Z9KcMRVFowxWxPTPi43c-CBQ-haG16ktAepY29tXxgTQBRlkjDu-D-jTiG4KkBLylKfdw/p.png?size=1280x960&size_mode=3)
1. Este boton se debera presionar para poder agregar un producto. Procedimiento: sp_productos_nuevo

### Pantalla para buscar productos
![Pantalla Buscar Productos](https://www.dropbox.com/s/r0uv9h6b9vlh49d/buscar_producto.png)
1. Este boton se debera presionar para poder buscar un producto. Procedimiento: sp_productos_existe

### Pantalla para modificar productos
![Pantalla Modificar Producto](https://uc6cb19865ac0d57d7786cecbf90.previews.dropboxusercontent.com/p/thumb/AAOPaIP56XFchaJqK9ChnmTV4yv2-GLJYMvB3wF17cnYrSZthoytxzSLfVKRigevzmHBmg7-8vb1_zmYyWtSb25Trhlunu7qGTQRXrAJavC6O3CNt8aQ_orIBuM8ej7oXqdEBkVpsanibqnVwAxFpL_kRjPey3kBmQQ-sOk_YwWpGulFVlFykmrMiX-7ojPF9fvhCDGtMnzqeOunuUX1kZb674tu2Sg6gOxyhlm_C9mjrw/p.png?size=1280x960&size_mode=3)
1. Este boton se debera presionar para poder buscar un producto. Procedimiento: sp_productos_existe
2. Este boton se debera presionar para poder modificar un producto. Procedimiento: sp_productos_modificar

### Pantalla para mostrar productos
![Pantalla Mostrar Productos](https://uc7cbbc56e5dc6c578f11f69ca67.previews.dropboxusercontent.com/p/thumb/AAL2t-wxvKBpJxoMuIT5rrn2sOKG799vWRFQvWMPrOgO2lFWdb6xI2RVggu_0MW8YfZCK5UvbSc19cZFSTpe3L2L8Lyrn4dktYpb8aizmIuF7dblSKWvS-YYXjJrQjwtr-qE0lQT6VcnZM-vE3_hsEamdY6oXfKcZ3ptd8p1ZQUKhrgawn0pymtw149kJBh0Lg3fepiH46Bj_qNCYH9Ha8SV8hHXLPf5oFl_xfgwNhaaLA/p.png?size=1280x960&size_mode=3)
1. Cuando se cargue este datagrid debera mostrar todos los productos que estan registrados. Procedimiento: sp_productos_lista 