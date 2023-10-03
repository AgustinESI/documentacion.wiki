# Tarea 3:

Pasos:

1. En primer lugar, debemos de descargarnos e instalar el devcloud de la pagina de intel

![Captura de pantalla de 2023-10-03 21-18-11](https://github.com/AgustinESI/documentacion/assets/76493138/c58da9ff-1f5a-4469-8de0-8992d6195d8f)

2. Después debemos de conectarnos al servidor de devcloud


   ```
   ssh devcloud
   ```
3. Para realizar las mismas pruebas que en la Tarea 2, debemos subir el fichero al servidor en cuestión

   ```cmake
   scp matmul.cpp devcloud:
   ```
4. Ejecutamos el primer comando sin optimizar:

   ```
   g++ -g -fopenmp -o matmulSinM.out matmul.cpp
   ```
   Con 
   ```
   ./matmulSinM.out 
   ```
   podemos ver la información:
   ![Captura de pantalla de 2023-10-03 21-09-38](https://github.com/AgustinESI/documentacion/assets/76493138/88356311-f39c-4f43-9eee-df4b541053c6)

  
5. Como hemos comprobado en la tarea anterior este compilador no era el más óptimo, ejecutamos con el comando optimizado:
   ```
   icpx -fopenmp -g -O2 -std=c++20 -o matmul-optimized.out
   ```
   Con 
   ```
   ./matmul-optimized.out 
   ```
   podemos ver la información:
   ![Captura de pantalla de 2023-10-03 20-10-23](https://github.com/AgustinESI/documentacion/assets/76493138/661d773c-8f4e-4cf4-9b1f-794a167bcdff)

