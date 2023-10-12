# **Programa SIN SECUENCIAL**

En primer lugar, la tarea 1 nos pide la creación de un programa que encuentre el valor mayor y menor dentro de un vector. Tras 
calcular el tiempo que tarda en hacer el for de elegir el min y el max, nos da un resultado de **0.0012 segs**.
Las cantidades son **Vector de n = 200.000 y **no secuencial**.

# **Programa CON SECUENCIAL**

Ahora hemos hecho el programa secuencial, y la parte que hemos puesto secuencial es la del for de elegir min y max,
![Captura de pantalla de 2023-10-12 20-54-37](https://github.com/AgustinESI/documentacion/assets/76493138/b3648945-e451-41a6-81b0-08aa2d2743d2)

Tras calcular el tiempo que tarda, nos da un resultado de **0.00065**, lo cual significa, que en efecto, hacer secuencial el código
es util

# **Programa COMPLETO sin secuencial**

Al ejecutar el programa pero ahora medir el tiempo completo (lo cual abarca el for de llenar el vector y el de decidir min y max) 
nos da un tiempo de **0.0046**

# **Programa COMPLETO con secuencial**
La directiva parallel for, la cual nos ayuda a que dentro del bucle for, si se esta ejecutando una parte en paralela,
podamos dividirla en subprocesos 
![Captura de pantalla de 2023-10-12 21-13-49](https://github.com/AgustinESI/documentacion/assets/76493138/eb2e211b-56e9-4c1b-94c7-35ae3d9b45b7)

provoca un resultado desagradable esta vez, el tener que hacer primero el llenar, y después el elegir min max hace que tarde más que sin secuencializar, dando un tiempo de **0.026**, si los valores del código fuesen muchísimo más grandes seria útil, pero 
con estos molesta. 

# **Programa con parallel for schedule (static)**

Con esta directiva, hay dos tipos de variedades, dynamic y static. En este apartado, nos centraremos en la static. 
![Captura de pantalla de 2023-10-12 21-31-24](https://github.com/AgustinESI/documentacion/assets/76493138/708e70bb-fcad-455b-9cb6-9049011a702c)

aqui tarda **0.00068** lo cual es a efectos practicos, es lo mismo que en el apartado de Programa CON SECUENCIAL, lo cual tiene sentido. 


# **Programa con parallel for schedule (dynamic)**

Por último, la dinamica, 

![Captura de pantalla de 2023-10-12 21-32-14](https://github.com/AgustinESI/documentacion/assets/76493138/135e265b-2f9f-46dd-bbc3-53045c756dfe)

la cual da un tiempo de **0.0030**, el cual es mayor que la estática, eso era esperable, dado que la dinámica esta pensada para casos
en los que una tarea dure mucho más que el resto, una situación estilo que en lo que termine la grande, se hayan hecho 10 pequeñas,
cosa que aqui no pasa, lo que hace que tarde más. 

# **Conclusiones**
En conclusión, para nuestro código lo mejor es secuencializar solo la parte de min max o la de guardar los valores en el for (pero ambas no)
o simplemente no secuencializar, pero esto nos demuestra que cada elemento de la programación tiene su momento de ser utilizado, 
la secuencialidad es propia de códigos con algoritmos de altisima complegidad, a este nivel no es necesario.