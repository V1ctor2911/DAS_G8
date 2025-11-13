# 0003- Reportar-Incidencias.
* Status: proposed
* Date: 05/11/2025
* Decision-Makers: Adam El Kassmi Serroukh, Victor Omar Llantoy Núñez del Arco, Santiago Sánchez-Merino Pérez.
* Consulted: Mario Aparisi Castro, David Esteban Bernardo
* Informed: Ariel Rodríguez Lozano, Rubén Ruiz Martín 


## Context and Problem Statement

Se necesita poder gestionar incidencias de manera eficiente y rápida, asegurando que los problemas sean reportados y atendidos en el menor tiempo posible para minimizar el impacto en las operaciones.


## Decision Drivers

* RF-18 - El sistema debe permitir que los gestores registren incidencias relacionadas con el reparto o los camiones. 


## Considered Options

* 0003-1 - Integrar una herramienta externa de gestión de incidencias.
* 0003-2 - Utilizar el patron observer para gestionar las incicencias.
* 0003-3 - Desarrollar un sistema propio de notificaciones.


## Decision Outcome
* 0003-2 – Utilizar el patrón *Observer* para gestionar las incidencias
El uso del patrón Observer ofrece el mejor equilibrio entre integración, escalabilidad y control interno.  
Permite que los diferentes módulos del sistema (Reparto, Rutas, Pedidos) emitan eventos de incidencias y que observadores especializados (gestores de incidencias, módulos de estadísticas o notificaciones) reaccionen automáticamente sin acoplamiento directo.
De esta forma, el sistema puede registrar, notificar y actualizar incidencias de manera centralizada, con total trazabilidad y sin depender de servicios externos.  


## Pros and Cons of the Options

* 0003-1 - Integrar una herramienta externa de gestión de incidencias.

good, implementación rápida gracias a que muchas herramientas externas, ofrecen APIs y configuraciones predefinidas.

good, el mantenimiento, soporte y actualizaciones son responsabilidad del proveedor externo.

bad, requiere costes adicionales por licencias, usuarios o integraciones.

bad, genera dependencia tecnológica del proveedor, limitando la autonomía del sistema.

* 0003-2 - Utilizar el patron observer para gestionar las incicencias.

good, permite alta cohesión con el sistema y bajo acoplamiento entre los módulos que generan y gestionan incidencias.

good, facilita la reacción en tiempo real ante eventos de fallos o incidencias en rutas, camiones o pedidos.

good, proporciona una arquitectura extensible, donde se pueden añadir nuevos observadores o notificaciones sin modificar la lógica principal.

bad, aumenta la complejidad técnica del sistema, ya que requiere un diseño cuidadoso de eventos y suscriptores.

* 0003-3 - Desarrollar un sistema propio de notificaciones.

good, permite adaptar completamente las funcionalidades a los procesos de negocio específicos.

good, facilita la extensión a múltiples canales (correo, SMS, alertas internas).

good, elimina la dependencia de proveedores externos y evita costes adicionales.

bad, requiere un mayor tiempo y esfuerzo de implementación, lo que podría retrasar otros desarrollos.

bad, aumenta la carga de mantenimiento y la necesidad de garantizar escalabilidad y fiabilidad. 


