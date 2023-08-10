# Configuration

El primer paso es descargar e instalar el sistema operativo de las Raspberry. 

La mejor versión que se puede instalar es la versión de escritorio básica, ya que seha vsito que el resto de versiones son kernels de Linux mmuy básicas que les faltan muchos componentes y dan muchos problemas a la hora de configurarlos.

Una vez instalada la versión, acceder a la configuración de la raspberry y deshabilitar que arranque con la interfaz gráfica, para ahorrar recursos.
`sudo raspi-config`

Al hacer esto el montaje automático del USB queda deshabilitado, por lo que se debe realizar la sigueinte configuración para que se monte de forma automática (ajustar UIID y path al USB personal):

`sudo nano /etc/fstab`

`UUID=884cfa6c-fbea-41fe-b344-c5c87cb550c8 /media/pi/884cfa6c-fbea-41fe-b344-c5c87cb550c8 ext4 defaults 0 0`

### Tconfiguración SSH:

* Para la trasnferencia de archivos, se ha uso de la librería de Paramiko de python. Por ello es necesario configurar la autenticación vía SSH en la raspberry. Generando una clave pública.
Cada vez que se encienda la raspberry es necesario añadir dicha clave pública al agent, ya que en cada reincio se ha observado qeu se pierde.

### To run the program as soon as the raspberry starts up:

`nano crontab -e `   
` @reboot python3 /Documents/ `



