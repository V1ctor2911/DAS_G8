# 0007-Gestionar-Pedidos.
* Status: proposed
* Date: 11/11/2025
* Decision-Makers: Adam El Kassmi Serroukh, Victor Omar Llantoy Núñez del Arco, Santiago Sánchez-Merino Pérez.
* Consulted: Mario Aparisi Castro, David Esteban Bernardo
* Informed: Ariel Rodríguez Lozano, Rubén Ruiz Martín 


## Context and Problem Statement

El sistema debe gestionar los pedidos de los clientes siguiendo un flujo de procesamiento estructurado y obligatorio.

La lógica de negocio establece que todo pedido debe atravesar tres fases secuenciales:

    * Preprocesado
    * Autorización
    * Aceptación

Estas fases deben ejecutarse en orden, y no es posible avanzar si una fase previa falla o devuelve un resultado no válido.

Para garantizar un flujo flexible, extensible y desacoplado, se requiere un mecanismo que permita encadenar las etapas del proceso del pedido, validar estrictamente que cada fase se complete antes de continuar, facilitar la incorporación de nuevas fases en el futuro sin grandes cambios estructurales, mantener la lógica de cada fase aislada del resto del sistema y permitir que los microservicios de pedidos operen de manera independiente (pero dentro de un flujo coherente).


## Decision Drivers

* RF-06 – El sistema debe implementar una cadena de tres fases obligatorias para cada pedido: preprocesado, autorización y aceptación.
* RF-07 – El sistema no debe permitir avanzar a una fase de pedido si la anterior no se ha completado correctamente.


## Considered Options

* 0003-1 – Implementar las fases de los pedidos mediante el patrón Chain of Responsibility.
* 0003-2 – Implementar las fases mediante llamadas secuenciales fijas dentro de un único servicio monolítico.


## Decision Outcome

* 0003-1 – Implementar las fases de los pedidos mediante el patrón Chain of Responsibility.

Esta opción permite representar de forma clara y escalable el flujo obligatorio de procesamiento del pedido.

Cada fase (preprocesado, autorización y aceptación) se modela como un handler dentro de una cadena, donde cada handler:

    * Procesa el pedido.
    * Valida su fase.
    * Decide si continúa al siguiente paso o detiene la ejecución.

La solución proporciona flexibilidad para añadir o modificar fases sin rehacer el módulo, bajo acoplamiento entre las fases, mejor mantenibilidad frente a alternativas más rígidas o complejas y una integración natural con microservicios que requieren pasos consecutivos claramente definidos.


## Pros and Cons of the Options

* 0003-1 – Implementar las fases de los pedidos mediante el patrón Chain of Responsibility.

good, facilita el procesamiento secuencial obligatorio de forma estructurada.

good, cada fase está desacoplada y es fácilmente reemplazable o ampliable.

good, permite añadir nuevas fases sin modificar la estructura del resto del sistema.

good, se adapta perfectamente al flujo definido en RF-06 y RF-07.

good, favorece la mantenibilidad y testeo individual de cada fase.

bad, requiere diseñar y mantener la cadena correctamente para evitar errores de flujo.

bad, si hay muchas fases puede dificultar la trazabilidad si no se documenta bien.


* 0003-2 – Implementar las fases mediante llamadas secuenciales fijas dentro de un único servicio monolítico.

good, implementación rápida y sencilla al principio.

bad, muy difícil de mantener si las fases cambian o aumentan.

bad, el servicio se acopla a todas las fases, reduciendo escalabilidad.

bad, no existe flexibilidad para reordenar o extender el flujo.
