# Task 1.2: Graph Modeling

## Información
- **Nombre:** Daniela Guadalupe
- **Fecha:** 05/12/2025

---

## Ejercicio 1: Sistema de Vuelos

Este ejercicio modela una red de vuelos de solo ida entre distintas ciudades.  
El grafo es **dirigido** y **ponderado**, pues cada vuelo tiene dirección y precio.

### Resumen de la solución
- Se construyó un grafo dirigido con pesos (costos de vuelos).
- Se calcularon grados de entrada y salida para cada ciudad.
- Se identificó la ruta más barata de México a Miami.
- Se encontró un ciclo dentro del grafo (México → Cancún → Miami → México).

![Diagrama](ejercicio1/diagrama.png)

---

## Ejercicio 2: Red de Computadoras

Se modela la red de una oficina: router, servidor, switches, PCs e impresoras.  
Las conexiones se representan como un grafo **no dirigido**.

### Resumen de la solución
- El grafo contiene 10 vértices y 9 aristas.
- La red completa es conexa.
- Es un árbol (no tiene ciclos y cumple n−1 aristas).
- Si el router falla, la red se fragmenta en 3 componentes.
- El dispositivo más crítico es el **Router**.

![Diagrama](ejercicio2/diagrama.png)

---

## Ejercicio 3: Rutas para llegar a la Universidad

Se modela un sistema de rutas reales desde casa hasta la universidad, considerando paradas, tiempos y medios de transporte.

### Resumen de la solución
- Se crearon 6 vértices y 7 aristas con tiempos estimados.
- El grafo es conexo y no tiene ciclos.
- Se analizaron los grados de cada nodo.
- Se encontró la ruta más rápida hacia la universidad (22 minutos).

![Diagrama](ejercicio3/diagrama.png)

---

## Conclusión General

En estos tres ejercicios se aplicaron conceptos fundamentales de grafos:  
- **Grafos dirigidos y no dirigidos**  
- **Grafos ponderados**  
- **Grados de vértices**  
- **Conexidad**  
- **Ciclos**  
- **Análisis de rutas óptimas**  

El modelado permitió representar situaciones reales mediante estructuras gráficas y analizar propiedades importantes para resolver problemas del mundo real.

---

## Enlace al repositorio
(Coloca aquí el enlace cuando subas tu tarea)