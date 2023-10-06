# Tarea 4:

Después de abrir el snaphsot generado en el devcloud se procede a hacer la comprobación entre el nuestro ordenador y el devcloud:

Como se puede comprobar en las imagenes de la parte inferior, la diferencia aparentemente es ínfima, en nuestro nuestro ordenador, el tiempo de CPU ha sido de 0,1 al igual que en el devcloud.

La mayor parte del tiempo (al no haber diferencia en tiempo y solo tener 2 decimales) se puede concluir que la mayor parte del tiempo se emplea en resolver los 3 bucles anidados.

No hay ninguna ganancia en la vectorización.

Local:
  ![4.1](https://github.com/ASIGNATURA-ARCO-UCLM/lab1-rep-sanchez-gutierrez/blob/master/results/images/4.1.png?raw=true)

Devcloud:
  ![4.2](https://github.com/ASIGNATURA-ARCO-UCLM/lab1-rep-sanchez-gutierrez/blob/master/results/images/4.2.png?raw=true)

En la tarea 5 hemos mirado las caraterísticas de nuestro ordenador y el devcloud, que serían estas

Información del ordenador local.

```
CPU Name		Intel(R) Core(TM) I7-10750H CPU @ 2.6GHz
Frequency		2.6Ghz
Logical CPU Count	12
Operating System	Linux
Computer Name		agustin-sanchez-GL65-Leopard-10SDK
```

Información del devcloud:

```
CPU Name		11th Gen Intel(R) Core(TM) I9-11900K @ 3.3GHz
Frequency		3.3Ghz
Logical CPU Count	16
Operating System	Linux
Computer Name		s019-n004

Ambos tienen muy buenas características, pero las del devcloud son mejores, el problema esta en que ambos son perfectamente capaces de correr
un código tan sencillo, nuestra primera idea sería ver, en que momento empieza a ser notable la diferencia de características ¿cuándo se 
empieza a necesitar un ordenador de gama mucho mas alta para correr el código?

para eso decidimos ir aumentando el orden de matmul.cpp para ver como evolucionaba el valor de Elapsed seconds y descubrimos que el tiempo de
esta crecía exponencialmente, dando estos valores en nuestro ordenador

![Captura de pantalla de 2023-10-06 17-22-57](https://github.com/AgustinESI/documentacion/assets/76493138/a00e5fa1-9d6d-4b38-91a3-339f89ce30d7)



