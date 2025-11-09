# 0002- Selección-Patrones-Diseño.
* Status: proposed
* Date: 28/10/2025
* Decision-Makers: Adam El Kassmi Serroukh, Victor Omar Llantoy Núñez del Arco, Santiago Sánchez-Merino Pérez.
* Consulted: Mario Aparisi Castro, David Esteban Bernardo
* Informed: Ariel Rodríguez Lozano, Rubén Ruiz Martín 

## Context and Problem Statement
En el contexto de la arquitectura basada en microservicios, cada módulo de la plataforma (Clientes, Pedidos, Reparto, Estadísticas, Incidencias y Pagos) se desarrolla de forma independiente, pero debe mantener coherencia, flexibilidad y bajo acoplamiento.
Para conseguirlo, se aplican patrones de diseño que ayudan a resolver problemas comunes en el desarrollo de software, mejorando la reutilización, extensibilidad y mantenibilidad del código.
se utilizan patrones creacionales para centralizar la creación de objetos complejos (como pedidos o rutas), estructurales para integrar servicios externos (como Stripe o el proveedor de tráfico) y de comportamiento para definir el flujo y la comunicación entre componentes.


## Decision Drivers
* RF-06 La aplicacion debe implementar una cadena de tres fases obligatorias para cada pedido: preprocesado, autorización y aceptación.
* RF-07 La aplicacion debe validar las fases.
* RF-15 La aplicación debe generar estadísticas unificadas reuniendo datos de distintos microservicios (pedidos, camiones, clientes).
* RF-16 La aplicación debe actualizar las estadísticas de camiones cuando se modifique su ubicación o estado.
* RF-17 La aplicación debe actualizar los informes de clientes automáticamente al registrarse nuevos pedidos.
* RF-18 La aplicación debe permitir que los gestores registren incidencias relacionadas con el reparto o los camiones.
* RF-20 La aplicacion debe notificar incidencias.
* RF-21 La aplicación debe realizar pagos comunicándose con la pasarela externa (por ejemplo, Stripe) a través de una interfaz unificada.
* RF-22 La aplicación debe verificar pagos centralizando la comunicación entre los servicios de pedidos y pagos.


## Considered Options
* 0002-1 - Facade
* 0002-2 - Chain of Responsibility
* 0002-3 - Observer 
* 0002-4 - Strategy
* 0002-5 - Adapter

## Decision Outcome
+ 0002-3 - Observer
Se utiliza para mantener la comunicación entre servicios de forma asíncrona y desacoplada.
Por ejemplo, cuando un pedido cambia de estado (aceptado, en reparto, entregado), el microservicio de Estadísticas o Incidencias puede recibir notificaciones automáticas sin necesidad de consultar constantemente el estado del pedido.
+ 0002-2 - Chain of Responsibility
Aplicado al proceso de gestión de pedidos, donde el flujo pasa por distintas fases (preprocesado → autorización → aceptación).
Cada fase se implementa como un manejador independiente dentro de la cadena; si una fase falla, el pedido no continúa a la siguiente.
Este patrón mejora la flexibilidad (añadir o modificar fases fácilmente) y la legibilidad del flujo de negocio, sin necesidad de condicionar el código con múltiples estructuras de control.
+ 0002-1 - Facade
Se emplea para simplificar la comunicación con sistemas externos o con subsistemas internos complejos.
Por ejemplo, el microservicio de Pagos puede ofrecer una interfaz unificada que encapsule las llamadas a la pasarela Stripe, de modo que el resto del sistema no tenga que conocer los detalles de su API.
Esto reduce el acoplamiento y facilita el mantenimiento y sustitución de proveedores externos en el futuro.


## Pros and Cons of the Options

0002-1 - Facade
Good, porque simplifica la comunicación con sistemas externos o subsistemas internos complejos mediante una interfaz unificada.
Good, porque reduce el acoplamiento entre microservicios al ocultar los detalles de implementación de APIs externas (como Stripe).
Good, porque facilita el mantenimiento y la sustitución futura de proveedores externos.
Bad, porque puede introducir una capa adicional de abstracción que limite el acceso a funcionalidades específicas del sistema externo.

0002-2 - Chain of Responsibility
Good, porque permite estructurar el flujo de procesamiento de pedidos en fases independientes (preprocesado, autorización, aceptación).
Good, porque facilita añadir, eliminar o modificar fases sin alterar el resto del código.
Good, porque mejora la legibilidad y mantenibilidad del flujo de negocio evitando condicionales anidados.
Bad, porque puede dificultar el seguimiento de la ejecución si la cadena se vuelve muy extensa o dinámica.
Bad, porque un mal manejo de errores o excepciones puede interrumpir indebidamente el flujo completo.

0002-3 - Observer
Good, porque permite la comunicación asíncrona y desacoplada entre microservicios.
Good, porque facilita la actualización automática de módulos dependientes (por ejemplo, estadísticas o incidencias al cambiar el estado de un pedido).
Good, porque mejora la escalabilidad y reduce la necesidad de consultas directas entre servicios.
Bad, porque puede dificultar el control de flujo y la trazabilidad de eventos si hay muchos observadores.
Bad, porque un exceso de notificaciones o dependencias mal gestionadas puede degradar el rendimiento o provocar inconsistencias.

0002-4 - Strategy
Good, porque mejora la extensibilidad al poder añadir nuevas estrategias sin modificar el código existente.
Bad, porque puede incrementar la complejidad del diseño al requerir múltiples clases o interfaces para comportamientos similares.
Bad, porque una selección inadecuada de estrategia en tiempo de ejecución puede generar errores de lógica difíciles de detectar.

0002-5 - Adapter
Good, porque facilita la integración de servicios o componentes con interfaces incompatibles.
Good, porque permite reutilizar código existente sin modificar su implementación original.
Bad, porque añade una capa adicional que puede complicar la depuración.
Bad, porque si se abusa del patrón, puede ocultar problemas de diseño más profundos en la arquitectura.
