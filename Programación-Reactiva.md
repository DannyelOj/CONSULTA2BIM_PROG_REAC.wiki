# Universidad Técnica Particular De Loja

### Programación Funcional Y Reactiva

***

![image](https://github.com/DannyelOj/CONSULTA2BIM_PROG_REAC/assets/115769565/6e2a302f-89b4-4215-b482-92f1450f8b5a)

### **¿Que es la programacion reactiva?**

***

La programación reactiva es un paradigma de programación enfocado en el trabajo con flujos de datos finitos o infinitos de manera asíncrona, permitiendo que estos datos se propaguen generando cambios en la aplicación, es decir, “reaccionen” a los datos ejecutando una serie de eventos.

***
### **Patron Observer**

***
* Observer es un patrón de diseño de comportamiento 
* Permite definir un mecanismo de suscripción para notificar a varios objetos sobre cualquier evento que le suceda al objeto que están observando.
* Se lo puede utilizar al patrón Observer cuando los cambios en el estado de un objeto puedan necesitar cambiar otros objetos y el grupo de objetos sea desconocido de antemano 
o cambie dinámicamente

![image](https://github.com/DannyelOj/CONSULTA2BIM_PROG_REAC/assets/115769565/f02cd09e-c64b-4044-916b-e9ec3ed8e0de)

**VENTAJAS**
* Principio de abierto/cerrado. 
* Puedes introducir nuevas clases suscriptoras sin tener que cambiar el código de la notificadora (y viceversa si hay una interfaz 
notificadora)
* Puedes establecer relaciones entre objetos durante el tiempo de ejecución

**DESVENTAJA**
* Los suscriptores son notificados en un orden aleatorio.

![image](https://github.com/DannyelOj/CONSULTA2BIM_PROG_REAC/assets/115769565/ee03e732-ef82-4b1b-8943-5269e8fefb65)
