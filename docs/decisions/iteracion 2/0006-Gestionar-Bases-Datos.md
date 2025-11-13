# 0006-Gestionar-Bases-Datos.
* Status: proposed
* Date: 05/11/2025
* Decision-Makers: Adam El Kassmi Serroukh, Victor Omar Llantoy Núñez del Arco, Santiago Sánchez-Merino Pérez.
* Consulted: Mario Aparisi Castro, David Esteban Bernardo
* Informed: Ariel Rodríguez Lozano, Rubén Ruiz Martín 

## Context and Problem Statement
Tras la decisión de implementar una arquitectura basada en microservicios, es necesario elegir un sistema de gestión de bases de datos (SGBD) SQL.

La arquitectura requiere bases de datos independientes por servicio (Patrón Database-per-Service) para dominios como Clientes, Pedidos y Reparto. El sistema debe manejar datos fuertemente relacionales (clientes asociados a pedidos, pedidos a rutas) y garantizar transacciones consistentes (ACID), especialmente para el proceso de pedidos en 3 fases.


## Decision Drivers
* RD-05: La arquitectura será centrada en los microservicios (requiere independencia de datos).

* RD-01: Proceso de pedidos en tres fases secuenciales (requiere alta consistencia transaccional, ACID).

* RF-04: Asociar pedido a cliente (necesidad de integridad referencial y relaciones).

* RF-10: Historial pedidos (almacenamiento de datos relacionales).

* RF-15, RF-16, RF-17: Realizar estadísticas y informes (necesidad de ejecutar consultas analíticas y joins complejos).

## Considered Options
* 0003-1-PostgreSQL

* 0003-2-MySQL

* 0003-3-SQL Server


## Decision Outcome
Chosen option: "0003-1-PostgreSQL"

Se selecciona PostgreSQL como gestor SQL principal para los microservicios.

Su robustez, su completo soporte al estándar SQL y su fiabilidad en transacciones (ACID) son esenciales para garantizar la lógica de negocio de las fases de pedidos. Es ideal para manejar las relaciones entre clientes y pedidos y para ejecutar las consultas complejas requeridas por las estadísticas. Además, gracias a ser open-source y gracias a tener una excelente compatibilidad con contenedores, lograremos que PostgreSQL se adapte perfectamente a nuestra arquitectura de microservicios.

## Pros and Cons of the Options
* 0003-1-PostgreSQL

Good, porque tiene madurez, potencia y soporte completo de características SQL. 

Good, porque es ideal para microservicios, transacciones complejas  y datos relacionales.

Good, porque tiene gran capacidad para consultas analíticas complejas. 

Good, porque es compatible con herramientas modernas (Docker, ORM, CI/CD) afines a microservicios.

Bad, porque su curva de aprendizaje inicial puede ser mayor que MySQL.

* 0003-2-MySQL

Good, porque es muy usado, fácil de configurar y tiene una amplia comunidad.

Bad, porque tiene menor soporte para operaciones complejas y consultas analíticas avanzadas. 

Bad, porque tiene menor robustez en concurrencia elevada (podría afectar el módulo de Pedidos).

* 0003-3-SQL Server

Good, porque tiene integración nativa con tecnologías Microsoft.

Bad, porque requiere licencia (coste) y es menos flexible para entornos de contenedores Linux, que son estándar en microservicios.

