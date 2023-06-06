Esta vista es mas básica que la anterior por temas de la migración.

Antes de explicar lo realizado, cabe recalcar de que existen algunos inconvenientes con el proyecto y la migración desde GitLab, que la conexión con MongoDB. Por lo que lo siguiente es un simple prototipo de la pagina, esperando poder hacer la conexión con la base de datos.

Esta es la vista de la HU 2, esta nos pide ordenar la lista de espera por medio del valor del "Triage".

![](https://cdn.discordapp.com/attachments/1108954949456498728/1115448293493842030/image.png)

Se puede ver que la tabla de valores esta instanciada de forma aleatoria, pero al momento de revisarla:

![](https://cdn.discordapp.com/attachments/1108954949456498728/1115448890699808909/image.png)

Esto se debe a que se creo una función en JS para poder filtrar el orden de la tabla mediante el valor de prioridad de Triage:

![](https://cdn.discordapp.com/attachments/1108954949456498728/1115449541454463076/image.png)

Esta función se va a actualizar para también filtrar por la hora de ingreso cuando exista una igualdad de valor en Triage.

