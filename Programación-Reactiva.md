# Universidad Técnica Particular De Loja

### Programación Funcional Y Reactiva

***

![image](https://github.com/DannyelOj/CONSULTA2BIM_PROG_REAC/assets/115769565/6e2a302f-89b4-4215-b482-92f1450f8b5a)

### **¿Que es la programacion reactiva?**

***

![image](https://github.com/DannyelOj/CONSULTA2BIM_PROG_REAC/assets/115769565/e7ef0375-397d-4e98-9f28-1298bf68ca16)

* La programación reactiva, es un paradigma de programación, tal como lo son la programación orientada a objetos o la programación funcional.

* La programación reactiva es un paradigma de programación enfocado en el trabajo con flujos de datos finitos o infinitos de manera asíncrona, permitiendo que estos datos se propaguen generando cambios en la aplicación, es decir, “reaccionen” a los datos ejecutando una serie de eventos.

* En el centro de este paradigma están los datos y la ejecución asíncrona de las operaciones que realiza nuestro programa.

* Es un paradigma de programación cuya principal característica es el uso de llamadas asíncronas no bloqueantes siempre que sea posible.

* Es un paradigma de programación declarativa que se ocupa de los flujos de datos y la propagación del cambio.

* Decimos que algo es reactivo cuando reacciona, un ejemplo de esto son las celdas de excel que se calculan en base a otras, notas cómo cuando actualizamos el dato de una celda, el de la otra se actualiza automáticamente, luego por supuesto de ejecutar las operaciones deseadas, ese es el concepto abstracto de programación reactiva.

* La programación reactiva es código más expresivo y una excelente solución a las complejidades del código asíncrono.

***
### **Patron Observer**

***
* Observer es un patrón de diseño de comportamiento 

* Permite definir un mecanismo de suscripción para notificar a varios objetos sobre cualquier evento que le suceda al objeto que están observando.

* Se lo puede utilizar al patrón Observer cuando los cambios en el estado de un objeto puedan necesitar cambiar otros objetos y el grupo de objetos sea desconocido de antemano o cambie dinámicamente

* El patrón del observable es un patrón de diseño de software, en el que podemos identificar dos elementos principales, el sujeto y los observadores. 

* Este patrón es principalmente usado en sistemas basados en eventos, como las interfaces gráficas.

![image](https://github.com/DannyelOj/CONSULTA2BIM_PROG_REAC/assets/115769565/ee03e732-ef82-4b1b-8943-5269e8fefb65)

***

EJEMPLO DEL PATRON OBSERVER

El patrón se explica de la siguiente manera, tenemos el sujeto, cuya responsabilidad es mantener una lista de suscriptores y notificarles de alguna actualización, los observadores o suscriptores se suscriben y desuscriben de la información que tenga que actualizar el sujeto, luego, actualizan información basados en lo que el sujeto les haya dicho.

![image](https://github.com/DannyelOj/CONSULTA2BIM_PROG_REAC/assets/115769565/f02cd09e-c64b-4044-916b-e9ec3ed8e0de)

***

**VENTAJAS**
* Principio de abierto/cerrado. 
* Puedes introducir nuevas clases suscriptoras sin tener que cambiar el código de la notificadora (y viceversa si hay una interfaz 
notificadora)
* Puedes establecer relaciones entre objetos durante el tiempo de ejecución

**DESVENTAJA**
* Los suscriptores son notificados en un orden aleatorio.
* Actualizaciones inesperadas.
* Se podrían producir actualizaciones en cascada muy ineficientes.

