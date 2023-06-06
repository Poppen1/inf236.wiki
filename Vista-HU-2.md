Esta vista es mas básica que la anterior por temas de la migración.

Antes de explicar lo realizado, cabe recalcar de que existen algunos inconvenientes con el proyecto y la migración desde GitLab, que la conexión con MongoDB. Por lo que lo siguiente es un simple prototipo de la pagina, esperando poder hacer la conexión con la base de datos.

Esta es la vista de la HU 2, esta nos pide ordenar la lista de espera por medio del valor del "Triage".

![](https://cdn.discordapp.com/attachments/1108954949456498728/1115448293493842030/image.png)

Se puede ver que la tabla de valores esta instanciada de forma aleatoria, pero al momento de revisarla:

![](https://cdn.discordapp.com/attachments/1108954949456498728/1115452555338715136/image.png)

Esto se debe a que se creo una función en JS para poder filtrar el orden de la tabla mediante el valor de prioridad de Triage y de la hora de ingreso en caso de chocar con el mismo valor de Triage:

![](https://cdn.discordapp.com/attachments/1108954949456498728/1115452868519022703/image.png)


