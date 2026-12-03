k-nn en adelante(clase 10 para la siguiente prueba)

# Red neuronal
Una red neuronal es una composición de funciones, en bse a los resultados usamos una función de costo y pérdida que siempre las queremos minimizar.

# Composición de funciones
Componer dos funciones. 

# Función Relu
La función ReLU (Rectified Linear Unit o unidad lineal rectificada) es una función de activación que deja pasar sin cambios los valores positivos y convierte en 0 cualquier valor negativo, mediante la fórmula \(f(x) = \max(0, x)\).

## Cómo reducir el sobreajuste
- Regularización L1 o L2: Añadir una penalización a los pesos para limitar la complejidad del modelo.
- Dropout: Enmascarar al azar activaciones durante el entrenamiento para reducir la dependencia de unas pocas neuronas.
- Earky stopping: Detener el entrenamiento cuando la validación deja de mejorar y recuperar los mejores pesos observados. 

[Notebook utilizado en la clase](https://colab.research.google.com/github/andres-merino/AprendizajeAutomaticoInicial-05-N0105/blob/main/2-Notebooks/15-Entrenamiento-Redes.ipynb#scrollTo=67db8b6a)