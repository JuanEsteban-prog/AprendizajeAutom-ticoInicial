## Árboles de decisión
- Perceptron: Red neuronal con una neurona. 

Los árboles de decisión tienen un ajuste perfecto, lo que puede arruinar un árbol puede ser:
- Cuando los datos son contradictorios(datos degenerados: Con los mismos datos tenemos distintas salidas).

Un árbol que no tiene datos degenerados siempre va a generar un accurracy 1, lo que significa que está sobreajustado. Por lo que siempre puede tender a estar sobreajustado.

Puede funcionar cuando en prueba nos de resultados altos. 

## Clasificación perfecta
En todas las hojas del árbol solo tenemos una clase

[DecisionTreeClassifier Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeClassifier.html)