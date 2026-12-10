## Fundamentos matemáticos: Hiperplano, Margen Máximo y Vectores de Soporte
Una Máquina de Soporte Vectorial (SVM) no busca cualquier frontera que separe las clases, sino la frontera óptima para generalizar a datos nuevos: aquella que maximiza el margen entre las clases.

1. Caso 1: Margen duro (datos linealmente separables)
Dado un conjunto de entrenamiento $\{(x_i, y_i)\}_{i=1}^{N}$ con $x_i \in \mathbb{R}^n$ y etiquetas $y_i \in \{-1, 1\}$, el modelo busca un hiperplano separador $w \cdot x + b = 0$ que cumpla:

$$w \cdot x_i + b \ge 1 \quad \text{si } y_i = 1 \quad \text{y} \quad w \cdot x_i + b \le -1 \quad \text{si } y_i = -1$$

Ambas desigualdades se resumen en una sola restricción compacta:

$$y_i(w \cdot x_i + b) \ge 1, \quad \forall i = 1, \dots, N$$

- Vectores de soporte: Son los puntos críticos más cercanos a la frontera, es decir, aquellos donde se cumple la igualdad exacta $y_i(w \cdot x_i + b) = 1$. Si mueves o eliminas cualquier otro punto que no sea vector de soporte, el hiperplano no cambia.
- Cálculo del margen ($m$): Suponiendo temporalmente que el hiperplano pasa por el origen ($b = 0$), la distancia $m$ desde un vector de soporte $x_i$ al hiperplano es la norma de su proyección sobre el vector normal $w$:
$$m = \|\operatorname{proy}_w(x_i)\| = \left\| \frac{x_i \cdot w}{\|w\|^2} w \right\| = \frac{1}{\|w\|}$$

## Preguntas de entrevista y investigación resueltas
1. Clasificación binaria con 100,000 características y solo 500 muestras: ¿por qué SVM es buena opción?
    - Control del sobreajuste en alta dimensión: Maximizar el margen actúa como una fuerte regularización geométrica, incluso cuando el número de características supera por mucho al de muestras ($n \gg N$).
    - Eficiencia computacional en el dual: La matriz de Gram tiene tamaño $N \times N$ ($500 \times 500$), no $100{,}000 \times 100{,}000$. Con un kernel lineal (o pocos vectores de soporte), resolver el problema depende sobre todo del número de muestras, que aquí es pequeño.
    - Solución global única: Al ser un problema de optimización cuadrática convexa, no queda atrapado en mínimos locales.

2. SVM con kernel RBF obtiene 100% de accuracy en entrenamiento y 60% en test: ¿qué ocurre y cómo se soluciona?
Es un caso clarísimo de sobreajuste (overfitting): el modelo memorizó los datos de entrenamiento creando islas diminutas alrededor de cada punto. Para corregirlo usando el conjunto de validación (nunca ajustando sobre test):

    - Reducir gamma ($\gamma$) para que la influencia de cada punto sea menos local y la frontera sea más suave.
    - Reducir C para aumentar la regularización y permitir un margen más amplio.
    - Probar un kernel menos complejo (por ejemplo, lineal o polinomial de grado bajo), revisar si hay variables irrelevantes o conseguir más datos.

3. ¿Cómo se utiliza SVM para regresión (SVR)?
En Support Vector Regression (SVR) el objetivo se invierte respecto a clasificación: en lugar de mantener los puntos fuera del margen, se busca ajustar una función plana ($w \cdot x + b$) con un tubo de tolerancia $\epsilon$-insensible alrededor de la curva que contenga la mayor cantidad de puntos posible.

- Los errores menores o iguales a $\epsilon$ ($\vert{}y_i - (w \cdot x_i + b)\vert{} \le \epsilon$) tienen costo cero y no afectan al modelo.
- Los puntos que caen en el borde o fuera del tubo se penalizan mediante variables de holgura ($\xi_i, \xi_i^*$) controladas por $C$, y son precisamente los vectores de soporte que determinan la regresión. Al igual que en clasificación, acepta kernels (lineal, polinomial, RBF) para regresión no lineal.
