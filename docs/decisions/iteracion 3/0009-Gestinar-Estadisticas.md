# 0009-Gestonar-Estadisticas.
* Status: proposed
* Date: 12/11/2025
* Decision-Makers: Adam El Kassmi Serroukh, Victor Omar Llantoy Núñez del Arco, Santiago Sánchez-Merino Pérez.
* Consulted: Mario Aparisi Castro, David Esteban Bernardo
* Informed: Ariel Rodríguez Lozano, Rubén Ruiz Martín 


## Context and Problem Statement

El microservicio de estadísticas debe recibir datos procedentes de diversos módulos del sistema: pedidos, rutas, camiones, clientes e incidencias.
Estos datos se generan en tiempo real y representan eventos relevantes para la operación logística.

El objetivo del módulo es:

Producir estadísticas en tiempo real o casi real.

Permitir informes históricos y analíticos.

Consolidar información heterogénea sin afectar al rendimiento de los microservicios operativos.

Poder escalar ante un aumento de pedidos, rutas o ubicaciones de camiones.
 
## Decision Drivers

* RF-15 - El sistema debe generar estadísticas sobre el estado de los pedidos (pendientes, procesados, entregados, etc.). 

* RF-16 - El sistema debe generar estadísticas sobre la ubicación y estado en tiempo real de los camiones.

* RF-17 - El sistema debe ofrecer informes estadísticos de clientes (número de pedidos, volumen de compra, etc.).


## Considered Options

* 0009-1 – Procesamiento estadístico event-driven.

* 0009-2 – Procesamiento estadístico batch mediante.




## Decision Outcome

* 0009-1 — Procesamiento estadístico event-driven basado en eventos asíncronos.

Esta solución permite que el microservicio de estadísticas reciba los cambios del sistema en tiempo real mediante eventos emitidos cuando un pedido cambia de fase, un camión cambia de ubicación, un cliente realiza un nuevo pedido, se produce una incidencia, etc.

Los eventos se procesan de forma continua y se consolidan en el almacén analítico, permitiendo estadísticas actualizadas de manera rápida.

La estrategia event-driven también se adapta mejor a una arquitectura basada en microservicios y facilita la escalabilidad.


## Pros and Cons of the Options

* 0009-1 – Procesamiento estadístico event-driven.

Good, porque permite estadísticas actualizadas en tiempo real o casi real.

Good, porque evita consultas pesadas sobre bases de datos transaccionales.

Good, porque es escalable ante un gran volumen de pedidos, eventos de rutas o ubicaciones.

Good, porque pacilita alertas y métricas instantáneas.

Bad, porque tiene mayor complejidad en la arquitectura (mensajería, colas o streams).

Bad, porque requiere garantizar la entrega, orden y consistencia de eventos.

* 0009-2 – Procesamiento estadístico batch

Good, porque tiene una arquitectura muy simple.

Good, porque es fácil de implementar con cron jobs o cargas programadas.

Bad, porque no permite estadísticas en tiempo real.

Bad, porque la información puede quedarse desactualizada entre procesos.

