# Tarea 3:

Pasos:

1. En primer lugar debemos conectarnos al servidor de devcloud

   ```
   ssh devcloud
   ```
2. Para realizar las mismas pruebas que en la Tarea 2, debemos subir el fichero al servidor en cuestión

   ```cmake
   scp matmul.cpp devcloud:
   ```
3. Ejecutamos el primer comando sin optimizar:

   ```
   g++ -g -fopenmp -o matmul matmul.cpp

   ```
4. Como hemos comprobado en la tarea anterior este compilador no era el más óptimo, ejecutamos con el comando optimizado:
   ```
   icpx -fopenmp -g -O2 -std=c++20 -o matmul-optimized.out
   ```
5. asd
6. asd
7.
