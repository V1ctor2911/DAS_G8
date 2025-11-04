# Use Markdown Architectural Decision Records

## Context and Problem Statement

La compañía de productos alimenticios desea implementar una plataforma de gestión de procesos de compra, la cual abarca distintas áreas de negocio: clientes, pedidos, reparto y rutas, estadísticas, incidencias y pagos (vía Stripe).
El sistema debe ser seguro, escalable, modular y mantenible.

## Considered Options
una arquitectura para eventos en cuanto a las incidencias y pedidos y rutas

una arquitectura cliente-servidor en cuanto a las estadisticas

1. Arquitectura en capas (seleccionada)

Pros:

Claridad en la separación de responsabilidades.

Modelo ampliamente entendido y documentado.

Base sólida para migrar a microservicios en el futuro.

Facilita la trazabilidad y la gestión de cambios.

Contras:

Puede generar dependencias entre capas si no se respetan las reglas de acceso.

Requiere disciplina para mantener las interfaces bien definidas.

2. SOA / Microservicios

Pros:

Alta escalabilidad y despliegue independiente.

Mejor tolerancia a fallos.

Contras:

Mayor complejidad inicial.

Coste adicional en infraestructura, comunicación y monitoreo.

3. Monolítica

Pros:

Simple de implementar inicialmente.

Contras:

Dificulta la escalabilidad y mantenimiento a largo plazo.

4. Event-Driven

Pros:

Ideal para procesar flujos como pedidos o incidencias.

Contras:

Introduce complejidad en la gestión de eventos y consistencia.
## Decision Outcome

Arquitectura en capas (Layered Architecture) con orientación a servicios (SOA / Microservicios) como evolución natural.


