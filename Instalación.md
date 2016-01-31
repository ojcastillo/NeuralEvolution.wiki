## Instalación

El procedimiento de instalación es bastante sencillo ya que sigue el método tradicional de los programa en plataformas Linux.  Se asume que se siguen estas instrucciones en un sistema Unix y que se realizan en una terminal dentro del directorio donde está el comprimido del sistema.

1. Acceder a la carpeta del sistema:

    `cd neuralevolution-1.0/`

3. Configurar la herramienta:

    `./configure`

4. Compilar los archivos:

    `make`

5. Instalar el programa (necesitará permisos de administrador):

    `sudo make install`

Asumiendo que se cuenta con una versión reciente de sistema Unix, todo debería salir bien. Para compilar con soporte para mpi, se debe proporcionar la opción '--with-mpi=si' cuando se configure la herramienta. El script de configuración intentará encontrar la ruta en donde se encuentran las librerías de mpi. Si no tiene éxito, entonces existe también la opción de definir la variable de entorno MPICC con el wrapper de compilación de mpi apropiado. 