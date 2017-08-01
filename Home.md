Como instalar Raspbian en la micro SD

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

Ubicamos nuestra descarga, para descomprimirla tenemos varias opciones, primera opción por medio gráfico (GUI):
* Ubicaremos el cursor (flecha) sobre el archivo y haremos clic derecho, al desplegarse la barra de opciones 
  haremos clic en en "extraer aquí"
![](https://raw.githubusercontent.com/Drax01/Como-instalar-Raspbian-en-la-micro-SD/master/raspbian4.png)
![](https://raw.githubusercontent.com/Drax01/Como-instalar-Raspbian-en-la-micro-SD/master/raspbian5.png)
![](https://raw.githubusercontent.com/Drax01/Como-instalar-Raspbian-en-la-micro-SD/master/raspbian6.png)

## 3. Instalación en la microSD.

La microSD que vamos a utilizar para la instalación de Raspbian debemos conectarla en nuestro computador, este proceso de pasar el sistema operativo a la microSD se llama volcado osea que el termino bien utilizado es que vamos a volcar la imagen en la microSD, una vez insertada la memoria vamos abrir la terminal, si eres usuario de GNU/linux, debes saber como se abre la terminal, sino, el atajo para abrirla es presionando al mismo tiempo las teclas: "control + Alt + T" como se muestra en la imagen:
![](https://raw.githubusercontent.com/Drax01/Como-instalar-Raspbian-en-la-micro-SD/master/teclado.jpg)
La imagen fue extraida de la pagina "WikiHow" Url: http://es.wikihow.com/abrir-la-terminal-en-Ubuntu que por cierto quiero agregar que es una pagina bastante buena en explicaciones y tutoriales. 
Una vez abierta la terminal debemos saber el montaje de la memoria, para esto vamos a ejecutar el comando:

df -h

Pero si en el caso que no sos nuevo en ubuntu y no sos muy diestro en el tema que te costaría trabajo identificar cual es el punto de montaje de tu microSD te recomiendo que antes de colocar la microSD primero ejecutes df -h, **"NO"** cierres la terminal, conecta la microSD ejecutas de nuevo el comando df -h y de esta manera comparas que linea nueva apareció en lo que te mostró en el anterior resultado con el nuevo resultado: 
![](https://raw.githubusercontent.com/Drax01/Como-instalar-Raspbian-en-la-micro-SD/master/df.png)

   





