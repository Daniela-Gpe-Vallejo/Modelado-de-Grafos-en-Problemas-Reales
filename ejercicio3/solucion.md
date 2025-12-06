# Exercise 3: Routes to Get to College

Este grafo modela las posibles rutas de transporte que utilizo para llegar desde mi casa a la universidad.

## a) Descripción del problema
El grafo representa diferentes caminos con sus tiempos estimados entre casa, paradas de transporte y la universidad.

## b) Vértices
- Casa  
- ParadaBus  
- ParadaTaxi  
- Oxxo  
- TerminalMetro  
- Universidad  

## c) Aristas (rutas con tiempos)
- Casa → ParadaBus (10 min)  
- Casa → ParadaTaxi (4 min)  
- ParadaBus → Oxxo (6 min)  
- ParadaTaxi → Oxxo (3 min)  
- Oxxo → TerminalMetro (8 min)  
- TerminalMetro → Universidad (7 min)  
- ParadaBus → Universidad (25 min)

Total: **7 aristas**

## d) Diagrama del grafo
![Diagrama del grafo](diagrama.png)

## e) Análisis del grafo
- **Grados:**  
  - Casa: salida 2  
  - Oxxo: entrada 2, salida 1  
- **Conexidad:** El grafo es conexo, todos los vértices se conectan mediante Oxxo.  
- **Ciclos:** No existen ciclos (todas las rutas avanzan hacia la universidad).

## f) Pregunta interesante: ¿Cuál es la ruta más rápida?
1. Casa → ParadaBus → Universidad = 35 min  
2. Casa → ParadaBus → Oxxo → TerminalMetro → Universidad = 31 min  
3. Casa → ParadaTaxi → Oxxo → TerminalMetro → Universidad = **22 min**

**Ruta más rápida: 3 (22 min).**