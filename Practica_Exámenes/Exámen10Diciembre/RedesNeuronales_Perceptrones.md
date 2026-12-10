## Componenetes de una neurona y las 4 funciones del modelo
En una red neuronal, las unidades se organizan en **capa de entrada**, **capas intermedias (ocultas)** y **capa de salida**. Para una neurona con $d$ entradas $x \in \mathbb{R}^d$, el modelo tiene exactamente $d + 1$ **parámetros entrenables** ($d$ pesos en el vector $w \in \mathbb{R}^d$ y $1$ sesgo escalar $b \in \mathbb{R}$) y se construye componiendo cuatro piezas matemáticas:

1. **Función de combinación ($a$ o $z$):** calcula la suma ponderada de las entradas más el sesgo (producto interno):

   $$z = a(x, w, b) = w^\top x + b = \sum_{j=1}^{d} w_j x_j + b$$

2. **Función de activación ($\sigma$):** transforma el resultado de la combinación para producir la respuesta de la neurona.

3. **Función de salida ($h$):** es la composición de activación y combinación:

   $$\hat{y} = h(x, w, b) = \sigma(a(x, w, b))$$

4. **Función de pérdida ($L$):** cuantifica qué tan lejos están las predicciones $\hat{y}$ de los valores reales $y$ sobre todo el dataset. Para regresión se usa el **Error Cuadrático Medio (MSE)**, ya que elevar al cuadrado evita que errores positivos y negativos se cancelen y penaliza más los errores grandes:

   $$L(y, \hat{y}) = \frac{1}{N} \sum_{i=1}^{N} \left(\hat{y}^{(i)} - y^{(i)}\right)^2$$

   ### El límite de la linealidad (composición de funciones afines)

Dentro de una neurona se suman entradas ponderadas, pero **entre capas se componen funciones**. Si conectas dos capas usando únicamente activación identidad ($f_1(x) = w_1x + b_1$ y $f_2(h) = w_2h + b_2$), el resultado colapsa de nuevo en una sola recta:

$$\hat{y} = f_2(f_1(x)) = w_2(w_1x + b_1) + b_2 = (w_2w_1)x + (w_2b_1 + b_2) = Ax + B$$

Por eso, aunque entrenes infinitamente una red solo con activaciones lineales sobre datos cuadráticos como $y = x^2$, el modelo nunca reproducirá la curvatura (el mejor ajuste posible sobre $x \in [-2, 2]$ es una recta horizontal $w \approx 0, b \approx 1.467$ con $\text{MSE} = 1.7092$). Para aprender relaciones no lineales es imprescindible incluir **capas ocultas con activaciones no lineales** (como `tanh` o `ReLU`), con las que una red pequeña (por ejemplo, arquitectura 1-6-1 con `tanh`) sí logra curvarse y aproximar $x^2$ casi sin error.

### 3. Entrenamiento: Descenso por Gradiente paso a paso

Aprender consiste en encontrar los parámetros $(w^*, b^*)$ que minimizan la función de pérdida $L$. Como el **vector gradiente** $+\nabla L$ apunta en la dirección de mayor crecimiento local de la pérdida, para reducir el error nos movemos en la dirección opuesta, $-\nabla L$ (máximo descenso local).

#### Derivadas parciales del MSE (regla de la cadena)

Con $\hat{y}^{(i)} = w^\top x^{(i)} + b$ y activación identidad ($\sigma'(z) = 1$), aplicamos la regla de la cadena:

$$\frac{\partial L}{\partial w} = \frac{2}{N} \sum_{i=1}^{N} \left(\hat{y}^{(i)} - y^{(i)}\right) x^{(i)} \quad \text{y} \quad \frac{\partial L}{\partial b} = \frac{2}{N} \sum_{i=1}^{N} \left(\hat{y}^{(i)} - y^{(i)}\right)$$

Con esas derivadas y una **tasa de aprendizaje** $\eta > 0$, se actualizan los parámetros iterativamente desde valores iniciales aleatorios:

$$w_{t+1} = w_t - \eta \frac{\partial L}{\partial w}, \quad b_{t+1} = b_t - \eta \frac{\partial L}{\partial b}$$



### 4. Hiperparámetros, experimentos del notebook y preguntas clave

Las diapositivas dedican cuatro experimentos prácticos que suelen convertirse en preguntas conceptuales o de interpretación de código:

* **Efecto de la tasa de aprendizaje ($\eta$):** controla el tamaño del paso.
  * Muy pequeña (ej. $\eta = 0.001$): aprendizaje **lento**; en 50 épocas apenas baja la pérdida.
  * Adecuada (ej. $\eta = 0.1$): convergencia **estable** y rápida hacia el mínimo.
  * Muy grande (ej. $\eta = 5.0$): el paso salta por encima del mínimo y el entrenamiento se vuelve inestable o **diverge** (la pérdida explota).

* **¿Para qué sirve el sesgo ($b$) y por qué el error no siempre llega a cero?**
  * Si fijas $b = 0$, obligas a la recta a pasar por el origen $(0, 0)$, por lo que jamás podrá ajustar bien datos desplazados como $y = 4x + 3 + \epsilon$.
  * Aun cuando el modelo acierta la relación real (ej. $y = 2x + \epsilon$ con ruido $\epsilon$), el MSE final no será exactamente cero porque existe ruido irreducible en los datos.

* **Efecto de los pesos iniciales (semillas distintas):** En regresión lineal con MSE, la superficie de pérdida es un **paraboloide convexo** (tiene un único mínimo global). Si pruebas distintas semillas (`0`, `42`, `123`) con pocas épocas (`100`), los resultados pueden diferir un poco porque empezaron en puntos diferentes; al subir a `1000` épocas, **todas** convergen al mismo mínimo global.

* **Época (*epoch*), lote (*batch*) y actualización (*update/step*):**
  * **Época:** un recorrido completo por todo el conjunto de entrenamiento.
  * **Lote (*batch*):** subconjunto de $B$ datos (*batch size*) usado para calcular un gradiente.
  * **Actualización:** un paso que modifica $w$ y $b$ con el gradiente de un lote.
  * **Regla numérica clave:** Con $N = 30$ datos y $50$ épocas, `batch_size = 30` hace $1$ paso por época ($50$ actualizaciones), `batch_size = 10` hace $3$ pasos por época ($150$ actualizaciones) y `batch_size = 1` hace $30$ pasos por época ($1500$ actualizaciones). **Misma cantidad de épocas no implica el mismo número de actualizaciones.**



## Preguntas de clase
1. ¿Qué limitaciones presenta un perceptrón simple y cómo se superan?
Solo puede aprender relaciones lineales (en regresión) o fronteras de decisión lineales (en clasificación); por ejemplo, como demostraron Minsky y Papert en 1969, un perceptrón simple no puede resolver problemas no linealmente separables como la compuerta lógica XOR, ni modelar curvas como $y = x^2$. Se supera apilando capas ocultas (Perceptrón Multicapa / MLP), usando funciones de activación no lineales (ReLU, tanh, sigmoide) y entrenando toda la red con retropropagación

2. ¿Una red neuronal puede aproximar cualquier tipo de funciones?
Sí, bajo condiciones estándar: el Teorema de Aproximación Universal establece que una red neuronal feedforward con al menos una capa oculta, un número finito (pero suficientemente grande) de neuronas y una función de activación no lineal (como sigmoide, tanh o ReLU) puede aproximar cualquier función continua definida sobre un conjunto compacto con el nivel de precisión que se desee. (En la práctica, el reto no es si existe la red, sino encontrar los pesos adecuados con suficientes datos y optimización).