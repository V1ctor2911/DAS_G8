# 0008- Selección-Patrón-Consumo-API.
* Status: proposed
* Date: 12/11/2025
* Decision-Makers: Adam El Kassmi Serroukh, Victor Omar Llantoy Núñez del Arco, Santiago Sánchez-Merino Pérez.
* Consulted: Mario Aparisi Castro, David Esteban Bernardo
* Informed: Ariel Rodríguez Lozano, Rubén Ruiz Martín 


## Context and Problem Statement

Dada la arquitectura de microservicios (RD-05), la plataforma estará compuesta por múltiples servicios independientes (Clientes, Pedidos, Reparto, Pagos, etc.), cada uno exponiendo su propia API.

Los clientes del sistema (como la aplicación web frontal o futuras aplicaciones móviles) necesitarían conocer la ubicación y la interfaz de cada uno de estos microservicios. Esto crearía un alto acoplamiento entre el frontend y el backend, dificultaría la refactorización de los servicios y obligaría a implementar lógica de seguridad y autenticación en cada servicio de forma repetida.

Se necesita definir un patrón de acceso único que simplifique la comunicación del cliente, centralice la seguridad y desacople a los clientes de la topología interna de los microservicios.

## Decision Drivers

RD-05: La arquitectura será centrada en los microservicios.

## Considered Options

0008-1: Patrón API Gateway

0008-2: Comunicación Directa Cliente-a-Microservicio

## Decision Outcome

* Chosen option: "0008-1: Patrón API Gateway"

Se decide implementar un API Gateway como único punto de entrada para todas las solicitudes de clientes externos.

El API Gateway actuará como una fachada (Patrón Facade), enrutando las solicitudes entrantes a los microservicios correspondientes (Clientes, Pedidos, Reparto, etc.). Se encargará de gestionar la autenticación y autorización de forma centralizada, liberando a los microservicios de esta responsabilidad.

Esta decisión se alinea con RD-05, ya que es un patrón estándar para arquitecturas de microservicios que resuelve los problemas de seguridad, acoplamiento y gestión de API.

## Pros and Cons of the Options

* 0008-1: Patrón API Gateway

Good, porque centraliza la seguridad (autenticación, autorización) en un solo punto.

Good, porque desacopla a los clientes de la topología interna y de la lógica de los microservicios.

Good, porque simplifica el desarrollo del cliente, que solo consume un API unificada. 

Good, porque permite agregar respuestas de múltiples servicios en una sola solicitud. 

Bad, porque introduce un nuevo componente que debe ser desarrollado, desplegado y mantenido. 

Bad, porque puede convertirse en un cuello de botella si no se escala y diseña correctamente.

* 0008-2: Comunicación Directa Cliente-a-Microservicio

Good, porque es simple de implementar inicialmente (no hay componente extra). 

Good, porque tiene menor latencia de red en el caso más simple (un salto de red menos). 

Bad, porque acopla fuertemente al cliente con cada microservicio.

Bad, porque obliga al cliente a gestionar múltiples endpoints y direcciones. 

Bad, porque duplica la lógica de seguridad (autenticación) en el cliente o en cada microservicio individual. 
