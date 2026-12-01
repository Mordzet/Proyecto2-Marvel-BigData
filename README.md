# Proyecto 2: Marvel — Grafo de Superhéroes

Análisis del grafo de co-apariciones del Universo Marvel utilizando **Apache Spark (PySpark)** con RDDs y DataFrames.

## Qué resuelve este proyecto

1. **Superhéroe más popular (RDDs):** Carga el grafo no estructurado (`Marvel+Graph`), separa los identificadores con `flatMap`, genera pares `(id, 1)` con `map`, acumula el total de co-apariciones mediante `reduceByKey` y cruza el resultado con `Marvel+Names` para obtener los personajes más conectados.
2. **Superhéroes menos populares (DataFrames):** Convierte los conteos y el catálogo de nombres a DataFrames, calcula dinámicamente el valor mínimo de apariciones (`min`) y realiza un `join` para listar los personajes con una sola aparición.
3. **Grados de separación con BFS (Algoritmo iterativo distribuido):** Implementa Búsqueda en Anchura (*Breadth-First Search*) sobre RDDs con estados `VISITADO` / `NO_VISITADO`, acumulador de parada y registro de nodos padre para hallar la distancia mínima y reconstruir la ruta entre dos superhéroes (por ejemplo, *Spider-Man* e *Iron Man*).

## Resultados principales

- **Superhéroe más popular:** `CAPTAIN AMERICA` (`ID 859`) con **1,937** apariciones, seguido de `SPIDER-MAN/PETER PAR` (`1,745`) e `IRON MAN/TONY STARK` (`1,532`).
- **Superhéroes menos populares:** Mínimo dinámico real de **1** aparición en **19** personajes del catálogo.
- **Grados de separación (BFS):** `Spider-Man (5306)` → `Iron Man (2664)` a **1 grado**, `ADAM 3,031 (14)` a **2 grados** y `RAI (4485)` a **3 grados**.

## Estructura

- `Proyecto2_Marvel_Superheroes.ipynb`: Notebook principal con el código documentado y las salidas de ejecución.
- `Presentacion_Proyecto2_Marvel.pdf`: Presentación visual del proyecto y sus resultados.
- `DATOS/superhero/`: Carpeta local donde se descargan automáticamente `Marvel+Names` y `Marvel+Graph` al ejecutar la primera celda (excluida en `.gitignore`).

## Ejecución

Abrir `Proyecto2_Marvel_Superheroes.ipynb` en Jupyter o VS Code y ejecutar todas las celdas en orden. Si los archivos de datos no están presentes en `./DATOS/superhero/`, la celda inicial los descarga automáticamente desde el repositorio del curso.
