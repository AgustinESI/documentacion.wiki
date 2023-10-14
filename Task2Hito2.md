# **sumavector COMPLETO normal**

Para tener una referencia de donde empezamos, cambie N por **200.000**, después puse las mediciones para que abarcasen ambos for (a antes
del segundo for y z después del segundo), el tiempo resultante fue bastante pequeño **0.0047 segs**

![Captura de pantalla de 2023-10-14 14-06-48](https://github.com/AgustinESI/documentacion/assets/76493138/d0924062-e176-4773-8b89-d24d9a62db78)

# **sumavector COMPLETO secuencial**
No lo pide, pero me gustaría ver como se mejora el tiempo haciendolo secuencial

![Captura de pantalla de 2023-10-14 14-13-11](https://github.com/AgustinESI/documentacion/assets/76493138/b44500d0-05f7-4150-a1e4-580ad67572d8)

como en el task 1, mejora superficialmente en tiempo, ahora tarda aproximadamente **0.0044**

# **sumavector COMPLETO parallel for**
Al usar **#pragma omp parallel for num_threads(8)** en ambos for y calcular su tiempo vemos que la paralelización de los datos
ralentiza el tiempo de ejecucion bastante, dando un tiempo de **0.031**

# **sumavector PARCIAL normal contra secuencial contra parallel for**
Si solamente medimos el tiempo que tarda en realizarse el for encargado del calculo del sumatorio vemos que la versión **sin ningún
tipo de añadido** tarda *0.000668 segs* en realizarse, la versión **secuencial** tarda **0.000666 segs** y la versión **parallel** tarda **0.001 segs**

![Captura de pantalla de 2023-10-14 15-08-39](https://github.com/AgustinESI/documentacion/assets/76493138/92f76fb9-3d85-4e3c-be8b-3d648f637af1)
![Captura de pantalla de 2023-10-14 15-08-52](https://github.com/AgustinESI/documentacion/assets/76493138/07546e94-af20-4b05-a610-7c08fe9e871e)
![Captura de pantalla de 2023-10-14 15-08-09](https://github.com/AgustinESI/documentacion/assets/76493138/f81d7ce4-d446-4ced-9119-291d59e673f1)

# **Sumavector PARCIAL parallel reduction**

La sintaxis es: 
"#pragma omp parallel for reduction" y establecemos la variable sum como variable compartida, con este cambio obtenemos un tiempo de 
**0.00063 segs** el cual es inferior a usar parallel for.

# **Sumavector COMPLETO parallel reduction**
Al utilizar parallel reduction con sum como variable compartida, este nos da un tiempo de **0.00402 segs**

![Captura de pantalla de 2023-10-14 15-41-57](https://github.com/AgustinESI/documentacion/assets/76493138/9f8566cb-d916-411b-8f0a-703fe59eb847)

![Captura de pantalla de 2023-10-14 15-42-57](https://github.com/AgustinESI/documentacion/assets/76493138/00a4a191-c6ab-437e-be5a-412dd07ed1e3)

quiero remarcar esta parte porque es la mejor opción que he encontrado, es la que menos tarda en general, incluso tarda menos que 
la secuencial

# **Sumavector PARCIAL con atomic**

Comprobaré a añadir la directiva cuya sintaxis es: "#pragma opm atomic", con la que actualizaremos la ubicacion de memoria de la siguiente 
linea. El tiempo obtenido en este caso es de **0.0064 segs**.

# **Conclusión**

en conclusión, parallel for no es util con este tipo de códigos tan sencillos, pero, si mezclas este con memoria compartida, puedes hacer
que sea la mejor opción
