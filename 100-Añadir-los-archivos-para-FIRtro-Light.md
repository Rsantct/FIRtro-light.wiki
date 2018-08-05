# Añadir los archivos para FIRtro-Light

Una vez tengamos instalado FIRtro, podemos añadir lo necesario para FIRtro Light:

```
cd /home/firtro/tmp
rm -f instala_FIRtro-light.sh
wget https://raw.githubusercontent.com/Rsantct/FIRtro-light/master/home/firtro/bin_custom/instala_FIRtro-light.sh
cd /home/firtro
sh tmp/instala_FIRtro-light.sh
```

Básicamente se añade lo siguiente:

- Algunos scripts en ~/bin_custom/
- Archivo de urls de emisoras de internet
- Plantillas para 4 y 8 paramétricos en Ecasound 
- La página de control simplificada en la web de control de FIRtro