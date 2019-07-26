## Actualizacion del Firmware

Antes de realizar la compilación cruzada se debe actualizar el firmware de la Onion Omega a la version mas actual ya que esta viene por lo general desactualizada.

Se puede actualizar de dos formas diferentes una puede ser mediante la coneccion wifi utilizando el propio navegador. Dicho proceso está en el siguiente link de la pagina oficial de la onion.

https://docs.onion.io/omega2-docs/first-time-setup.html

La otra opción es directamente por consola en la Omega con ayuda de protocolo serial, donde se envia el archivo .bin a la onion por ssh y se instala. Para ver el proceso detallado se puede dirigir al siguiente link:

https://docs.onion.io/omega2-docs/updating-the-omega-using-console.html

## Compilación cruzada para Onion Omega2/Omega2+

La compilación cruzada solo significa compilar un ejecutable destinado a una plataforma que es diferente de aquella en la que se realiza la compilación. En este caso, utilizará la computadora, que probablemente se ejecuta en el conjunto de instrucciones x86, para compilar un archivo ejecutable para Onion Omega2/Omega2+.

Para programar el micro STM32F722 y la FPGA Spartan 6 es necesario contar con la cadena de herramientas para usar el protocolo JTAG, en este caso se utilizo el programa openocd y xc3sprog incluido dentro mismo openocd.

Por lo tanto lo primero es descargar dichas herramientas e instalarlas las cuales se pueden hacer con las siguientes instrucciones.

```sudo apt-get install -y git wget subversion build-essential libncurses5-dev zlib1g-dev gawk flex quilt git-core unzip libssl-dev python-dev python-pip libxml-parser-perl```

Una vez se tenga instalado lo anterior se procede a instalar el Openocd, para esto debemos descargar el siguiente repositorio:

```git clone https://github.com/OnionIoT/source.git```

Luego nos ubicamos en la carpeta source 

```cd source```

Ahora se debe realizar una actualización de los feeds, que se hace con el comando:

```scripts/feeds update -a```

Luego de esto, instalamos la herramienta openocd para que se encuentre disponible dentro de la configuración del kernel.

```scripts/feeds install openocd```

En ocasiones se tienen inconvenientes con el repositorio por defecto del Openocd, por tal razón se debe modificar el archivo Makefile presente en la carpeta feeds con el siguiente comando:

```gedit feeds/packages/utils/openocd/Makefile```

Basta con cambiar la dirección url que viene por defecto por la siguiente:

```PKG_SOURCE_URL:=http://repo.or.cz/r/openocd.git```

Una vez aquí se con construye el menuconfig con:

```make menuconfig```

![openocd_1.png](https://github.com/leoperezlievano/SDR_UN/blob/master/Imagenes%20GITHUB/openocd_1.png)

Donde en el menu desplegable que aparece se deben agregar lo siguiente:

* Para Target System, seleccionar MediaTek Ralink MIPS
* Para Subtarget, seleccionar MT7688 based boards
* Para Target Profile, seleccionar Multiple Devices
* Un nuevo ítem aparecerá sobre el menú principal, Target Devices
* Para Target Devices, seleccionar Onion Omega2 and Onion Omega2+

También no olvidar en Utilities agregar o seleccionar openocd 

NOTA: Antes de seguir para el STM32F722 y la FPGA se deben agregar y modificar ciertas herramientas y archivos en el OPENOCD lo cual se encuentra en los siguientes links; se recomienda hacer esto antes de proseguir.

[Programación STM32F722 desde Onion-Omega2](https://github.com/leoperezlievano/SDR_UN/wiki/Programacion-stm32f722)

[Configuración FPGA X9 desde Onion-Omega2](https://github.com/leoperezlievano/SDR_UN/wiki/Configuraci%C3%B3n-FPGA)

Por último guarde y salve la configuración y haga make.

```make```

Si tiene un procesador que pueda manejar varios hilos, puede usar el siguiente comando:

```make -j8```

Donde el 8 define el numero de compilaciones que se ejecutan simultáneamente esto puede tardar entre 30 minutos y más.

Para mayor información dirigirse a https://docs.onion.io/omega2-docs/cross-compiling.html

##  Envío de los archivos openocd a la onion para instalarlos.

Una vez modificador para STM32F722 Y FPGA se debe realizar lo siguiente en la onion.

Dado que el sistema embebido Onion-Omega2 utiliza OpenWrt, es posible enviar los programas en archivos .ipk para su instalación con ayuda del comando "opkg". dicho esto, se procede a enviar el archivo .ipk del openocd, para ello lo ubicamos con el comando:

```find -iname *.ipk | grep openocd```

Nos debemos conectar al wifi del sistema embebido Onion omega2 y a continuación se envia el archivo al embebido con ayuda del comando scp:

```scp openocd_v0.9.0-1_mipsel_24kc.ipk root@192.168.3.1:```

La contraseña por defecto del omega2+ es: onioneer, el archivo quedará guardado en la carpeta /root del Onion-Omega2.

Una vez enviado el archivo, nos conectamos por medio de "ssh" al Omega2 con el comando:

```ssh root@192.168.3.1```

A continuación nos situamos en la carpeta root

```cd /root```

Y continuamos con la instalación de la herramienta OpenOCD en la Onion Omega con el comando:

```opkg install openocd_v0.9.0-1_mipsel_24kc.ipk```
 
Lo más probable es que al momento de instalar el openocd, hagan falta librerías las cuales también se deben enviar a a la Onion para su posterior instalación, estas librerías son:

* libusb-1.0
* libusb-compat
* libftdi1
* hidapi

Dichas librerías deben buscarse dentro de la carpeta clonada del repositorio de OnionIoT, con el siguiente comando

```find -iname *.ipk | grep <librería>```

A medida que cada una de las librerías es identificada, se envían a la Onion usando scp.

```scp <archivo> root@192.168.3.1:```

Una vez, se hayan encontrado y enviado las librerías requeridas, nos conectamos por medio de ssh con la Onion

```ssh root@192.168.3.1```

Y procedemos con la instalación de cada una ellas que por defecto debe estar en la carpeta root

```opkg install <librería>```

Una vez realizada la instalación, se deben configurar varios archivos, con el fin de adaptarlos a nuestro caso particular. Conectarse al embebido Onion-Omega2 por ssh

```ssh root@912.168.3.1```

Ingresar la contraseña que por defecto es "onioneer".

El protocolo de comunicación entre la ONION y el MCU es JTAG.

Una interfaz JTAG es una interfaz especial de cuatro o cinco pines agregadas a un chip, diseñada de tal manera que varios chips en una tarjeta puedan tener sus líneas JTAG conectadas, Los pines del conector son

* TDI (Entrada de Datos de Testeo)
* TDO (Salida de Datos de Testeo)
* TCK (Reloj de Testeo)
* TMS (Selector de Modo de Testeo)
* TRST (Reset de Testeo) es opcional.
A continuación creamos el archivo de configuración de pines para que la Onion pueda usar el JTAG.

```
cd /usr/share/openocd/scripts/interface
cp sysfsgpio-raspberrypi.cfg sysfsgpio-onion.cfg
```

Ahora se debe modificar el archivo asignado los pines adecuados según el esquemático de la tarjeta para "tck tms tdi tdo" y adicionalmente para "trst"

> vi sysfsgpio-onion.cfg

Para nuestro caso, tms -> 11, tdi -> 2, tck -> 3, tdo -> 17 y trst -> 16.

# Herramientas para programación STM32F7

Con el Openocd instalado y configurado, se debe crear el archivo binario con el cual se debe programar el microcontrolador STM32F446, es así como debemos instalar una cadena de herramientas con los siguientes comandos:

```
sudo apt-get install build-essential 
sudo apt-get install git binutils-arm-none-eabi
sudo apt-get install gcc-arm-none-eabi
sudo apt-get install libnewlib-arm-none-eabi
```

Una vez se tengan dichas herramientas tenemos que descargar el repositorio de ChibiOS

```https://github.com/ChibiOS/ChibiOS.git```

En donde en demos podemos encontrar ejemplos de blink para programar en c el MCU. En nuestro repositorio se encuentran dichos ejemplos [aquí](https://github.com/leoperezlievano/SDR_UN/tree/master/SW/STM32F7_Blink).

Cuado se hayan configurado correctamente lo pines de salida del microcrontrolador, se procede a generar el archivo binario:

```
make
```

Una vez terminada la compilación, dentro de la carpeta bin/ se tendrá el archivo binario necesario para programar el STM32F446 tanto en formato .hex como en formato .elf Se recomienda usar el archivo con formato *.elf

Ahora, se debe enviar el archivo al sistema embebido Onion-Omega2 con ayuda del comando scp

```
scp ch.elf root@192.168.3.1:
```

NOTA: Se recomienda, en el proceso de prototipado, primero probar el uncionamiento del microcontrolador haciedo uso de los relojes internos. Esto se configura en el archivo [mcuconf.h](https://github.com/leoperezlievano/SDR_UN/blob/master/SW/STM32F7_Blink/src/cfg/mcuconf.h), para mayot detalle revisar las notas de aplicación del fabrcante en su sección de reloj.

## Instalar los archivos del xc3sprog.cpp

Despues de hacer los cambios descritos en https://github.com/leoperezlievano/SDR_UN/wiki/Configuraci%C3%B3n-Xc3sprog-para-programaci%C3%B3n-FPGA se procede a realizar make:

> make

Con esto, debería generar el archivo ./xc3sprog_2019-06-27-1_mipsel_24kc.ipk

Se busca el archivo:

> find -iname *.ipk | grep xc3sprog

Se envía por scp a la onion.

> scp xc3sprog_2019-06-27-1_mipsel_24kc.ipk root@192.168.3.1:

Luego se entra a la onion por ssh:

> :~$ ssh root@192.168.3.1

Y se instala el paquete:

> root@Omega-xxxx:~# opkg install xc3sprog_2019-06-27-1_mipsel_24kc.ipk

## Archivos para configurar STM32F7 y Spartan 6

Ubicar todos los archivos en https://github.com/leoperezlievano/SDR_UN/tree/master/SW/Omega_files/src en el directorio raíz de la Onion Omega 2. El archivo _ch.elf_ será cargado al STM32F722 y el archivo _system.bit_ a la FPGA Spartan 6, para cargarlos se ejecuta el script correspondiente:

> sh script_programa.sh


