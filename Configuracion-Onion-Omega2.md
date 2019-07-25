# Actualizacion del Firmware

Antes de realizar la compilación cruzada se debe actualizar el firmware de la Onion Omega a la version mas actual ya que esta viene por lo general desactualizada.

Se puede actualizar de dos formas diferentes una puede ser mediante la coneccion wifi utilizando el propio navegador. Dicho proceso está en el siguiente link de la pagina oficial de la onion.

https://docs.onion.io/omega2-docs/first-time-setup.html

la otra opción es por consola directamente en la onion con ayuda de protocolo serial, donde se envia el archivo .bin a la onion por ssh y se instala. Para ver el proceso detallado se puede dirigir al siguiente link:

https://docs.onion.io/omega2-docs/updating-the-omega-using-console.html

# Compilación cruzada para el omega 

La compilación cruzada solo significa compilar un ejecutable destinado a una plataforma que es diferente de aquella en la que se realiza la compilación. En este caso, utilizará la computadora, que probablemente se ejecuta en el conjunto de instrucciones x86, para compilar un archivo ejecutable para Omega.

Para programar el micro STM32F722 y la FPGA spartan 6 es necesario contar con la cadena de herraminetas para usar el protocolo JTAG, en este caso se utilizo el programa OPENOCD y xc3sprog incluido dentro del openocd.

Por lo tanto lo primero es descargar dichas herramientas e instalarlas las cuales se pueden hacer con las siguientes instrucciones.

> sudo apt-get install -y git wget subversion build-essential libncurses5-dev zlib1g-dev gawk flex quilt git-core unzip libssl-dev python-dev python-pip libxml-parser-perl

Una ves se tenga instalado lo anterior se procede a instalar el Openocd, para esto debemos descargar el siguiente repositorio:

> git clone https://github.com/OnionIoT/source.git

Luego nos ubicamos en la carpeta source 

> cd source

Ahora se debe realizar una actualización de los feeds, que se hace con el comando:

> scripts/feeds update -a

Luego de esto, instalamos la herramienta openocd para que se encuentre disponible dentro de la configuración del kernel.

> scripts/feeds install openocd
En ocasiones se tienen inconvenientes con el repositorio por defecto del Openocd, por tal razón se debe modificar el archivo Makefile presente en la carpeta feeds con el siguiente comando:

> gedit feeds/packages/utils/openocd/Makefile
Basta con cambiar la dirección url que viene por defecto por la siguiente:

> PKG_SOURCE_URL:=http://repo.or.cz/r/openocd.git

Una ves aqui se con construye el menu config con 

> make menuconfig

Donde en el menu desplegable que aparece se deben agregar lo siguiente:

Para Target System, seleccionar MediaTek Ralink MIPS
Para Subtarget, seleccionar MT7688 based boards
Para Target Profile, seleccionar Multiple Devices
Un nuevo ítem aparecerá sobre el menú principal, Target Devices
Para Target Devices, seleccionar Onion Omega2 and Onion Omega2+

Tambien no olvidar en Utilities agregar o seleccionar openocd 

Por último guarde y salve la configuración y haga make.

> make

Si tiene un procesador que pueda manejar varios hilos, puede usar el siguiente comando:

> make -j8

Donde el 8 define el numero de compilaciones que se ejecutan simultáneamente esto puede tardar entre 30 minutos y más.

Para mayor información dirigirse a https://docs.onion.io/omega2-docs/cross-compiling.html


## Antes de seguir para el STM32F722 y la FPGA se deben agregar y modificar ciertas herramientas y archivos en el OPENOCD lo cual se encuentra en los siguientes links; se recomienda hacer esto antes de proseguir.

[Programación STM32F722 desde Onion-Omega2](https://github.com/leoperezlievano/SDR_UN/wiki/Programacion-stm32f722)

[Configuración FPGA X9 desde Onion-Omega2](https://github.com/leoperezlievano/SDR_UN/wiki/Configuraci%C3%B3n-FPGA)


#  Envío de los archivos openocd a la onion para instalarlos.

Una vez modificador para STM32F722 Y FPGA se debe realizar lo siguiente en la onion.







