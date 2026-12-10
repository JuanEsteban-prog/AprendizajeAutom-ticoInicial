# Arquitectura del Perceptrón multicapa, matemáticas matriciales y conteo de parámetros
Un perceptrón simple (lineal, sigmoide o softmax) solo construye fronteras planas del tipo $w^\top x + b = 0$, por lo que falla cuando los datos requieren curvas o regiones cerradas, como aproximar $y = x^2$ o separar puntos dentro y fuera de un anillo concéntrico. El Perceptrón Multicapa (MLP) resuelve esto apilando capas ocultas entre la capa de entrada y la capa de salida, donde cada neurona transforma sus entradas y pasa nuevas representaciones a la capa siguiente. 


## Flujo hacia adelante(foward pass) en forma matricial
Para una red con $2$ entradas, $4$ neuronas ocultas y $1$ salida ($2 \to 4 \to 1$), los cálculos se organizan con dos matrices de pesos y dos vectores de sesgo:
- Capa oculta ($W_1$ de tamaño $2 \times 4$, $b_1$ de tamaño $4 \times 1$): La fila $i$ de $W_1$ corresponde a la entrada $x_i$, y la columna $j$ agrupa todos los pesos que llegan a la neurona oculta $h_j$. Primero se combinan las entradas y luego se aplica la activación componente a componente:
    $$z_1 = W_1^\top x + b_1, \qquad h = \sigma(z_1) = \sigma(W_1^\top x + b_1)$$

- Capa de salida ($W_2$ de tamaño $4 \times 1$, sesgo escalar $b_2$): Toma el vector oculto $h = (h_1, h_2, h_3, h_4)^\top$ como entrada y aplica la activación de salida 

$\hat{y} = g(W_2^\top h + b_2) = g(v_1 h_1 + v_2 h_2 + v_3 h_3 + v_4 h_4 + b_2)$


## ¿Porqué son obligatorias las activaciones no lineales?
Si eliminas la activación no lineal $\sigma$ en la capa oculta ($h = W_1^\top x + b_1$ y $\hat{y} = W_2^\top h + b_2$), al sustituir una ecuación en la otra obtienes: 

$$\hat{y} = (W_1 W_2)^\top x + (W_2^\top b_1 + b_2)$$

Componer transformaciones afines siempre colapsa en otra transformación afín; por muchas capas que agregues, sin activaciones no lineales (ReLU, tanh) la red nunca aumenta su capacidad expresiva ni puede formar fronteras curvas o cerradas

## Fórmula para contar los parámetros entrenables
Una capa densa (fully connected) que recibe $n_{\text{entrada}}$ valores y tiene $n_{\text{salida}}$ neuronas aprende exactamente $n_{\text{entrada}} \cdot n_{\text{salida}}$ pesos más $n_{\text{salida}}$ sesgos:

$$\text{Parámetros de la capa} = (n_{\text{entrada}} + 1) \cdot n_{\text{salida}}$$

### Ejemplo
¿Cuántos parámetros aprende una red $6 \to 12 \to 6 \to 3$?
- Capa 1 ($6 \to 12$) = (6+1)(12)= 84
- Capa 2 ($12 \to 6$) = (12+1)(6)= 78
- Capa 3 ($6 \to 3$) = (6+1)(3)= 21
- **TOTAL:** 84+78+21=183 parámetros entrables. 

# Configuración por tarea, hiperparámetros
## Parámetros vs Hiperparámetros
Los parámetros son los pesos y sesgos que la red ajusta automáticamente durante el entrenamiento; los hiperparámetros son las decisiones previas que configuramos y comparamos usando el conjunto de validación:
- Capas ocultas: controlan la profundidad de la composición (ej. 1 frente a 2)
- Neuronas por capa: controlan el ancho y la capacidad del modelo (ej. 4 frente a 8)
- Activación oculta: define la transformación no lineal (ej. ReLU frente a tanh)
- Tasa de aprendizaje, tamaño del lote y épocas: regulan el tamaño del paso, los datos por actualización y los recorridos completos del entrenamiento.

## TensorFlow, Keras y patrones de código de los notebooks
TensorFlow se encarga del cálculo con tensores y la diferenciación automática (calcular gradientes sin derivar a mano), mientras que la API Keras permite declarar la arquitectura y entrenarla de forma declarativa: Sequential encadena capas, Dense crea una capa completamente conectada, compile configura optimizador/pérdida/métricas y fit ejecuta el bucle de actualizaciones.

# Protocolo: Train, validation, test sin fuga de datos
Al experimentar con arquitecturas de MLP se conserva la misma partición fija (por ejemplo, 60% entrenamiento, 20% validación y 20% prueba) y se cambia una sola decisión por experimento:
- Entrenamiento (fit): ajusta únicamente pesos y sesgos.
- Validación (validation_data): selecciona arquitectura, hiperparámetros y la época óptima.
- Prueba (evaluate): se consulta una sola vez al final para medir la generalización del modelo elegido.

## Preguntas de investigación de la clase
1. El loss de entrenamiento baja siempre, pero el de validación sube tras cierta época: ¿qué ocurre y cómo se soluciona?

    Ocurre sobreajuste (overfitting): la red empieza a memorizar particularidades y ruido del conjunto de entrenamiento en lugar de patrones generalizables. Se soluciona aplicando early stopping (guardar pesos en el mínimo de validación), reduciendo la capacidad de la red (menos neuronas o capas), añadiendo regularización ($L_2$ / weight decay o Dropout), ajustando la tasa de aprendizaje o consiguiendo más datos de entrenamiento.

2. ¿Elegir 2 capas ocultas de 100 neuronas o 4 capas ocultas de 50 neuronas (parámetros similares)?

    No basta con conocer sus tamaños para elegir. Ambas tienen un presupuesto de parámetros parecido, pero distinto sesgo inductivo: la red más profunda ($4 \times 50$) compone más transformaciones jerárquicas (útil en relaciones muy complejas, aunque puede ser más difícil de entrenar y sensible a gradientes o inicialización), mientras que la red más ancha ($2 \times 100$) suele converger de forma más estable en datos tabulares simples. Para decidir con rigor se diseña una comparación controlada: mantener fijos el mismo split train/val/test, escalado, semilla, optimizador y presupuesto de épocas, variar solo la arquitectura y elegir según la pérdida y métrica en validación, verificando estabilidad y tiempo de entrenamiento antes de tocar prueba. 


3. ¿Cómo afecta la cantidad de datos y cómo se estudia su efecto en validación?

    Un MLP tiene gran cantidad de parámetros entrenables: con pocos datos tiende a sobreajustar rápidamente, mientras que al aumentar los datos mejora su generalización y se cierra la brecha entre entrenamiento y validación. Su efecto se estudia construyendo curvas de aprendizaje, entrenando la misma arquitectura con fracciones crecientes del conjunto de entrenamiento (ej. 20%, 40%, 60%, 80%, 100%) y graficando la pérdida sobre un conjunto de validación fijo.

4. ¿Qué limitaciones tiene un MLP frente a redes convolucionales (CNN) o recurrentes (RNN) y qué otras arquitecturas existen?

    Un MLP recibe los datos como un vector plano donde cada entrada se conecta con todas las neuronas, lo que le hace perder la estructura espacial en imágenes (píxeles vecinos) y el orden temporal en secuencias (texto, series de tiempo); además, al no compartir pesos, el número de parámetros explota en imágenes grandes y no tiene invarianza a traslaciones. Por eso, para imágenes se usan CNN (comparten filtros locales), para secuencias RNN / LSTM / Transformers, y para datos tabulares de tamaño moderado suelen competir muy bien modelos basados en árboles combinados (Random Forest, XGBoost, LightGBM) o SVM con kernel RBF.


