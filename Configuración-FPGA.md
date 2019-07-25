# Modificacion y Agrego del xc3sprog para la FPGA en el Openocd

La carpeta de xc3sprog se puede encontrar https://github.com/leoperezlievano/SDR_UN/tree/master/SW 
Luego pegarla en la siguiente dirección.

> cd source/package/feeds/package

Está lo que hace es descargar el repositorio git. Devolverse a source y ejecutar

> make manuconfig

allí en Utilities y adicionar xc3sprog y ejecutar el Make 

> make

![xc3sprog_openocd.png](https://github.com/leoperezlievano/SDR_UN/blob/master/Imagenes%20GITHUB/xc3sprog_openocd.png)

Al realizar el make se generara error los cuales se corregirán paso a paso, para visualizar los errores al hacer make se usa el comando. $ make V=s

Mostrará errores de librerias, para que estas no generen problemas se debe eliminar el llamamiento, los cuales están en los diferentes archivos de la siguiente dirección. Entramos a la siguiente ruta.

Y desde aquí empieza la diversión de borrar.

> cd /source/build_dir/target-mipsel_24kc_musl/xc3sprog-2019-06-27

luego editamos el archivo

> gedit CMakeLists.txt

Se elimina los siguientes lineas de CMakeLists.txt

```
option(USE_FTD2XX "Use FTDI libFTD2XX instead of free libftdi" ON)

find_package(libftdi)
include_directories(${LIBFTDI_INCLUDE_DIR})

if(USE_FTD2XX)
  find_package(libFTD2XX)
endif(USE_FTD2XX)

if(LIBFTD2XX_FOUND)
  include_directories(${LIBFTD2XX_INCLUDE_DIR})
  add_definitions( -DUSE_FTD2XX )
else(LIBFTD2XX_FOUND)
  set(LIBFTD2XX_LIBRARIES "")
endif(LIBFTD2XX_FOUND)
```

Luego en la parte donde están las adiciones de librerías 


```
add_library(xc3sproglib  STATIC sysfs.cpp ioftdi.cpp iofx2.cpp 
                        devicedb.cpp jtag.cpp jedecfile.cpp bitfile.cpp 
                        iomatrixcreator.cpp iomatrixvoice.cpp iowiringpi.cpp
			iobase.cpp  progalgxc95x.cpp utilities.cpp
			progalgxcf.cpp progalgxcfp.cpp progalgxc3s.cpp
			progalgavr.cpp progalgxc2c.cpp  mapfile_xc2c.cpp
			ioxpc.cpp progalgspiflash.cpp bitrev.cpp
                        cabledb.cpp pdioverjtag.cpp xmega_pdi_nvm.cpp
                        ${CONDITIONAL_FILES} devices.h cables.h)
```
Cambiarlo por:

```
add_library(xc3sproglib  STATIC sysfs.cpp iofx2.cpp 
                        devicedb.cpp jtag.cpp jedecfile.cpp bitfile.cpp 
			iobase.cpp  progalgxc95x.cpp utilities.cpp
			progalgxcf.cpp progalgxcfp.cpp progalgxc3s.cpp
			progalgavr.cpp progalgxc2c.cpp  mapfile_xc2c.cpp
			ioxpc.cpp progalgspiflash.cpp bitrev.cpp
                        cabledb.cpp pdioverjtag.cpp xmega_pdi_nvm.cpp
                        ${CONDITIONAL_FILES} devices.h cables.h)
```

Luego 
```
set(LIBS ${LIBS} wiringPiDev wiringPi)
```
Reemplazarlo por

```
set(LIBS ${LIBS})
```
ubicar las siguientes líneas
```
target_link_libraries(detectchain xc3sproglib ${LIBFTDI_LIBRARIES} ${LIBFTD2XX_LIBRARIES} ${CONDITIONAL_LIBS} ${LIBS} )

target_link_libraries(xc3sprog xc3sproglib ${LIBFTDI_LIBRARIES}  ${LIBFTD2XX_LIBRARIES} ${CONDITIONAL_LIBS}  ${LIBS} )

target_link_libraries(readdna xc3sproglib ${LIBFTDI_LIBRARIES}  ${LIBFTD2XX_LIBRARIES} ${CONDITIONAL_LIBS}  ${LIBS} )
```
y Reemplazar Las por 
```
add_executable(xc2c_warp xc2c_warp.cpp)
target_link_libraries(xc2c_warp xc3sproglib ${CONDITIONAL_LIBS})

add_executable(detectchain detectchain.cpp cables.h devices.h)
target_link_libraries(detectchain xc3sproglib ${CONDITIONAL_LIBS} ${LIBS} )

add_executable(xc3sprog xc3sprog.cpp javr.cpp srecfile.cpp progalgavr.cpp 
			devices.h)
target_link_libraries(xc3sprog xc3sproglib ${CONDITIONAL_LIBS}  ${LIBS} )

add_executable(readdna readdna.cpp devices.h)
target_link_libraries(readdna xc3sproglib ${CONDITIONAL_LIBS}  ${LIBS} )
```
Guardar e ir a /source  y hacer make V=s nuevamente

En 
> cd /source/build_dir/target-mipsel_24kc_musl/xc3sprog-2019-06-27 
abrir 
> gedit utilities.cpp

eliminar las siguientes lineas

>#include "ioftdi.h"


```
  else if(cable->cabletype == CABLE_FTDI)  
  {
      io->reset(new IOFtdi(use_ftd2xx));
      io->get()->setVerbose(verbose);
      res = io->get()->Init(cable, serial, use_freq);
  }

    case CABLE_FTDI: return "ftdi"; break;
```

```
  else if(cable->cabletype == CABLE_MATRIX_CREATOR)
  {
      io->reset(new IOMatrixCreator());
      io->get()->setVerbose(verbose);
      res = io->get()->Init(cable, serial, use_freq);
  }
  else if(cable->cabletype == CABLE_MATRIX_VOICE)
  {
      io->reset(new IOMatrixVoice());
      io->get()->setVerbose(verbose);
      res = io->get()->Init(cable, serial, use_freq);
  }
```
guardar y salir a hacer make en source

En 
> cd /source/build_dir/target-mipsel_24kc_musl/xc3sprog-2019-06-27 
abrir 
> gedit readdna.cpp 

eliminar 
> #include "ioftdi.h"

> gedit  detectchain.cpp 

eliminar 

> #include "ioftdi.h"

En
> gedit sysfs.cpp 

Buscar 

```
const int TDIPin = 22;
const int TMSPin = 4;
const int TCKPin = 17;
const int TDOPin = 27;
```
cambiar por 
```
const int TDIPin = 2;
const int TMSPin = 11;
const int TCKPin = 3;
const int TDOPin = 17;
```
> gedit xc3sprog.cpp 

eliminar 

> #include "ioftdi.h"

Volver a /Source y hacer MAKE V=s donde ya se deberia generar el ./xc3sprog_2019-06-27-1_mipsel_24kc.ipk

//////////////////////

find -iname *.ipk | grep xc3sprog