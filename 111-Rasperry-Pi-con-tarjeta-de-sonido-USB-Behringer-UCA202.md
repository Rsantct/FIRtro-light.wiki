# Rasperry Pi con tarjeta de sonido USB Behringer UCA202

Para el funcionamiento full duplex de la tarjeta UCA202 en Raspberry Pi es necesario forzar el puerto USB v1.1 full speed 12Mb/s.

Otro ajuste conveniente es disminuir la velocidad del puerto Eth, ya que en RPI está compartido con el controlador USB.

Deberemos incluir lo siguiente en `/boot/cmdline.txt`

    dwc_otg.speed=1 smsc95xx.turbo_mode=N

En jack es recomendable establecer una latencia de 3 periodos '-n 3' con tarjetas USB. La configuramos en FIRtro:

    /home/firtro/audio/config
        jack_options = -R -dalsa -p4096 -n3 --softmode

Y reiniciamos la máquina.

El funcionamiento es correcto incluso recibiendo audio Bluetooth a través de un adaptador Inateck BTA-CSR4B5 USB Bluetooth 4.0 pinchado en el otro puerto USB disponible en una Raspberry Pi 1.


# Referencias

https://wiki.linuxaudio.org/wiki/raspberrypi
