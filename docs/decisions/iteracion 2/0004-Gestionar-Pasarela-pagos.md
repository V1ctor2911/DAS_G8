## 0004-Gestionar-Pasarela-pagos
* Status: proposed
* Date: 05/11/2025
* Decision-Makers: Adam El Kassmi Serroukh, Victor Omar Llantoy Núñez del Arco, Santiago Sánchez-Merino Pérez.
* Consulted: Mario Aparisi Castro, David Esteban Bernardo
* Informed: Ariel Rodríguez Lozano, Rubén Ruiz Martín 


## Context and Problem Statement  

El sistema de gestión de compras de la compañía debe permitir procesar pagos de manera segura, eficiente y conforme a las normativas vigentes.  
Para garantizar la seguridad y la compatibilidad con otros sistemas, se ha decidido integrar una pasarela de pago externa (Stripe).  

El módulo de pagos debe encargarse de gestionar la creación de transacciones, el seguimiento de su estado (pendiente, completada, fallida, reembolsada) y la comunicación con la pasarela externa, sin exponer información sensible dentro del sistema principal.  

Además, debe permitir la trazabilidad completa de las operaciones y emitir notificaciones al módulo de pedidos una vez confirmado el pago.  


## Decision Drivers  

* RF-21 - El sistema debe permitir realizar pagos de los pedidos mediante la pasarela de pago STRIPE.
* RF-22 - El sistema debe verificar y registrar el resultado de las transacciones, garantizando la seguridad. 


## Considered Options  

* 0005-1 - Integrar directamente la pasarela de pago externa Stripe mediante su API.  
* 0005-2 - Implementar un servicio interno intermedio que gestione la comunicación con Stripe.  
 

## Decision Outcome  

* 0005-1 - Integrar directamente la pasarela de pago externa Stripe mediante su API.

Se selecciona esta opción por su simplicidad, seguridad y rapidez de implementación.

Al integrar directamente la API oficial de Stripe, la empresa puede minimizar el tiempo de desarrollo, aprovechar las funcionalidades ya disponibles y garantizar la fiabilidad del procesamiento de transacciones sin necesidad de mantener infraestructura adicional.

Esta integración directa también reduce los riesgos asociados a la manipulación de datos sensibles, ya que Stripe se encarga del cifrado y almacenamiento seguro de la información de pago, manteniendo el cumplimiento normativo y simplificando la arquitectura general del sistema.


## Pros and Cons of the Options  

* 0005-1 – Integrar directamente la pasarela de pago externa Stripe mediante su API. 
 
good, integración rápida gracias a las APIs oficiales de Stripe.  

good, Stripe gestiona la seguridad, el cifrado y el cumplimiento normativo.  

good, soporte para múltiples métodos de pago (tarjeta, wallet, transferencia, etc.).  

good, menor esfuerzo de mantenimiento y actualización.  

bad, dependencia directa de un proveedor externo.

bad, posibles costes por transacción y comisiones del servicio.  


* 0005-2 – Implementar un servicio interno intermedio que gestione la comunicación con Stripe.
  
good, permite centralizar la lógica de pagos, auditoría y validaciones internas.  

good, desacopla la lógica de negocio del sistema de terceros, facilitando futuros cambios de proveedor.  

bad, requiere mayor esfuerzo de desarrollo y mantenimiento.  

bad, introduce una capa adicional de complejidad en la arquitectura.  

bad, necesita sincronización continua con los estados devueltos por Stripe. 

