# Hacer el bucle paralelizable

El problema esta en que el bucle no es paralelizable, porque se necesita del valor de xi de la iteración i para calcular la iteración i+1
La forma que hemos visto de que esto no suceda es calcular la primera suma fuera del bucle, lo que fuerza a que xi se calcule en la primera 
linea del bucle, al hacer esto, ya no existe dependencia entre iteraciones. El **tiempo de ejecución** con un **N = 200000** es de

![Captura de pantalla de 2023-10-15 12-59-47](https://github.com/AgustinESI/documentacion/assets/76493138/e5eddc03-b876-4475-97f9-2b6f5d941755)

# Paralelizar el bucle con PARALLEL FOR

Se utiliza parallel for con 8 hilos, además, para que funcione es necesario crear una sección crítica, esas dos variables son compartidas,
por lo que es importante que solo un hilo pueda acceder a esa parte y no varios a la vez

El uso de parallel for y encima sección critica agranda mucho el tiempo de ejecución, dicho tiempo es de:

![Captura de pantalla de 2023-10-15 13-37-34](https://github.com/AgustinESI/documentacion/assets/76493138/a497db37-a136-4012-8126-3ab4ea7793e2)


# Paralelizar con PARALLEL FOR REDUCTION

Utilizar memoria compartida en el task 2 nos dio los mejores tiempos por lo que me dio curiosidad probar si el resultado era bueno
una vez más, el unico cambio que se hizo fue sacar de la sección critica sum, xi no se puede sacar porque haría que el resutado no
se calculase bien.

El problema esta en que por mucho que hagamos compartida sum, xi va ha seguir necesitando acceso unico, por ende, va ha tardar casi lo 
mismo, dado que va ha tener que esperarse cada hilo en esa parte de la ejecución igualmente 

![Captura de pantalla de 2023-10-15 13-48-53](https://github.com/AgustinESI/documentacion/assets/76493138/49cadcb1-4b02-4dcb-9d4b-45e34ce4f179)

# Conclusión

Paralelizar en este código no es util, por varias razones, la primera, no es intuitivo, porque tienes que recolocar el código y 
sacar la primera iteración fuera, lo cual tienes que pensarlo y encima hace al código menos legible y segundo, después de hacer eso
encima hace que tarde hasta más en ejecutarse. Por estas razones no es útil.



