# Programa: RN_BP

RN_BP permite la construcción y uso de una Red Neuronal Artificial con algoritmo de aprendizaje: Retropropagacion del Error. El algoritmo utiliza la regla delta generalizada con la adición de término de momentum.

## Modo de uso

`RN_BP [opciones] [modo] [argumentos-modo]`

### Opciones Disponibles: 

     --help (-h)      		Muestra un mensaje de ayuda con instrucciones similares a estas.

     --version        		Versión del programa y datos de autores. 

     --debug=[y/n]     		Indica si se desean mostrar los mensajes de 
                      		errores (y = 'si', n = 'no') Default: 'y' 

     --mensajes=[y/n] 	        Indica si se desea que el programa imprima 
                      		mensajes por pantalla con reportes de estado. 
                      		(y = 'si', n = 'no') Default: 'y' 

### Modos de Ejecución: 

           0          		Modo de interrogatorio. 
           1          		Modo de entrenamiento e interrogatorio. 

## Argumentos Válidos 

### Modo interrogatorio 

Si desea la ejecución en modo interrogatorio, se deben especificar los siguientes 4 parámetros obligatorios: 

**1.- Ruta al directorio con el archivo de patrones de entrada** 

           Ruta relativa o absoluta al directorio que contiene 
           el archivo con los patrones de entrada a usar en 
           el interrogatorio. La ruta debe obligatoriamente 
           finalizar con el caracter delimitador de ruta 
           respectivo del sistema (Linux: '/') 

**2.- Nombre del archivo con los patrones de entrada** 

           Nombre del archivo sin sufijo de tipo con los 
           patrones de entrada a usar en el interrogatorio. 
           Se asume que el archivo se encuentra en el 
           directorio especificado en el argumento 
           anterior, es de tipo '.dat' y que cumple con 
           el formato requerido.

**3.- Ruta al directorio con el archivo  de arquitectura de red** 

           Ruta relativa o absoluta al directorio que contiene 
           el archivo con la arquitectura de la red que será
           interrogada. La ruta debe obligatoriamente 
           finalizar con el caracter delimitador de ruta 
           respectivo del sistema (Linux: '/') 

**4.- Nombre del archivo con la arquitectura de red** 

           Nombre del archivo sin sufijo de tipo con los 
           parámetros de la arquitectura de red que 
           se utilizara en el interrogatorio. Se asume que 
           el archivo se encuentra en el directorio 
           especificado en el argumento anterior, es de 
           tipo '.red' y que cumple con el formato requerido. 

Se puede también especificar el siguiente parámetro opcional: 

**5.- Ruta al directorio en donde se guardaran los reportes resultantes** 

           Ruta relativa o absoluta al directorio en donde se guardaran 
           los reportes del interrogatorio. La ruta debe 
           obligatoriamente finalizar con el caracter delimitador 
           de ruta respectivo del sistema (Linux: '/') 
           Default: Directorio actual (Linux: './') 

### Modo entrenamiento e interrogatorio 

Si se desea la ejecución en modo entrenamiento e interrogatorio, se deben especificar los siguientes 11 parámetros de forma obligatoria: 

**1.- Cantidad de neuronas en la capa oculta 1** 

           Valor entero de la cantidad exacta de neuronas 
           en la capa oculta 1 (Min: 1, Max: 129) 

**2.- Cantidad de neuronas en la capa oculta 2**

           Valor entero de la cantidad exacta de neuronas 
           en la capa oculta 2 (Min: 0, Max: 129) 

**3.- Constante de aprendizaje**

           Valor real de la constante de 
           aprendizaje (Min: 0.0, Max: 1.0) 

**4.- Razón de momentum**

           Valor real de la razón de 
           momentum (Min: 0.0, Max: 1.0) 

**5.- Máxima cantidad de iteraciones**

           Valor entero positivo de la cantidad máxima de 
           iteraciones por cada sesión de entrenamiento 

**6.- Función de activación a utilizar por las neuronas en las capas ocultas** 

           Valor entero que indica el tipo de función de activación 
           a utilizar por cada neurona de las capas ocultas. Las 
           opciones disponibles son las siguientes: 

           1       -->   Función Sigmoide 

           2       -->   Función Tangente Hiperbólica 

**7.- Función de activación a utilizar por las neuronas en la capa de salida** 

           Valor entero que indica el tipo de función de activación 
           a utilizar por cada neurona de la capa de salida. Las 
           opciones disponibles son las siguientes: 

           1       -->   Las misma función que las neuronas ocultas 

           2       -->   Función Lineal 

**8.- Cantidad de repeticiones de entrenamiento e interrogatorio** 

           Valor entero no negativo que determina la cantidad de sesiones 
           de entrenamiento a la que será sometida la red con los 
           parámetros especificados. En caso de especificar el valor 0, 
           se procederá a realizar solamente el entrenamiento con los 
           patrones proporcionados 
 
**9.- Ruta al directorio con el archivo de patrones de entrada** 

           Ruta relativa o absoluta al directorio que contiene 
           el archivo con los patrones de entrada a usar en 
           el entrenamiento e interrogatorio. La ruta debe 
           obligatoriamente finalizar con el caracter delimitador 
           de ruta respectivo del sistema (Linux: '/') 

**0.- Nombre del archivo con los patrones de entrada** 

           Nombre del archivo sin sufijo de tipo con los 
           patrones de entrada a usar en el entrenamiento e 
           interrogatorio. Se asume que el archivo se encuentra 
           en el directorio especificado en el argumento 
           anterior, es de tipo '.dat' y que cumple con 
           el formato requerido.

**11.- Tipo del esquema de ejecución del programa** 

           Indica el esquema de ejecución bajo el cual se 
           ejecutara el programa. El interés es permitir que 
           el programa pueda ejecutarse bajo diversos paradigmas, 
           en especial el paralelo. Las opciones disponibles 
           son las siguientes: 

           0       -->   	El programa se ejecutara sin considerar 
                         	algún esquema de ejecución. Con esta 
                         	opción, se asume que el programa se 
                         	ejecutara de manera independiente, por 
                         	lo que procederá a generar reportes 
                         	con estadísticas 

           1       -->   	Esquema de ejecución secuencial. Con esta 
                        	opción, el programa no generará reporte alguno, 
                        	tan solo se limitará a reportar la medida de 
                        	error calculada en un archivo para luego 
                         	ser procesada por un proceso de interés. 

           2       -->   	Esquema de ejecución con fork utilizando 
                        	memoria compartida. Con esta opción, el 
                         	programa no generará reporte alguno, tan 
                        	solo se limitará a escribir en una 
                         	posición de la memoria compartida la 
                        	medida de error calculada 

           3       --> 	        Esquema de ejecución con mpi. Con esta opción ,
                        	el programa no generará reporte alguno, tan 
                         	solo se limitará a comunicar por medio de un 
                         	mensaje la medida de error calculada. El 
                         	mensaje se envía al proceso padre del cual 
                         	este programa se asume instanciado. 

En caso de solicitar el esquema de ejecución 2, se deberán especificar adicionalmente los siguientes 2 parámetros de forma obligatoria: 

**12.- Identificador del segmento de memoria compartida** 

           Valor entero positivo del identificador de la memoria 
           compartida en donde se escribirá el error calculado. 

**13.- Posición asignada en la memoria compartida**

           Valor entero positivo de la posición de la memoria 
           compartida en donde se escribirá el error calculado. 
           Se asume que no se requiere sincronizar el acceso a la 
           posición especificada. 

En caso de solicitar el esquema de ejecución 0 (Ningún esquema), se podrán especificar los siguientes parámetros opcionales: 

**12.- Ruta al directorio en donde se guardarán los reportes resultantes** 

           Ruta relativa o absoluta al directorio en donde se guardarán 
           los reportes de estadísticas generados. La ruta debe 
           obligatoriamente finalizar con el caracter delimitador 
           de ruta respectivo del sistema (Linux: '/') 
           Default: Directorio actual (Linux: './') 

**13.- Generar reportes luego de transcurrida una cierta cantidad de iteraciones de entrenamiento** 

           Valor entero no negativo que le indica al programa cada 
           cuantas iteraciones de entrenamiento se desea un reporte 
           de datos. En caso de especificar 0,o si se proporciona 
           la opción 'mensajes=n' al programa, no se imprimirá ningún 
           reporte. Default: 0 