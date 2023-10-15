# Hacer el bucle paralelizable

El problema esta en que el bucle no es paralelizable, porque se necesita del valor de xi de la iteración i para calcular la iteración i+1
La forma que hemos visto de que esto no suceda es calcular la primera suma fuera del bucle, lo que fuerza a que xi se calcule en la primera 
linea del bucle, al hacer esto, ya no existe dependencia entre iteraciones. El **tiempo de ejecución** con un **N = 200000** es de

![Captura de pantalla de 2023-10-15 12-59-47](https://github.com/AgustinESI/documentacion/assets/76493138/e5eddc03-b876-4475-97f9-2b6f5d941755)
