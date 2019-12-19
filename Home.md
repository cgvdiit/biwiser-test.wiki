# Postulación trabajo
Este repositorio ha sido creado con el propósito de postular a una oferta laboral. Para participar de esta oferta laboral es necesario desarrollar una aplicación Django, incluyendo tests, control de versiones y documentación.
## Requerimiento de la aplicación
The current process consist of a person (Ana) sending a text message via Whatsapp to all the chilean employees, the message contains today's menu with the different alternatives for lunch.
> Hola!
> Dejo el menú de hoy :)
>
> Opción 1: Pastel de choclo, Ensalada y Postre
> Opción 2. Arroz con nugget de pollo, Ensalada y Postre
> Opción 3: Arroz con hamburguesa, Ensalada y Postre
> Opción 4: Ensalada premium de pollo y Postre
>
> Tengan lindo día!
With the new system, Ana should be able to:
- Create a menu for a specific date.
- Send a Slack reminder with today's menu to all chilean employees (this process needs to be asynchronous).
The employees should be able to:
- Choose their preferred meal (until 11 AM CLT).
- Specify customizations (e.g. no tomatoes in the salad).
Ana should be the only user to be able to see what the Biwiser employees have requested, and to create and edit today's menu.
The employees should be able to specify what they want for lunch but they shouldn't be able to see what others have requested.
NOTE: The slack reminders must contain an URL to today's menu with the following pattern https://meal.biwiser.com/menu/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx (an UUID), this page must not require authentication of any kind.
