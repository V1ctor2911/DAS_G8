# 0001- Selección-Estilo-Arquitectura.
* Status: proposed
* Date: 28/10/2025
* Decision-Makers: Adam El Kassmi Serroukh, Victor Omar Llantoy Núñez del Arco, Santiago Sánchez-Merino Pérez.
* Consulted: Mario Aparisi Castro, David Esteban Bernardo
* Informed: Ariel Rodríguez Lozano, Rubén Ruiz Martín 

## Context and Problem Statement

La compañía de productos alimenticios desea implementar una plataforma de gestión de los procesos de compra.
El sistema abarca varias áreas de negocio: Clientes, Pedidos, Reparto y Rutas, Estadísticas, Incidencias y Pagos.

Cada área presenta procesos, dependencias y escalabilidad diferentes, y además algunas interactúan con servicios externos (por ejemplo, Stripe o APIs de tráfico).
El sistema debe garantizar:

+ Escalabilidad (alta carga de pedidos por hora)

+ Mantenibilidad (cada área puede evolucionar de forma independiente)

+ Alta disponibilidad y resiliencia

+ Seguridad en los pagos y datos de clientes

+ Integración con sistemas externos

La decisión consiste en definir el estilo arquitectónico base del sistema que permita cumplir con estos requisitos técnicos y de negocio.

## Decision Drivers
RD-05: La arquitectura será centrada en los microservicios.

## Considered Options
0001-1 - Arquitectura basada en microservicios

0001-2 - Arquitectura por capas

## Decision Outcome

Chosen option: "0001-1 - Arquitectura basada en microservicios", because
La arquitectura de microservicios permite dividir la plataforma en módulos independientes (Clientes, Pedidos, Reparto, Estadísticas, Incidencias y Pagos), cada uno con su propia lógica y base de datos.
Esto facilita el desarrollo, despliegue y escalado individual de cada servicio, mejorando la escalabilidad y mantenibilidad del sistema.
Además, favorece la integración con servicios externos mediante APIs REST, permitiendo aplicar patrones de diseño específicos (Facade, Observer, Chain of Responsibility) según las necesidades de cada módulo.

## Pros and Cons of the Options

* 0001-1 - Arquitectura basada en microservicios

Good, porque permite dividir la aplicación en servicios independientes según el dominio funcional (Clientes, Pedidos, Reparto, Estadísticas, Incidencias y Pagos).
Good, porque facilita el escalado y despliegue individual de cada servicio, mejorando la resiliencia y mantenibilidad del sistema.
Good, porque favorece la integración con servicios externos y la comunicación asíncrona mediante APIs REST y eventos.
Bad, porque aumenta la complejidad operativa(coordinación, monitorización y pruebas entre servicios).
Bad, porque requiere una gestión cuidadosa de la comunicación y la consistencia de datos entre microservicios.


* 0001-2 - Arquitectura por capas

Good, porque permite una separación clara de responsabilidades (presentación, negocio, persistencia).
Good, porque facilita el mantenimiento del código dentro de un único despliegue.
Bad, porque los módulos siguen estando acoplados dentro del mismo sistema.
Bad, porque no permite escalabilidad ni despliegue independiente por dominio funcional.



