# Modificaciones Openocd para el smt32f722

Resulta que para el smt32f722 los archivos fuente del openocd no tienen agregada dicha referencia por lo cual se requiere hacer las siguientes modificaciones:

Primero se debe ir a la dirección descrita continuación.

> cd source/build_dir/target-mipsel_24kc_musl/openocd-0.10.0 Luego allí buscamos el archivo del stm32f2x ejecutado en c.

Alli buscar lo siguiete

> find . -iname stm32f2x.c

debe aparecer en la siguiente dirección

> ./src/flash/nor/stm32f2x.c

luego editamos el el archivo  stm32f2x.c 

$ gedit ./src/flash/nor/stm32f2x.c

Allí se modifica el archivo de acuerdo  como dice en gnu-mcu-eclipse/openocd#10

Añadir en el primer case lo siguiente:

```
   case 0x452:	/* F72x/73x */
      max_flash_size_in_kb = 512;
      max_sector_size_in_kb = 128;
      flash_size_reg = 0x1FF0F442;
      stm32x_info->has_extra_options = true;
      stm32x_info->has_boot_addr = true;
      break;

```

En el segundo case agregar lo siguiente

```
   case 0x452:
      device_str = "STM32F7[2|3]x";
         switch (rev_id) {
            case 0x1000:
               rev_str = "A";
               break;
         }
         break;
```

Guardar el archivo y dirigirse a /source y hacer make.

> make 

Los siguientes pasos es por si se saltaron lo anterior e instalaron todos los archivos en la onion anteriormente

En la onion ejecutar
En caso de tener otro openocd.ipk se remueve con el siguiente comando.
> root@Omega-xxxx:~# rm openocd_v0.10.0-1_mipsel_24kc.ipk

Si ya se había instalado con anterioridad se debe borrar la instalación en caso de no saber comandos en opkg puede buscarlos de la siguiente manera.

> root@Omega-xxxx:~# opkg --help

Para remover cualquier instalación solo basta con ejecutar el siguiente código.

> root@Omega-xxxx:~# opkg remove openocd

Luego volver a instalar el openocd

> root@Omega-xxxx:~# opkg install openocd_v0.10.0-1_mipsel_24kc.ipk 

# Herramientas para programación STM32F722

Con el Openocd instalado y configurado, se debe crear el archivo binario con el cual se debe programar el microcontrolador STM32F446, es así como debemos instalar una cadena de herramientas con los siguientes comandos:

> sudo apt-get install build-essential 
> sudo apt-get install git binutils-arm-none-eabi
> sudo apt-get install gcc-arm-none-eabi
> sudo apt-get install libnewlib-arm-none-eabi





