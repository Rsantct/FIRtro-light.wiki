# Reinicio y/o apagado mediante botón

Los comandos de apagado `poweroff` o `shutdown`, o de reinicio `reboot` requieren password. Para eludirla y poder ejecutar el apagado o reinicio mediante un script y un botón de control, debemos ejecutar `sudo visudo` para añadir lo siguiente en el archivo de sudoers.

MUY IMPORTANTE: debemos disponer del editor **nano** para poder editar con comodidad, de lo contrario el editor será vi cuyo uso es menos accesible.

`sudo visudo`

```
...
...
# Para apagar el FIRtro sin password
firtro  ALL=NOPASSWD: /sbin/poweroff
firtro  ALL=NOPASSWD: /sbin/shutdown
firtro  ALL=NOPASSWD: /sbin/reboot
firtro  ALL=NOPASSWD: /bin/systemctl
```