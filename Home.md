Como instalar Raspbian en la micro SD

Autor: José Daniel Cardona Nogueira

Vamos a realizar la instalación del sistema operativo Raspbian en una micro SD desde un sistema operativo GNU/Linux y desde MS Windows, no quiero realizar ninguna discriminación entre los 2 sistemas operativos, pensando que no todos los usuarios tienen un GNU/Linux y viceversa, sin más preámbulos iniciaremos con GNU/Linux:

* El GNU/Linux que utilizo y va ser base de este tutorial es Ubuntu 17.04 y el navegador web utilizado es google Chrome 59.0.3

## 1. Descargar Raspbian.

Ingresamos a la pagina de descarga de raspbian en la url: https://www.raspberrypi.org/downloads/ esta es la dirección oficial de Raspberry pi en la sección de descargas, haremos clic sobre el botón de "Raspbian"
![](https://raw.githubusercontent.com/Drax01/Como-instalar-Raspbian-en-la-micro-SD/master/descarga%20raspbian.png)
En mi experiencia con la Raspberry pi notamos que es un hardware no muy potente, por tal motivo Raspbian a sido cuidadosamente diseñado para que sea fluido en este tipo de hardware y si queremos sacarle más provecho recomiendo descargar la versión "Lite", realizamos clic en "Download" en la selección "RASPBIAN JESSIE LITE"
![](https://raw.githubusercontent.com/Drax01/Como-instalar-Raspbian-en-la-micro-SD/master/raspbian2.png)
Guardamos la imagen en nuestro computador (laptop, desktop, etc).
![](https://raw.githubusercontent.com/Drax01/Como-instalar-Raspbian-en-la-micro-SD/master/raspbian3.png)

## 2. Descomprimir la imagen.

Ubicamos nuestra descarga, para descomprimirla tenemos varias opciones, en este caso lo realizaremos por medio gráfico (GUI):

* Ubicaremos el cursor (flecha) sobre el archivo y haremos clic derecho, al desplegarse la barra de opciones 
  haremos clic en "extraer aquí"
![](https://raw.githubusercontent.com/Drax01/Como-instalar-Raspbian-en-la-micro-SD/master/raspbian4.png)
![](https://raw.githubusercontent.com/Drax01/Como-instalar-Raspbian-en-la-micro-SD/master/raspbian5.png)
![](https://raw.githubusercontent.com/Drax01/Como-instalar-Raspbian-en-la-micro-SD/master/raspbian6.png)

## 3. Instalación en la microSD.

La microSD que vamos a utilizar para la instalación de Raspbian debemos conectarla en nuestro computador, este proceso de pasar el sistema operativo a la microSD se llama volcado osea que el termino bien utilizado es que vamos a volcar la imagen en la microSD, una vez insertada la memoria vamos abrir la terminal, si eres usuario de GNU/linux, debes saber como se abre la terminal, sino, el atajo para abrirla es presionando al mismo tiempo las teclas: "control + Alt + T" como se muestra en la imagen:
![](https://raw.githubusercontent.com/Drax01/Como-instalar-Raspbian-en-la-micro-SD/master/teclado.jpg)
La imagen fue extraida de la pagina "WikiHow" Url: http://es.wikihow.com/abrir-la-terminal-en-Ubuntu que por cierto quiero agregar que es una pagina bastante buena en explicaciones y tutoriales. 
Una vez abierta la terminal debemos saber el montaje de la memoria, para esto vamos a ejecutar el comando:

df -h

Pero si en el caso que sos nuevo en ubuntu y no sos muy diestro en el tema que te costaría trabajo identificar cual es el punto de montaje de tu microSD te recomiendo que antes de colocar la microSD primero ejecutes df -h, **"NO"** cierres la terminal, conecta la microSD ejecutas de nuevo el comando df -h y de esta manera comparas que linea nueva apareció en lo que te mostró en el anterior resultado con el nuevo resultado: 
![](https://raw.githubusercontent.com/Drax01/Como-instalar-Raspbian-en-la-micro-SD/master/df.png)
si analizamos la imagen la nueva linea que aparecio es:

/dev/sdc1   

entonces el punto de montaje de la microSD es: "/dev/sdc1", ya una vez identificada debemos desmontarla ejecutaremos el comando:

unmount /dev/sdc1

ahora procedemos a realizar el volcado con la aplicación "dd"

**Advertencia: el comando a utilizar es "dd" es de mucho cuidado, tenemos que estar concentrados con lo que estamos haciendo ya que cualquier parámetro mal ingresado podemos dañar nuestros archivo e incluso la instalación de nuestro sistema operativo, debemos tener presente la ruta donde esta guardada nuestra imagen: "Raspbian".

En mi caso las descargas por google chrome yo las tengo con la configuración por defecto que guarda en /home/dcardona/Descargas

sabiendo la ubicación de origen (/home/dcardona/Descargas/2017-07-05-raspbian-jessie-lite.img)y la ubicación de destino (/dev/sdc1) aplicamos el comando de la siguiente manera:

dd if=/home/dcardona/Descargas/2017-07-05-raspbian-jessie-lite.img of=/dev/sdc1 bs=1M

![](https://raw.githubusercontent.com/Drax01/Como-instalar-Raspbian-en-la-micro-SD/master/grabar.png)
Este proceso puede tomar de minutos e incluso horas, dependiendo del computador, estado de la microSD, tecnología de la microSD (Recomendable comprar microSD clase 10, son más rápidas, etc, puede dar la sensación de que no estuviera realizando ningún proceso, pero lo esta haciendo, solo debemos ser pacientes, sabemos que finalizo por que vuelve aparecer de nuevo la linea para poder ingresar comandos, ya que mientras esta realizando el proceso del volcado de la imagen no podemos ingresar ningún comando por que esta realizando una tarea y nos deja por fuera de la terminal, ya finalizado expulsamos la memoria la colocamos en la raspberry, conectamos nuestra raspberry pi, iniciara la carga y el procesamiento del sistema operativo "Raspbian", el iniciara la ventana de configuración inicial, en ella solo debemos seguir los pasos que nos pide Raspbian, al finalizar la instalación ya estaremos utilizando Raspbian en nuestra Raspberry pi.

## 4. Instalación desde Microsoft Windows

* En este momento que se realizo este tutorial, utilizamos windows 10

Nota: En ambos casos (GNU/Linux y/o Windows)debemos tener descargada la imagen de Raspbian y descomprimida.

En windows este proceso de instalación es más simple, debemos descargar una aplicación que se llama:  Win32DiskImager, url de descarga: https://sourceforge.net/projects/win32diskimager/
![](https://raw.githubusercontent.com/Drax01/Como-instalar-Raspbian-en-la-micro-SD/master/win32disk.png)

abrimos la aplicación:

![](https://raw.githubusercontent.com/Drax01/Como-instalar-Raspbian-en-la-micro-SD/master/win32disk2.png)

En el campo: **"Image File"** ubicaremos la imagen descomprimida de Raspbian, en el campo: **"Device"**: seleccionamos la letra de la unidad de la microSD y finalizamos haciendo clic en **"Write"**, la aplicación tiene una barra de progreso (Progress) que nos indicara como va el volcado de la memoria y su finalización.
Una vez finalizado, expulsamos la microSD la colacamos en la raspberry pi y hacemos lo mismo, prendemos la raspberry pi, dejamos que realice la lectura inicial, hacemos la configuración que nos solicita y ya quedo.

## 5. Información complementaria.

Raspbian es un sistema operativo GNU/Linux optimizado para dispositivos en especial en ordenador de placa reducida (Small Board Computer, SBC), de estas placas hoy en día hay una buena variedad, con diferentes prestaciones, como por ejemplo:

Raspberry pi 3

![](https://raw.githubusercontent.com/Drax01/Como-instalar-Raspbian-en-la-micro-SD/master/raspberrypi.jpg)

fuente de la imagen: https://www.element14.com/community/community/raspberry-pi

Jaguar One

![](https://raw.githubusercontent.com/Drax01/Como-instalar-Raspbian-en-la-micro-SD/master/Jaguar%20one2.jpg)

fuente de la imagen: https://www.xataka.com/especiales/alternativas-a-la-raspberri-pi-7-modelos-de-miniordenadores-baratos-en-los-que-deberias-pensar

ODROID

![](https://raw.githubusercontent.com/Drax01/Como-instalar-Raspbian-en-la-micro-SD/master/Odroid.jpg)
fuente de la imagen: https://www.xataka.com/especiales/alternativas-a-la-raspberri-pi-7-modelos-de-miniordenadores-baratos-en-los-que-deberias-pensar

Entre otras, Raspbian es una distribución de Ubuntu que a su vez es una distribución de Debian por tal motivo los que estan familiarizados con esta filosofía no se les será difícil ya que utiliza los mismas linea comandos, como:

* Actualizar el sistema:
sudo apt-get update

* Instalación de repositorios:
sudo apt install [nombre del repositorio]

* Instalación de paquetes:
sudo dpkg -i [nombre del paquete.deb]

La instalación de Raspbian es el mismo procedimiento para:

- Ubuntu mate
- Snappy ubuntu core
- NOOBS
- Windows 10 IOT Core
- OSMC
- LibreELEC
- Pinet
- RISC OS
- LAKKA
- Retropie
- Recalbox
- PiPlay

Entre otros.

Estos sistemas operativos la mayoría basados en GNU/Linux, lógicamente menos Windows, y cada uno tienen un fin específicos, algunos se centran en sistemas operativos de escritorio, otros en desarrolladores y finalmente en entretenimiento como centro de multimedia o consolas de vídeo juegos (la mayoría en consolas retro).

Gracias por visitar mi Wiki y espero que sea de utilidad.








   





