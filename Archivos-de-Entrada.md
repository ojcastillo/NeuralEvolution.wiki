# Archivos de Entrada

## Archivo con los patrones de entrada

Para la correcta ejecución de cualquiera de los dos programas, se requiere proporcionar el nombre del archivo con los patrones a utilizar por la red. Este archivo debe tener la extensión 'dat' y cumplir con el siguiente formato

    nro_rin nro_rout nro_pat
    datos_patron_1
    datos_patron_2
    .
    .
    .
    datos_patron_nro_pat

Donde `nro_rin` indica la cantidad de rasgos de entrada por patrón, `nro_rout` indica la cantidad de rasgos de salida por patrón y `nro_pat` la cantidad total de patrones. Cada patrón debe respetar el siguiente formato:

    rasgo_entrada_1 … rasgo_entrada_nro_rin   rasgo_salida_1 … rasgo_ nro_rout

Ejemplo (xor.dat):

    2 4 4
    0 0 0
    1 0 1
    0 1 1
    1 1 0

## Archivo de arquitectura

Para poder utilizar el modo interrogatorio del programa RN_BP, se requiere la especificación del nombre de un archivo con la arquitectura detallada de la red. El programa en modo entrenamiento-interrogatorio es capaz de generar archivos con el formato requerido (ver la información de los reportes con código _a*.red). El archivo debe tener la extensión '.red' y cumplir con el siguiente formato:

    constante_aprendizaje   razon_momentum
    nro_iteraciones_maxima
    tipo_funcion_neuronas_ocultas   tipo_funcion_neuronas_salida
    nro_capas   nro_neuronas_capa_1   [nro_neuronas_capa_2]
    pesos_neurona_1_capa_1
    pesos_neurona_2_capa_1
    …
    pesos_neurona_m_capa_n

El valor de `nro_neuronas_capa_2` solo debe especificarse si la red posee dos capas ocultas, en caso contrario debe omitirse.