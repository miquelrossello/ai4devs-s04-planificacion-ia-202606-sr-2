```
Ajuste: [qué cambiarías]
Motivo: [por qué — qué has aprendido o descubierto desde la S4]
```

1. 
Ajuste: Más especificación sobre requisitos de seguridad en la contraseña del usuario al registrarse
Motivo: 


2. 

Ajuste: Cambiaria el texto donde se define que si un email ya esta registrado se ofrece al usuario ir al inicio
Motivo: Al generar las US ha decidido que cuando el email ya existe sí o sí se redirige al inicio. El comportamiento definido en el PRD no es contundente en ese aspecto. Se podria especificar por ejemplo que se prioriza mantener el usuario en la página de registro porque no se quiere perder el posible "lead" de registro.

3.  

Ajuste: Reforzar la importancia de sequenciar mejor las US
Motivo: Me ha creado una US en posición 12 referente al "Empty state". Para mí, esta tarea debería ir justo después de la de login del usuario, ya que refleja ese estado empty de un nuevo usuario sin tareas creadas todavía.
También, la tarea de filtros está en posición 10 y referencia a la US12 para representar cuando se aplica un filtro que no devuelve ninguna task.

4. 



