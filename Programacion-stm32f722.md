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













