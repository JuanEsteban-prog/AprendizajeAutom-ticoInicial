# Combinación de clasificadores: Votación y el rol de la diversidad
Los métodos combinados (ensembles) entrenan varios clasificadores base y agregan sus salidas para tomar una decisión final más precisa y estable que la de un modelo individual.

## Votación por mayoría vs. Promedio de probabilidades
Al combinar predicciones en clasificación existen dos formas principales de agregar los resultados:
- Votación por mayoría (hard voting): cada clasificador emite su etiqueta predicha y gana la clase más votada.
- Promedio de probabilidades (soft voting): se promedian las probabilidades estimadas por cada modelo para cada clase y se elige la de mayor probabilidad promedio (da más peso a los modelos que predicen con mayor confianza).

## ¿Por qué la diversidad es obligatoria?
Combinar clasificadores no garantiza mejorar el rendimiento por sí solo:
- Errores complementarios (alta diversidad): si tres clasificadores se equivocan en observaciones distintas, cuando uno falla los otros dos aciertan y la votación corrige el error individual.
- Errores compartidos (baja diversidad): si todos los clasificadores cometen los mismos errores en las mismas observaciones (por ejemplo, modelos idénticos entrenados con exactamente los mismos datos), combinarlos aporta poco o nada frente a usar uno solo, porque la mayoría repite exactamente el mismo fallo.   

# De Bagging a Bosques Aleatorios (Random Forests) y OOB
Para generar diversidad usando árboles de decisión (modelos de alta varianza), el temario distingue dos pasos progresivos:
- Bagging (Bootstrap Aggregating)
    Genera múltiples subconjuntos de entrenamiento mediante muestreo con reemplazo (bootstrap) de las observaciones del dataset original y entrena un árbol independiente en paralelo sobre cada muestra. Al promediar sus predicciones (regresión) o votar (clasificación), se cancelan fluctuaciones particulares y disminuye la varianza. Sin embargo, si existe una variable muy dominante, casi todos los árboles la elegirán en la raíz y quedarán muy parecidos entre sí.

- ¿Qué añade un Bosque Aleatorio (Random Forest)?
    Además del muestreo de observaciones (bootstrap) propio del bagging, un bosque aleatorio añade el muestreo aleatorio de atributos en cada división: en vez de evaluar todas las variables disponibles en cada nodo, solo considera un subconjunto aleatorio de atributos candidatos.
        - ¿Por qué reduce el sobreajuste frente a un único árbol? Un árbol individual memoriza ruido específico del entrenamiento (alta varianza). Al forzar que los árboles vean distintas muestras de datos y distintos subconjuntos de variables en cada corte, se obtienen árboles menos correlacionados; al combinarlos, sus errores individuales tienden a cancelarse y el conjunto generaliza mucho mejor.

## Hiperparámetros clave y estimación OOB

- n_estimators (número de árboles): al aumentarlo, las predicciones se estabilizan y la varianza baja (aunque crece el costo computacional y a partir de cierto punto el rendimiento se aplana).
- max_features (atributos candidatos por división): controla el equilibrio entre diversidad y fuerza de cada árbol. Valores pequeños producen árboles más diversos (menos correlacionados), pero individualmente más débiles; valores muy altos (cercanos al total de columnas) hacen que el bosque se comporte casi como un bagging normal.
- OOB (Out-Of-Bag): al muestrear con reemplazo, aproximadamente un $37\%$ de las observaciones de entrenamiento no entran en la muestra bootstrap de un árbol dado y pueden usarse para evaluarlo sin datos extra. Matiz obligatorio de examen: la métrica OOB es una estimación interna dentro de entrenamiento; es útil como apoyo rápido, pero no sustituye al conjunto de prueba reservado del protocolo del curso. 

# Boosting, Stacking y Cascading
A diferencia de bagging (donde los modelos se construyen en paralelo e independientemente), existen arquitecturas donde los modelos interactúan de forma secuencial o jerárquica:
- Boosting (dependencia entre etapas): entrena modelos débiles (por lo general árboles poco profundos) de manera secuencial, de modo que cada etapa intenta corregir los errores de las etapas anteriores para reducir principalmente el sesgo
  - AdaBoost: en cada iteración repondera las observaciones, aumentando el peso de los ejemplos mal clasificados para que el siguiente clasificador se concentre en ellos.
  - Gradient Boosting: en cada etapa ajusta un nuevo árbol para predecir correcciones (residuos / gradientes negativos) de una función de pérdida respecto al error acumulado por el ensamble previo.
- Stacking: entrena varios modelos base (frecuentemente de familias distintas, como SVM, k-NN y árboles) y usa sus predicciones como entradas de un metaclasificador que aprende cómo combinarlas de forma óptima.
- Cascading: organiza modelos en etapas donde las predicciones producidas por una etapa se añaden a las características disponibles para alimentar a las etapas posteriores (a diferencia de stacking, donde el metaclasificador decide solo a partir de las predicciones)

# Preguntas de investigación
1. ¿Cómo influyen los métodos combinados en la detección de anomalías en datasets con ruido?
    - Bagging y Bosques Aleatorios son muy robustos al ruido: al promediar muchos árboles construidos sobre muestras bootstrap, los puntos ruidosos aparecen solo en una fracción de los árboles y su impacto se diluye. Además, la idea de dividir aleatoriamente atributos inspira algoritmos dedicados a anomalías como Isolation Forest, que aísla valores atípicos porque requieren muchos menos cortes aleatorios para quedar separados del resto.
    - Boosting (especialmente AdaBoost) es mucho más sensible al ruido en las etiquetas y a los outliers: como concentra cada nueva etapa en corregir las observaciones con mayor error, puede terminar "persiguiendo" datos ruidosos y sobreajustando (en Gradient Boosting esto se mitiga usando pérdidas robustas como Huber o tasas de aprendizaje bajas).
2. ¿Cómo podrían los métodos combinados adaptarse a datasets dinámicos o en streaming?
En datos en flujo continuo (streaming) no se puede almacenar todo el historial ni reentrenar desde cero en cada llegada, además de que la distribución puede cambiar con el tiempo (concept drift). Los ensambles se adaptan mediante:  
    - Actualización incremental (online ensembles): algoritmos como Online Bagging (que simula el muestreo bootstrap asignando pesos de Poisson a cada nuevo dato que llega) o Adaptive Random Forests construidos con árboles incrementales (Hoeffding Trees).
    - Ventanas deslizantes y reemplazo de modelos: entrenar nuevos clasificadores base sobre los bloques de datos más recientes y descartar (o reducir el peso de) los modelos antiguos cuando un detector de drift nota que su error aumenta.