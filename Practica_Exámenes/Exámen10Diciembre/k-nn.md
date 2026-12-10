## Conceptos necesarios
- ¿Donde se aplica el aprendizaje supervisado?

   En cualquier problema donde tengamos datos históricos etiquetados(Entradas X y respuesta correcta y). por ejemplo: Detectar correos de spam, predecir el precio de una casa, diagnosticar enfermedades o aprobar créditos.

- Modelos de regresión(predicen un número continuo): Regresión lineal, árboles de decisión para regresión, SVR y k-NN regresor.
- Modelos de clasificación(predicen una categoría o clase): Regresión logística, k-NN clasificador, SVM, Árboles de decisión y redes neuronales.
- underfittin(subajuste): El modelo es demasiado simple y no logra capturar el patrón real de los datos. Rinde mal tanto en entrenamiento como en prueba(sesgo alto).
- Overfitting(Sobreajuste): El modelo memoriza los datos del entrenamiento, incluido el ruido. Rinde excelente en el entrenamiento, pero mal con datos nuevos (alta varianza).

## Cómo funciona k-NN?
k-Nearest Neighbors (k-NN) parte de una idea intuitiva: dime con quién andas y te diré quién eres. Si en una fiesta no sabes si alguien prefiere pizza o sushi, miras qué prefieren sus $k$ amigos más cercanos y asumes que elegirá lo mismo. 

Técnicamente, es un algoritmo supervisado, no paramétrico y de aprendizaje perezoso (lazy learner): no construye una ecuación matemática durante el entrenamiento; simplemente memoriza los datos y hace todo el trabajo de cálculo cuando llega un punto nuevo para predecir.

Paso a paso: ¿cómo decide la clase cuando $k=3$?

Si llega un dato nuevo y configuras $k=3$, el algoritmo ejecuta exactamente tres pasos:   
1. Calcula la distancia desde el punto nuevo hacia todos los puntos del conjunto de entrenamiento.
2. Selecciona los 3 puntos más cercanos (los de menor distancia).
3. Toma la decisión según el tipo de problema:
    - Clasificación: Votación por mayoría. Si 2 vecinos son "pizza" y 1 es "sushi", asigna "pizza". En clasificación binaria conviene elegir un $k$ impar para evitar empates.
    - Regresión: Calcula el promedio (o promedio ponderado) de los valores numéricos de esos 3 vecinos.

Parámetros fundamentales

Los tres hiperparámetros que debes dominar son el valor de $k$, la métrica de distancia y el peso por distancia:
- Valor de $k$ (número de vecinos): Controla el equilibrio entre overfitting y underfitting.
    - $k$ muy pequeño (ej. $k=1$): Crea fronteras muy irregulares. Un solo dato atípico puede arruinar la predicción $\rightarrow$ overfitting (bajo sesgo, alta varianza).
    - $k$ muy grande (ej. $k=100$): Suaviza demasiado la frontera, pierde información local y tiende a predecir siempre la clase mayoritaria del dataset $\rightarrow$ underfitting (alto sesgo, baja varianza).
- Métricas de distancia: Definen qué significa estar cerca.
  - Euclidiana(L2): La distancia en línea recta entre dos puntos $p$ y $q$. Es la opción por defecto para datos continuos, aunque penaliza mucho las diferencias grandes (es más sensible a outliers).
    $$d_{\text{euclidiana}}(p, q) = \sqrt{\sum_{i=1}^{n} (p_i - q_i)^2}$$

  -  Manhattan(L1): Suma de las diferencias absolutas (como caminar por cuadras de una ciudad). Suele comportarse mejor que la euclidiana cuando hay muchas dimensiones o valores atípicos.
    $$d_{\text{manhattan}}(p, q) = \sum_{i=1}^{n} |p_i - q_i|$$

- Peso por distancia(weights):
    - Uniforme('uniform'): Todos los $k$ vecinos tienen el mismo peso en la votación.
    - Por distancia('distance'):  Los vecinos más cercanos tienen mayor peso (proporcional a $1/d$) que los más lejanos. Esto ayuda a desempatar y reduce el efecto de vecinos que entran en el top $k$ pero en realidad están lejos.

## Escalado, validación sin fuga de datos y código en Pythond
### ¿Por qué es obligatorio normalizar o escalar los datos?
Como k-NN depende estrictamente de distancias geométricas, las variables con escalas grandes dominan el cálculo. Si tienes Edad (rango 20–60) e Ingresos (rango 1,000–10,000), una diferencia pequeña en ingresos pesará muchísimo más que una gran diferencia de edad, volviendo irrelevante la variable edad. Por eso se escalan todas las variables antes de aplicar k-NN (por ejemplo, con StandardScaler o MinMaxScaler).

### Flujo correcto en práctica (evitar Data Leakage)
El método de experimentación que exige la clase tiene una regla estricta: el escalado se ajusta únicamente con los datos de entrenamiento, los hiperparámetros ($k$ y distancia) se eligen en validación, y el conjunto de prueba se toca una sola vez al final.

Si calculas la media y desviación estándar usando todo el dataset antes de dividirlo, cometes fuga de datos (data leakage), haciendo que tus métricas de prueba sean falsamente optimistas.


## Preguntas de entrevista y de investigación de la clase resueltas
1. Si aumento $k$ de 1 a 100, ¿siempre mejorará la generalización?
No. Aumentar $k$ reduce la varianza (menos ruido), pero a partir de cierto punto aumenta demasiado el sesgo. Con $k=100$, el modelo promedia vecinos muy lejanos, borra los límites reales entre clases y cae en underfitting. El $k$ óptimo siempre se busca probando en validación (o validación cruzada).

2. ¿Qué pasa cuando el dataset crece mucho y cómo se soluciona?
Al ser un lazy learner, la predicción se vuelve computacionalmente costosa (complejidad $O(N \cdot d)$, donde $N$ es el número de registros y $d$ el número de variables) y consume mucha memoria RAM. Para mitigarlo se utilizan:
- Estructuras de partición espacial como KD-Trees o Ball Trees (aceleran la búsqueda sin comparar contra todos los puntos).
- Reducción de dimensionalidad (como PCA) para bajar $d$.
- Búsqueda de vecinos aproximados (ANN, como FAISS o HNSW) en datasets masivos.
- Selección de prototipos o submuestreo para reducir $N$.

3. ¿Qué tan sensible es al ruido o valores atípicos (outliers) y cómo mitigarlos?
Es muy sensible, especialmente si $k$ es pequeño y se usa distancia euclidiana (elevar al cuadrado amplifica los valores extremos). Para mitigarlo:
- Detectar y limpiar outliers en preprocesamiento (usando rango intercuartílico IQR o Z-score).
- Usar escaladores robustos como RobustScaler (basado en mediana e IQR en lugar de media y desviación estándar).
- Aumentar el valor de $k$, activar weights='distance' o cambiar a distancia Manhattan.

