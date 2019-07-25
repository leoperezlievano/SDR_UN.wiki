# Actualizacion del Firmware

Antes de realizar la compilación cruzada se debe actualizar el firmware de la Onion Omega a la version mas actual ya que esta viene por lo general desactualizada.

Se puede actualizar de dos formas diferentes una puede ser mediante la coneccion wifi utilizando el propio navegador. Dicho proceso está en el siguiente link de la pagina oficial de la onion.

https://docs.onion.io/omega2-docs/first-time-setup.html

la otra opción es por consola directamente en la onion con ayuda de protocolo serial, donde se envia el archivo .bin a la onion por ssh y se instala. Para ver el proceso detallado se puede dirigir al siguiente link:

https://docs.onion.io/omega2-docs/updating-the-omega-using-console.html

# Compilación cruzada para el omega 

La compilación cruzada solo significa compilar un ejecutable destinado a una plataforma que es diferente de aquella en la que se realiza la compilación. En este caso, utilizará la computadora, que probablemente se ejecuta en el conjunto de instrucciones x86, para compilar un archivo ejecutable para Omega.

https://docs.onion.io/omega2-docs/cross-compiling.html