# Exercise 1: Flight System

Una aerolínea tiene una serie de vuelos de solo ida. Este grafo representa las conexiones entre ciudades y el costo de cada vuelo.

## a) Grafo del sistema de vuelos
El grafo es dirigido y ponderado, ya que cada vuelo tiene dirección y un precio asociado.

![Diagrama del grafo](diagrama.png)

## b) ¿Es dirigido? ¿Es ponderado?
- **Dirigido:** Sí, porque los vuelos son solo de ida.
- **Ponderado:** Sí, porque cada arista tiene un costo.

## c) Grado de entrada y salida de cada ciudad

| Ciudad     | Grado de salida | Grado de entrada |
|------------|------------------|------------------|
| México     | 2 | 1 |
| Cancún     | 1 | 2 |
| Monterrey  | 2 | 1 |
| Miami      | 1 | 2 |
| Houston    | 1 | 1 |

## d) Ciudad con más vuelos salientes
México y Monterrey (2 cada una).

## e) Ruta más barata de México a Miami
1. México → Cancún → Miami = **$5000**  
2. México → Monterrey → Houston → Miami = **$5800**

**Ruta más barata: México → Cancún → Miami ($5000)**

## f) Ciclos existentes
Existe el ciclo:  
**México → Cancún → Miami → México**