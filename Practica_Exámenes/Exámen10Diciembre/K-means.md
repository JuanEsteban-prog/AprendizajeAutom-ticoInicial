El algoritmo k-Means es un método de aprendizaje no supervisado que divide observaciones numéricas en $k$ grupos (clústeres). Su objetivo matemático es minimizar la suma de las distancias euclídeas al cuadrado entre cada dato y el centroide (el "centro") de su grupo. 

es como decidir dónde construir exactamente 3 Centros Pokémon en la región de Kanto para que la distancia al cuadrado desde cada entrenador hasta su centro más cercano sea la menor posible.

## Requisitos previos de los datos
Antes de aplicar k-Means, hay dos reglas fundamentales que suelen preguntar en exámenes:
- Escalas comparables: Como el algoritmo calcula distancias euclídeas, las variables deben estar en escalas similares (por ejemplo, estandarizadas) para que una variable con números muy grandes no domine sobre las demás.
- Sin identificadores ni etiquetas: Los IDs o etiquetas de texto no deben incluirse en la matriz de distancias

## Paso a paso del algoritmo
1. Inicialización: Se crean $k$ clústeres vacíos y se seleccionan $k$ centroides iniciales.
2. Fase de asignación: Se vacían los clústeres anteriores y, para cada dato, se calcula su distancia a todos los centroides; el dato se asigna al clúster cuyo centroide esté más cerca.
3. Fase de actualización: Para cada clúster, se recalcula su nuevo centroide sacando el promedio de todos los puntos asignados a ese grupo.
4. Condición de parada: Los pasos 2 y 3 se repiten hasta que los centroides dejan de cambiar de forma apreciable o se alcanza un número máximo de iteraciones

## La inercia y cómo elegir k
La inercia es precisamente esa suma de distancias euclídeas al cuadrado que k-Means busca minimizar. Sin embargo, tiene una trampa importante: la inercia siempre disminuye al aumentar $k$, incluso cuando agregar más grupos ya no tiene sentido ni utilidad práctica. Un valor alto de $k$ no garantiza una mejor partición. 


Para elegir un $k$ adecuado, no basta con mirar un solo criterio:

- Método del codo: Orienta la elección buscando el punto donde la caída de la inercia deja de ser pronunciada.
- Coeficiente de silueta: Sirve para contrastar qué tan bien separados y compactos están los grupos.
- Criterio práctico: Siempre hay que revisar el tamaño de los grupos y si tienen una interpretación útil para el problema

## Preguntas clave
- ¿Por qué obtengo resultados ligeramente distintos si ejecuto k-Means varias veces con los mismos datos y cómo lo soluciono?
  
    Porque el algoritmo depende de dónde caigan los centroides iniciales. Para solucionarlo, debes fijar una semilla (para asegurar reproducibilidad al comparar configuraciones) y probar varias inicializaciones antes de quedarte con una solución final e interpretarla.

- ¿Por qué k-Means falla si los datos tienen formas alargadas (no circulares) y qué alternativa usar?

    Al usar distancia euclídea hacia un centroide promedio, k-Means asume naturalmente que los grupos son esféricos o circulares y de tamaño similar. Cuando los datos tienen formas alargadas o irregulares, conviene usar alternativas basadas en densidad como DBSCAN.