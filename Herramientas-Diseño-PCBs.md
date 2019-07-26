Aquí están las herramientas

[PDF del esquemático completo de la tarjeta.](https://github.com/leoperezlievano/SDR_UN/blob/master/HW/shield_SDR_UN/shield_SDR_UN.pdf)

# 1. KiCAD

Kicad es una herramienta libre que facilita el diseño de esquemáticos para circuitos electrónicos y su conversión a placa de circuito impreso PCB de hasta 32 capas, que incluye hasta visor 3D.

## INSTALACIÓN PARA UBUNTU

```
sudo add-apt-repository --yes ppa:js-reynaud/kicad-5
sudo apt update
apt list
sudo apt install kicad
sudo apt-get install kicad-locale-es
```

# 2.FreeCAD

FreeCAD es un modelador 3D paramétrico de código abierto creado principalmente para diseñar objetos de la vida real de cualquier tamaño. El modelado paramétrico le permite modificar fácilmente su diseño volviendo al historial de su modelo y cambiando sus parámetros.

## INSTALACIÓN PARA UBUNTU

```
sudo apt-get install freecad
ppa:freecad-maintainers/freecad-stable 
sudo add-apt-repository ppa:freecad-maintainers/freecad-stable
sudo apt-get update
sudo apt-get install freecad freecad-doc && sudo apt-get upgrade
```

# Diseño e implementación de PCB


A continuación se muestra el resultado final del diseño del PCB y su herramienta 3D.

La siguiente figura muestra como quedó la capa F de nuestra PCB, corespondiente a la capa principal, donde se encuentra ubicada la FPGA, la ONION, los pin headers, puerto USB Host, 

La siguiente figura muestra la capa top de la PCB, correspondiente a la capa principal, donde se encuentra el STM32F722, la onion los chips de RF, puerto USB Host, switch de reset para el MCU, FPGA y ONION, los led's del MCU, onion y la FPGA.

![Vista_Top_pcb](https://github.com/leoperezlievano/SDR_UN/blob/master/Imagenes%20GITHUB/top.png)

La siguiente figura muestra la PCB en 3D de la capa top de la PCB.

![Vista_Top_pcb_3d](https://github.com/leoperezlievano/SDR_UN/blob/master/Imagenes%20GITHUB/top_3d.png)

La capa Bottom se dejó la FPGA, donde se coloco al respaldo del MCU.

![Vista_bot_pcb](https://github.com/leoperezlievano/SDR_UN/blob/master/Imagenes%20GITHUB/bot.png)

La siguiente figura muestra la PCB en 3D de la capa bottom de la PCB.

![Vista_bot_pcb_3d](https://github.com/leoperezlievano/SDR_UN/blob/master/Imagenes%20GITHUB/bot_3d.png)

Por último, la siguiente figura es una pequeña animación de la la placa física terminada ejecutando la función más básica con cada uno de los elementos, microprocesador, microcontrolador y FPGA: encender y apagar un led.

![Vista_bot_pcb_3d](https://github.com/leoperezlievano/SDR_UN/blob/master/Imagenes%20GITHUB/Animacion.gif)


