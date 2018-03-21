Configuración de RPI:

http://forum.audioinjector.net/viewtopic.php?f=9&t=1222


    echo updating the kernel
    sudo rpi-update

    echo check the device tree overlay is setup correctly in the file /boot/config.txt ...
    sudo bash -c "sed -i \"s/^\s*dtparam=audio/#dtparam=audio/\" /boot/config.txt"
    cnt=`grep -c audioinjector-wm8731-audio /boot/config.txt`
    if [ "$cnt" -eq "0" ]; then
        sudo bash -c "echo '# enable the AudioInjector.net sound card
    dtoverlay=audioinjector-addons' >> /boot/config.txt"
    fi


