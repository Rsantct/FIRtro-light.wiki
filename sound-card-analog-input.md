# Entrada analógica

Se ha observado una sensibilidad escasa en la entrada analógica de alguna tarjeta de sonido, como por ejemplo con la tarjeta 'audioinjector', lo que supone que algunas fuentes pueden tener un nivel muy bajo.

Para ello podemos insertar la siguiente orden antes de llamar a `initfirtro.py` en el archivo `/etc/rc.local` de arranque de la máquina:

    /etc/rc.local

        su -l firtro -c "/home/firtro/bin_custom/patch_capture_gain.sh 6.0"
        su -l firtro -c "/home/firtro/bin/initfirtro.py"

Entonces debemos asociar la entrada analógica de FIRtro a los nuevos puertos que la amplifican:

    audio/inputs

        [analog]
        #in_ports:   system:capture_1 system:capture_2
        in_ports:    capture_gain:out_1 capture_gain:out_2

La ganancia se puede reajustar ejecutando `capture_gain.sh`, por ejemplo:

    ~/bin_custom/capture_gain.sh +3.0
