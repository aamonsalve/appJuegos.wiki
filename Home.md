Una vez instalada la aplicación en el móvil, veremos que al iniciarla lo primero que nos pide es hacer inicio de sesión con Google(sin este paso no podremos acceder). En la pantalla de inicio de sesión vemos también un disquete dando vueltas el cual nos pondrá un mensaje:
![](https://github.com/aamonsalve/appJuegos/blob/master/fotosCapturas/login.PNG?raw=true)

Una vez que hemos iniciado sesión y dandole permisos a la app no iremos a la página principal, el cual se divide en diferentes pestañas como:
Pestaña de Steam, la cual vamos a ver los juegos que hay disponibles en la tienda de steam:

![](https://github.com/aamonsalve/appJuegos/blob/master/fotosCapturas/paginaPSteam.PNG?raw=true)


Pestaña de Ps4, la cual vamos a ver los diferentes juegos disponibles que están en dicha consola:

![](https://github.com/aamonsalve/appJuegos/blob/master/fotosCapturas/paginaPPs4.PNG?raw=true)


Pestaña de Xbox, en la cual tanta como en ps4 o steam, tendremos los diferentes juegos que tenemos para xbox:

![](https://github.com/aamonsalve/appJuegos/blob/master/fotosCapturas/paginaPXbox.PNG?raw=true)


Si le damos a cualquiera entrada de las que aparecen en steam, ps4 o xbox nos aparecerá una pantalla parecida a esta. En la cual podremos ver el trailer del juego, una descripción del juego y alguna foto en la parte inferior :

![](https://github.com/aamonsalve/appJuegos/blob/master/fotosCapturas/paginaJuego.PNG?raw=true)

En la app podremos ver otro menu lateral en el cual nos darán la oportunidad de cambiar de idioma o desconectarse desde ahí, si no quieres ir a la ventana del usuario::

![](https://github.com/aamonsalve/appJuegos/blob/master/fotosCapturas/menuLateral.PNG?raw=true)


Otra ventana que tenemos disponibles es la parte del usuario, que la tenemos disponible en la pantalla principal. Una vez que hacemos click sobre el icono del usuario nos iremos a la ventana del usuario, en la cual vamos a ver la foto, nombre y apellidos, el correo y por último un botón del cual nos podremos desconectar de la app:

![](https://github.com/aamonsalve/appJuegos/blob/master/fotosCapturas/usuario.PNG?raw=true)


Ahora vamos a ver la estructura de la base de datos. La base de datos se clasifica en 3 tablas(steam, ps4 y xbox). En cada una de las diferentes tablas vamos a meter los oportunos datos. Aunque sean diferentes tablas con diferentes datos, van a tener los mismo campos:

 >  -Una foto: con formato String, la cual cogeremos el link de la foto deseada.

>   -Un vídeo: con formato String, el cual vamos a coger un trailer del juego hablado. También cogeremos el link.

>   -Campo descripcionP: con formato String, que sera la que tenga una breve resumen del juego y será la que salga en la pantalla principal.

>   -Campo descripcionC que es la misma que la anterior pero es una descripcion mas completa.

>   -Campo titulo que es el nombre del titulo del juego y usaremos también como String.

![](https://github.com/aamonsalve/appJuegos/blob/master/fotosCapturas/bdSteam.PNG?raw=true)

![](https://github.com/aamonsalve/appJuegos/blob/master/fotosCapturas/bdXbox.PNG?raw=true)

![](https://github.com/aamonsalve/appJuegos/blob/master/fotosCapturas/bdPs4.PNG?raw=true)

# PLAN DE PRUEBAS
En este apartado lo que vamos a ver e un plan de pruebas realizado por Jesús Luceno, el cual saca los errores de la aplicación. También en ese archivo en el apartado de plan de pruebas regresión contesto lo que he solucionado y como lo he solucionado. Para ver dicho archivo pinchar en el enlace.
https://github.com/aamonsalve/appJuegos/blob/master/plan_Pruebas/PlandepruebasProyectoIonic.pdf