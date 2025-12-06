# Exercise 2: Computer Network

Se modela la red de una oficina usando un grafo donde cada dispositivo es un vértice y cada conexión física es una arista.

## a) Grafo de la red
El grafo representa conexiones entre Router, Servidor, Switches, PCs e impresoras.

![Diagrama del grafo](diagrama.png)

## b) Cantidad de vértices y aristas
- **Vértices (10):** Router, Servidor, Switch1, Switch2, PC1, PC2, Impresora1, PC3, PC4, Impresora2  
- **Aristas (9):**
  - Router–Servidor  
  - Router–Switch1  
  - Router–Switch2  
  - Switch1–PC1  
  - Switch1–PC2  
  - Switch1–Impresora1  
  - Switch2–PC3  
  - Switch2–PC4  
  - Switch2–Impresora2  

## c) ¿Es conexo?
Sí. Todos los dispositivos se pueden alcanzar mediante el Router.

## d) ¿Es un árbol?
Sí:
- No tiene ciclos  
- Tiene 10 vértices y 9 aristas  
- Hay un solo camino entre cualquier par de nodos  

## e) Componentes si se desconecta el Router
El grafo se divide en **3 componentes**:

1. Servidor  
2. Switch1, PC1, PC2, Impresora1  
3. Switch2, PC3, PC4, Impresora2  

## f) Dispositivo más crítico
**El Router**, porque su falla deja incomunicados todos los grupos.