## Programa: NeuralEvolution

NeuralEvolution es un Algoritmo Genético optimizador de Redes Neuronales Artificiales entrenadas por el algoritmo de aprendizaje Retropropagación del Error.

Modo de uso: `NeuralEvolution [opciones] [argumentos] `
 
### OPCIONES DISPONIBLES: 

    --help (-h)      		Muestra un mensaje de ayuda con instrucciones similares a estas

    --version        	 	Versión del programa y datos de autores.

    --debug=[y/n]    	 	Indica si se desean mostrar los mensajes de
                                errores (y = 'si', n = 'no') Default: 'y'

    --mensaje	                Indica si se desea que el programa imprima
                      		mensajes por pantalla con reportes de		                               
                      		(y = 'si', n = 'no') Default: 'y'

### ARGUMENTOS VÁLIDOS 

Para iniciar la ejecución del programa NeuralEvolution, se deben especificar 11 parámetros obligatorios en el siguiente orden: 

**1.- Probabilidad de mutación** 

           Valor real dentro del intervalo [0, 1] que indica la 
           probabilidad de que un individuo sea sometido al 
           operador de mutación. 

**2.- Probabilidad de cruce**

           Valor real dentro del intervalo [0, 1] que indica la 
           probabilidad de que un par de individuos sean
           sometidos al operador de cruce. 

**3.- Dimensión de la población**

           Valor entero positivo par que especifica la cantidad de 
           individuos dentro de cada población del algoritmo genético. 

**4.- Cantidad máxima de generaciones** 

          Valor entero positivo que especifica la cantidad de 
	  generaciones que deben transcurrir para culminar la 				 
	  ejecución. 

**5.- Porcentaje del gap generacional** 

           Valor real dentro del intervalo [0, 1] que indica el 
           porcentaje de individuos que serán reemplazados en cada 
           generación por la descendencia. 

**6.- Cantidad de iteraciones base para el entrenamiento de una RNA** 

          Valor entero positivo que especifica la cantidad de 				 
	  iteraciones base que será utilizada para calcular luego la 		 
	  cantidad máxima de iteraciones en el entrenamiento de cada red. 

**7.- Potencia de diez para el factor multiplicativo** 

           Valor entero positivo potencia de diez que será utilizado 
           luego para calcular la cantidad máxima 
           de iteraciones en el entrenamiento de cada red. 

**8.- Cantidad de repeticiones de entrenamiento e interrogatorio** 

           Valor entero positivo que indica la cantidad de sesiones 
           de entrenamiento e interrogatorio a la que serán sometidas 
           cada una de las redes. 

**9.- Ruta al directorio con los patrones de entrada de las redes** 

           Ruta relativa o absoluta al directorio que contiene 
           el archivo con los patrones de entrada a usar en 
           el aprendizaje de cada red. La ruta debe obligatoriamente 
           finalizar con el caracter delimitador de ruta 
           respectivo del sistema (Linux: '/'). 

**10.- Nombre del archivo con los patrones de entrada** 

           Nombre del archivo sin sufijo de tipo con los 
           patrones de entrada a usar en el interrogatorio. 
           Se asume que el archivo se encuentra en el 
           directorio especificado en el argumento 
           anterior, es de tipo '.dat' y que cumple con 
           el formato requerido.

**11.- Tipo de esquema de ejecución** 

           Indica el esquema de ejecución bajo el cual se 
           ejecutará el programa. El interés es permitir que 
           el programa pueda ejecutarse bajo diversos paradigmas, 
           en especial el paralelo. Las opciones disponibles 
           son las siguientes: 

           1       -->   Esquema de ejecución completamente
                         secuencial 

           2       -->   Esquema de ejecución con fork utilizando 
                         memoria compartida. 

           3       -->   Esquema de ejecución con mpi 2. 

Adicionalmente, existen 3 parámetros opcionales que se pueden especificar en el siguiente orden: 

**12.-   Ruta al directorio en donde se almacenarán los reportes de resultados** 

          Ruta relativa o absoluta al directorio en donde se 
          guardarán los reportes de estadísticas generados. La ruta 			 
          debe obligatoriamente finalizar con el caracter
          delimitador de ruta respectivo del sistema (Linux: '/')
          Default: Directorio actual (Linux: './'). 

**13.-  Comando para la ejecución del programa de RNA de retropropagacion del error que se utilizará para el proceso de optimización**

           Programa de RNA a utilizar por el algoritmo genético 
           para evaluar el rendimiento de una arquitectura. 
           Default: RN_BP.

**14.- Generar reportes luego del transcurso de una cantidad definida de generaciones**

           Valor entero no negativo que le indica al programa cada 
           cuantas generaciones se desea generar un reporte 
           de datos. En caso de especificar 0, o si se proporciona 
           la opción 'mensajes=n' al programa, no se imprimirá ningún 
           reporte. Default: 0 