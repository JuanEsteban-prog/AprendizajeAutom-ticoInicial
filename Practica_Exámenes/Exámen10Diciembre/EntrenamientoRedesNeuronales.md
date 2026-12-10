# Retropropagación y diferenciación automática (AD en modo inverso)
Una red neuronal profunda es una composición encadenada de funciones $y = (f_K \circ f_{K-1} \circ \dots \circ f_1)(x)$, donde $f^0 = x$ y cada capa calcula $f^j = \sigma_j(A_{j-1}f^{j-1} + b_{j-1})$ con sus parámetros $\theta_i = \{A_i, b_i\}$. Para saber cómo ajustar un peso de las primeras capas cuando el error solo se mide en la salida, el entrenamiento separa claramente tres procesos: 

- Pasada hacia adelante (forward pass): evalúa la composición capa por capa desde $x$ hasta obtener la pérdida $L$, guardando todos los valores intermedios necesarios para derivar después.
- Pasada hacia atrás (backward pass o retropropagación): recorre la red en sentido inverso desde $L$ aplicando la regla de la cadena (diferenciación automática en modo inverso). Reutiliza los valores guardados del forward pass y las derivadas ya calculadas de capas posteriores:
$$\frac{\partial L}{\partial \theta_i} = \frac{\partial L}{\partial f^K}\frac{\partial f^K}{\partial f^{K-1}}\cdots\frac{\partial f^{i+2}}{\partial f^{i+1}}\frac{\partial f^{i+1}}{\partial \theta_i}$$

- Regla de las múltiples rutas: si una variable o peso influye en la pérdida a través de varios caminos del grafo computacional, su derivada total es la suma de las contribuciones de todas esas rutas.
- Distinción obligatoria de examen: retropropagación solo calcula gradientes usando los parámetros actuales; el optimi

# 3. Generalización, regularización y tabla de diagnóstico
Una pérdida de entrenamiento menor no garantiza un mejor modelo porque la red puede estar memorizando ruido particular de entrenamiento; cuando la curva de entrenamiento sigue bajando pero la de validación comienza a subir, aparece el sobreajuste (overfitting). Para controlarlo se aplican tres familias de técnicas:
- Regularización L1 (Lasso) y L2 (Ridge): Modifican la función objetivo sumando una penalización a los pesos, $\mathcal{J}(\theta) = \mathcal{L}_{\text{datos}}(\theta) + \lambda R(W)$, donde $\lambda$ se elige en validación (un $\lambda$ excesivo provoca subajuste). 
  - L1 ($R(W) = \sum \vert{}w_j\vert{}$): favorece soluciones dispersas (sparse), con pocos pesos distintos de cero. Pregunta de la diapositiva 21: cerca de cero, L1 mantiene una pendiente constante de magnitud $1$ a cada lado ($+1$ si $w > 0$, $-1$ si $w < 0$), lo que empuja pesos pequeños exactamente a cero.
  - L2 ($R(W) = \sum w_j^2$): penaliza mucho más los pesos grandes (su derivada es $2\lambda W$; al pasar $w$ de $1$ a $2$, L1 duplica su penalización pero L2 la cuadruplica), encogiendo pesos de forma suave sin anularlos por completo.
- Dropout: No altera la fórmula de la pérdida ni elimina neuronas permanentemente, sino que enmascara activaciones al azar durante el entrenamiento con $m_j \sim \text{Bernoulli}(1-q)$ y reescala $\tilde{h}_j = \frac{m_j h_j}{1-q}$ para preservar la activación esperada. En inferencia/validación la máscara se desactiva y participa toda la red. 
  - ¿Por qué la pérdida en entrenamiento puede ser mayor que en validación? Porque durante el entrenamiento Dropout apaga aleatoriamente una fracción $q$ de neuronas en cada lote (reduciendo la capacidad efectiva de la red y añadiendo ruido), mientras que en validación la red evalúa con el 100% de sus neuronas activas y estables (además, la pérdida de entrenamiento se promedia durante la época mientras los pesos todavía están mejorando).
- Parada temprana (Early Stopping) — matiz clave entre los dos documentos:
  - Para controlar sobreajuste y generalización, se monitorea la pérdida de validación (val_loss), deteniendo el entrenamiento cuando deja de mejorar y restaurando los mejores pesos observados.

## Preguntas de clase
1. El training loss baja suavemente, pero el validation loss oscila erráticamente: ¿qué pasa y cómo comprobarlo/solucionarlo?
- Hipótesis: conjunto de validación demasiado pequeño o con ejemplos atípicos/desbalanceados, tasa de aprendizaje demasiado alta que hace saltar los pesos alrededor de fronteras sensibles, batch size muy pequeño (actualizaciones ruidosas) o inicio de sobreajuste (pesos grandes que amplifican pequeñas variaciones en datos nuevos).
- Comprobación y solución: verificar el tamaño y estratificación del split de validación (o usar validación cruzada), reducir la tasa de aprendizaje o añadir un scheduler que la disminuya gradualmente, incrementar el batch size o añadir regularización L2/Dropout para suavizar la función aprendida.

2. Red muy profunda (50+ capas) con gradientes iniciales $\approx 10^{-10}$: ¿qué ocurre y cómo se soluciona?
- Diagnóstico: es el desvanecimiento del gradiente (vanishing gradient). Al aplicar la regla de la cadena a través de 50 capas, se multiplican decenas de derivadas locales; si las activaciones se saturan (como sigmoid, cuya derivada máxima es $0.25$, o tanh) o los pesos son pequeños, el producto decae exponencialmente hacia cero y las primeras capas dejan de aprender. 
- Comprobación y solución: inspeccionar la norma de los gradientes por capa; reemplazar activaciones saturantes por ReLU (o Leaky ReLU), usar inicialización adecuada (He para ReLU, Xavier/Glorot para tanh/sigmoide), incorporar Batch Normalization y añadir conexiones residuales (skip connections, estilo ResNet) para que el gradiente fluya directamente hacia las primeras capas.

3. ¿En qué escenarios conviene elegir L1, L2 o Dropout?
- L1: cuando hay muchas características redundantes o irrelevantes y buscas selección de variables (modelos dispersos con muchos pesos exactamente en cero).
- L2 (weight decay): opción base en casi cualquier red neuronal cuando todas las entradas aportan información y quieres evitar pesos extremos que sobreajusten el ruido.
- Dropout: especialmente útil en capas densas grandes de redes profundas donde las neuronas tienden a coadaptarse y memorizar combinaciones específicas del entrenamiento.

4. Con la arquitectura fija, ¿cómo mejorarías el desempeño de una red?
- Mejorando el preprocesamiento (escalado correcto y limpieza de outliers), añadiendo más datos o data augmentation, ajustando tasa de aprendizaje y learning rate schedules, probando otro optimizador (ej. pasar de SGD a Adam o SGD+Momentum), afinando batch size, cambiando la inicialización de pesos y aplicando regularización (L2, Dropout) junto con early stopping en validación.

5. Si reduces a la mitad los datos de entrenamiento manteniendo fija la validación, ¿cómo cambia el efecto de regularizar?

Con menos ejemplos para ajustar la misma cantidad de parámetros, la red memoriza el conjunto de entrenamiento mucho más rápido y la brecha de sobreajuste se agranda. Por ello, la regularización se vuelve más crítica y suele requerir valores más altos de $\lambda$ o tasa de Dropout para frenar la memorización (siempre validando no cruzar hacia el subajuste).


