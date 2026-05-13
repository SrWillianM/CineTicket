# CineTicket

## Historia de usuario 1: Compra de entradas para clientes

**Como** cliente del cine,
**quiero** ingresar a la web, ver la cartelera y comprar mis entradas eligiendo asientos específicos,
**para** evitar filas largas los fines de semana y llegar directamente a la sala.

### Lista de tareas
- Crear un sistema de compras en línea.
- Diseñar una interfaz amigable para el usuario.
- Implementar un sistema de usuarios.

### Criterios de aceptación
- El cliente puede ver la cartelera actualizada desde la página principal.
- El cliente puede seleccionar una película, elegir asientos específicos y completar la compra.
- El sistema confirma la compra y muestra un resumen del pedido.
- La interfaz permite realizar el flujo de compra sin ayuda externa.

## Historia de usuario 2: Administración de cartelera y precios

**Como** gerente del cine,
**quiero** tener un panel para agregar nuevas películas y modificar los precios de las entradas según sean 2D o 3D,
**para** mantener el catálogo actualizado sin depender del programador.

### Lista de tareas
- Dar un rol de gerente.
- Permitir que el rol de gerente agregue nuevas películas.
- Permitir que el rol de gerente configure si una película es 2D o 3D.
- Hacer que solo el gerente pueda realizar esas acciones.

### Criterios de aceptación
- Solo los usuarios con rol de gerente pueden acceder al panel de administración.
- El gerente puede registrar una nueva película con su formato 2D o 3D.
- El gerente puede actualizar los precios de las entradas según el formato seleccionado.
- Los cambios quedan visibles en la cartelera actualizada.

## Evidencia del flujo Git y GitHub

- El repositorio debe estar publicado en GitHub y configurado como público.
- Debe existir un commit inicial base en la rama principal `main`.
- Debe evidenciarse la creación de una rama secundaria, por ejemplo `feature`.
- El trabajo debe haberse subido a la rama secundaria en el servidor remoto mediante `push`.
- Los commits deben tener mensajes descriptivos.
- Debe existir un pull request creado en GitHub para integrar la rama secundaria hacia `main`.
- El pull request debe haberse fusionado correctamente en la rama principal.