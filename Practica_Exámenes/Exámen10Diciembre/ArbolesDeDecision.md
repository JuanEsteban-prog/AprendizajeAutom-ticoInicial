# Fundamentos, interpretabilidad y cuándo elegir un Árbol de Decisión
Un Árbol de Decisión es un modelo supervisado (sirve tanto para clasificación como para regresión) que particiona el espacio de datos de forma recursiva mediante reglas condicionales del tipo si característica <= umbral, ve a la izquierda; si no, a la derecha. A diferencia de una red neuronal o una SVM con kernel RBF (modelos de "caja negra"), un árbol es un modelo de caja blanca altamente interpretable.

## ¿Por qué es importante la interpretabilidad y cuándo conviene usarlo?

La interpretabilidad permite auditar, justificar y confiar en las decisiones de un modelo ante usuarios no técnicos o reguladores

-  Ventajas de la interpretabilidad:
   - Traduce la predicción en reglas lógicas explícitas y fáciles de explicar (ideal en sectores regulados o críticos como predicciones en salud o clasificación y scoring crediticio de clientes).
   - Permite detectar sesgos, errores en los datos o variables que realmente impulsan la decisión.
- Cuándo preferir un Árbol de Decisión frente a otros modelos:
  - Cuando explicar el porqué de cada predicción pesa tanto como la exactitud.
  - Cuando los datos tabulares tienen relaciones no lineales e interacciones complejas entre variables.
  - Cuando tienes variables en escalas muy distintas y quieres un preprocesamiento mínimo (ventaja clave de examen: a diferencia de k-NN, SVM y redes neuronales, los árboles de decisión NO requieren escalar ni normalizar las variables, porque los cortes $x_j \le t$ son invariantes a transformaciones monótonas).  

## Cómo leer visualmente un árbol de decisión
Al graficar un árbol (por ejemplo, con plot_tree), cada caja contiene cinco datos clave para interpretar cualquier predicción: 
1. Regla de corte (en nodo raíz y nodos internos): la condición que divide el nodo (ej. edad <= 35.5). Por convención en Scikit-learn, verdadero va a la izquierda y falso a la derecha. El nodo raíz sie
2. Impureza (gini o entropy en clasificación; squared_error en regresión): qué tan mezclados están los datos en ese nodo ($0$ significa nodo totalmente puro).
3. samples: número de observaciones de entrenamiento que llegaron a ese nodo.
4. value: conteo de muestras por cada clase dentro del nodo (o el valor predicho promedio en regresión).
5. class: etiqueta mayoritaria que el nodo asignaría si fuera una hoja.

## Los 5 criterios de construcción (Clasificación vs. Regresión)

1. Criterio de partición: define la estrategia para dividir los datos en subconjuntos en cada nodo. En Scikit-learn (algoritmo CART), las divisiones son siempre binarias ($x_j \le t$ frente a $x_j > t$), buscando entre todas las variables y posibles puntos de corte el que mejor separe los datos (otros algoritmos clásicos como ID3/C4.5 permiten particiones múltiples para variables categóricas).
2. Criterio de selección: es la métrica matemática que cuantifica la "impureza" de un nodo para elegir la mejor división posible:
    - Entropía ($H$): mide el desorden o incertidumbre de un nodo con proporciones de clase $p_k$:
        $$H(S) = -\sum_{k=1}^{K} p_k \log_2(p_k)$$

        Vale $0$ si el nodo es totalmente puro (una sola clase) y alcanza su máximo ($\log_2 K$, es decir, $1$ en clasificación binaria) cuando las clases están perfectamente repartidas.


    - Ganancia de información ($IG$): representa cuánto se reduce la entropía (incertidumbre) al dividir un nodo padre $S$ en subconjuntos hijos $S_v$ usando una variable y umbral determinados:
        $$IG(S, A) = H(S) - \sum_{v} \frac{\vert{}S_v\vert{}}{\vert{}S\vert{}} H(S_v)$$

    El árbol escoge en cada paso la división con mayor ganancia de información.
    - Índice de Gini: mide la probabilidad de clasificar mal un elemento elegido al azar si se etiquetara según la distribución del nodo:
        $$\text{Gini}(S) = 1 - \sum_{k=1}^{K} p_k^2$$

    - ¿Cómo afecta elegir 'gini' frente a 'entropy'? En la mayoría de datasets producen estructuras y rendimientos muy parecidos; sin embargo, gini tiende a aislar más rápido la clase más frecuente en su propia rama, mientras que entropy suele generar árboles ligeramente más balanceados (y es algo más costoso computacionalmente).
3. Criterio de parada: indica cuándo detener la división de un nodo (cuando el nodo ya es puro, no quedan divisiones que mejoren la métrica, o se alcanza un límite configurado como profundidad máxima o mínimo de muestras). ¿Por qué es crucial? Sin un criterio de parada, el árbol sigue dividiendo hasta crear una hoja por cada dato (o grupo puro diminuto), memorizando el ruido y cayendo en sobreajuste (overfitting) severo.
4. Criterio de clasificación (asignación en hojas): define cómo emite la predicción una hoja terminal: en clasificación asigna la clase mayoritaria del nodo hoja (y puede devolver probabilidades según las frecuencias relativas); en regresión asigna el promedio de los valores $y$ que cayeron en esa hoja.
5. Control de complejidad y poda: regula el tamaño del árbol mediante límites previos (max_depth) o poda posterior (ccp_alpha) para equilibrar generalización e interpretabilidad.

# Control de complejidad y Poda (Pre-pruning vs. Post-pruning)
Los árboles de decisión son modelos de bajo sesgo y alta varianza: pequeños cambios en los datos de entrenamiento pueden producir un árbol muy distinto, y un árbol sin restricciones casi siempre sobreajusta. Podar un árbol significa recortar o impedir ramas que aportan poca mejora real y solo memorizan ruido, aumentando la capacidad de generalización y la interpretabilidad.

Existen dos formas principales de podar un árbol:
- Pre-poda (Pre-pruning): detiene el crecimiento del árbol antes de que se vuelva demasiado complejo imponiendo restricciones en los hiperparámetros:
  - max_depth: limita la profundidad máxima del árbol. Un max_depth muy pequeño provoca subajuste (árbol demasiado simple); uno muy grande o None provoca sobreajuste.
  - min_samples_split y min_samples_leaf: exigen un mínimo de datos para dividir un nodo o para formar una hoja válida.
- Post-poda (Post-pruning) por costo-complejidad (ccp_alpha): primero deja crecer el árbol y luego recorta subárboles que no justifican su complejidad minimizando la función penalizada:
    $$R_\alpha(T) = R(T) + \alpha \vert{}T\vert{}$$

donde $R(T)$ es el error total (impureza) de las hojas del árbol $T$, $\vert{}T\vert{}$ es el número de hojas y $\alpha \ge 0$ (ccp_alpha) es la penalización por complejidad.

Efecto de la poda en rendimiento e interpretabilidad: Una poda bien calibrada (mediante validación) puede reducir levemente la exactitud en entrenamiento, pero mejora el rendimiento en datos nuevos al eliminar el sobreajuste y, al mismo tiempo, hace el árbol mucho más compacto y comprensible.

