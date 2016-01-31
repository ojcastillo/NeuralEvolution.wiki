# Archivos de Salida

## Programa: NeuralEvolution

Los reportes generados por el programa NeuralEvolution son los siguientes:

* **ultima_generacion.out**: Reporte con estadísticas generales e información detallada de la última generación alcanzada por el algoritmo. 
* **aptitudes.out**: Reporte con las aptitudes obtenidas por cada generación del algoritmo genético. 

## Programa: RN_BP

Los reportes generados por el programa RN_BP dependen del modo de ejecución seleccionado. Cada reporte tiene el nombre del archivo de patrones como prefijo. Luego del nombre, le sigue un caracter de guión bajo y un código que identifica el propósito del reporte. Los códigos relativos a cada modo de especifican a continuación , donde el asterisco (*) indica que en esa posición se debería encontrar un número entero, el cual será mayor que cero y menor o igual que la cantidad de repeticiones de sesiones

### Modo interrogatorio:

* _i.red: Estadísticas obtenidas durante la sesión de solo interrogatorio.

### Modo entrenamiento-interrogatorio:

* **_g.red**: Archivo con estadísticas globales de todas las sesiones de entrenamiento e interrogatorio. Este archivo es generados solo si cantidad de repeticiones de sesiones especificada es mayor que cero.

* **_a*.red**: Archivo con los datos de la arquitectura de una sesión particular de entrenamiento e interrogatorio. Este archivo es generado solo si cantidad de repeticiones de sesiones especificada es mayor que cero. Con este archivo, es posible establecer luego interrogatorios a la red con esta arquitectura.

* **_r*.red**: Archivo con estadísticas de una sesión particular de entrenamiento e interrogatorio. Este archivo es generados solo si cantidad de repeticiones de sesiones especificada es mayor que cero.

* **_e.red**: Archivo con estadísticas del proceso de entrenamiento solicitado.  Este archivo es generados solo si cantidad de repeticiones es igual a cero.

* **_ae.red**: Archivo con la arquitectura resultante del entrenamiento. Este archivo se crea solo cuando la cantidad de repeticiones es igual a cero. Con este archivo, es posible establecer luego interrogatorios a la red con esta arquitectura.