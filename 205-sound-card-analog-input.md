# Entrada analógica

Se ha observado una sensibilidad escasa en la entrada analógica de alguna tarjeta de sonido, como por ejemplo con la tarjeta 'audioinjector', lo que supone que algunas fuentes pueden tener un nivel muy bajo.

A falta de hacer un estudio de niveles para no incurrir en clipping digital, vamos a 'amplificar' la señal que aparece en `system:capture`, insertando un efecto en Jack que ofrecerá la señal amplificada en un nuevo puerto.

1. Descargar los siguientes scripts

        FIRtro-light/home/firtro/bin_custom/capture_gain.sh
        FIRtro-light/home/firtro/bin_custom/patch_capture_gain.sh

2. Insertar la siguiente orden antes de llamar a `initfirtro.py` en el archivo `/etc/rc.local` de arranque de la máquina:

    **`/etc/rc.local`**

        # Patch en initfirtro +6.0 dB en la entrada analogica
        su -l firtro -c "/home/firtro/bin_custom/patch_capture_gain.sh 6\.0"
        su -l firtro -c "/home/firtro/bin/initfirtro.py"

    Esta orden simplemente patchea `initfirtro.py` para que termine ejecutando el script `capture_gain.sh` que es el que inserta una instancia Ecasound con el efecto de control de ganancia.

3. Asociar la entrada analógica de FIRtro a los nuevos puertos que la amplifican:

    **`audio/inputs`**

        [analog]
        #in_ports:   system:capture_1 system:capture_2
        in_ports:    capture_gain:out_1 capture_gain:out_2

La ganancia se puede reajustar ejecutando `capture_gain.sh`, por ejemplo:

    ~/bin_custom/capture_gain.sh +3.0