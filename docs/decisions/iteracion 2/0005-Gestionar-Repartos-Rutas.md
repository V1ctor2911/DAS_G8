# 0005-Gestionar-Repartos-Rutas.
* Status: proposed
* Date: 05/11/2025
* Decision-Makers: Adam El Kassmi Serroukh, Victor Omar Llantoy Núñez del Arco, Santiago Sánchez-Merino Pérez.
* Consulted: Mario Aparisi Castro, David Esteban Bernardo
* Informed: Ariel Rodríguez Lozano, Rubén Ruiz Martín 

## Context and Problem Statement
El sistema debe gestionar el reparto y las rutas de las flotas de transporte. Una parte central de esta funcionalidad es la optimización de rutas, que depende de lógica de negocio compleja.

Específicamente, el sistema cuenta con dos algoritmos de optimización distintos. El sistema debe ser capaz de seleccionar y ejecutar uno de estos algoritmos dinámicamente, basándose en criterios de tiempo de ejecución como "el tipo de ruta y la capacidad del camión".

Se debe decidir un patrón de diseño de software dentro del microservicio de reparto y rutas que permita gestionar esta selección de algoritmos de forma limpia, mantenible y escalable para futuras incorporaciones de nuevos algoritmos.

## Decision Drivers
* RD-02: La gestión de reparto y rutas debe utilizar dos algoritmos de optimización diferentes.

* RF-13: El sistema debe seleccionar automáticamente uno de los dos algoritmos de optimización según el tipo de ruta y la capacidad del camión.

## Considered Options

* 0005-1: Lógica condicional (If/Else o Switch)

* 0005-2: Patrón de diseño "Strategy" (Estrategia)

* 0005-3: Patrón de diseño "Factory Method" (Método de Fábrica)

## Decision Outcome
Chosen option: "0005-2: Patrón de diseño Strategy"

Se selecciona el patrón Strategy porque modela exactamente el requisito del problema. Este patrón permite definir una familia de algoritmos (los dos algoritmos de optimización), encapsular cada uno en una clase separada y hacerlos intercambiables.

El microservicio de Rutas actuará como el contexto, y en tiempo de ejecución, seleccionará e inyectará la estrategia (algoritmo de los dos usados) concreta a utilizar basándose en el tipo de ruta y la capacidad del camión. Esto proporciona una solución limpia, desacoplada y altamente mantenible.

## Pros and Cons of the Options

* 0005-1: Lógica condicional (If/Else o Switch)

Good, porque es simple de implementar inicialmente para solo dos algoritmos. Bad, porque acopla la lógica de selección con la implementación, creando una estructura monolítica difícil de probar y mantener.

* 0005-2: Patrón de diseño "Strategy" (Estrategia)

Good, porque encapsula perfectamente cada algoritmo en su propia clase, cumpliendo el principio de Responsabilidad Única. 
Good, porque permite añadir nuevos algoritmos en el futuro sin modificar el servicio que los utiliza. Good, porque desacopla la lógica de selección de la implementación de los algoritmos. 
Bad, porque introduce un pequeño aumento en la complejidad estructural (más clases e interfaces) en comparación con un simple if.

* 0005-3: Patrón de diseño "Factory Method" (Método de Fábrica)

Good, porque también permite la creación de objetos (algoritmos) sin exponer la lógica de creación. Bad, porque está más enfocado en la creación de objetos que en la variación del comportamiento en tiempo de ejecución. El patrón Strategy es un modelo más directo para algoritmos intercambiables.