# Tarea 1: Intel Advisor

## Preguntas
* Antes de comenzar a realizar ningún análisis es interesante conocer las características de tu arquitectura, para ello contesta a las   siguientes preguntas:

Para su resolución, usamos los comandos **<< sudo lshw | less >>** y **<< lscpu >>**

   - Indica tu modelo de procesador y de cuantos núcleos dispones:
  
      Procesador David Gutierrez:
   
          descripción: CPU

          producto: AMD Ryzen 5 3500U with Radeon Vega Mobile Gfx

          fabricante: Advanced Micro Devices [AMD]

          id físico: 17

          información del bus: cpu@0

          versión: AMD Ryzen 5 3500U with Radeon Vega Mobile Gfx

          serie: Unknown

          ranura: FP5

          tamaño: 1210MHz

          capacidad: 3700MHz

          anchura: 64 bits

          reloj: 100MHz




       Procesador Agustín Sánchez:

         
   - ¿Cuantos hilos pueden ser ejecutados por núcleo?
      
      Procesador David Gutierrez:

![Captura de pantalla de 2023-10-27 13-38-38](https://github.com/AgustinESI/documentacion/assets/76493138/fb3c7077-7acf-4b75-823d-e75399d2e242)

Seria **1 Socket** con **4 Nucleos** y cada nucleo **2 hilos**, por ende, **8 HILOS**
      

      Procesador Agustín Sánchez:


* A continuación procede a realizar anotaciones en todos los bucles que deberían ser paralelizados (al menos, indica tres Sites para analizar). Estas anotaciones permitirán al programa de análisis considerar que esos bucles serán paralelizados y hacer las estimaciones oportunas. Guarda el nuevo programa con las anotaciones con el sufijo "_annotated" (ten en cuenta que además de añadir las anotaciones tienes que incluir/modificar un nuevo archivo de cabecera).




* Indica el comando que usarías para compilar el programa con las anotaciones (Consejos: Mirar la opción -I y buscad la ruta del archivo advisor-annotate.h dentro del directorio intel/oneapi).