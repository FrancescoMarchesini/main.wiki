Welcome to the main wiki!

installazione pacchetti dopo aver inizializzato il sistema
* sudo apt-get install -y libqt4-dev qt4-dev-tools libglew-dev glew-utils libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev libglib2.0-dev libgstreamer0.10-0-dev libgstreamer-plugins-base0.10-dev libxml2-dev
* sudo apt-get install qtcreator qtcreator-dev qtcreator-data

Vlc
* sudo apt-get build-dep vlc && sudo apt-get install libtool build-essential
* tar -xf vlc-2.2.6.tar.xz  
* cd vlc-2.2.6
*./configure --disable-qt 
* make
* make install
* sudo ln -s /usr/local/lib/libvlc* /usr/lib/

comandi
*  sudo ln -s /usr/lib/aarch64-linux-gnu/tegra/libGL.so /usr/lib/aarch64-linux-gnu/libGL.so