## Diseño de la solución propuesta
La metodología que se usó en este proyecto fue la siguiente:

1. **Preparación del entorno de trabajo:**
   - Se verificará que Raspberry Pi 4 estuviera correctamente alimentada y funcional.
   - Se instalarán las herramientas necesarias en la Raspberry Pi:  
    -**Descargas necesarias:**
      -Se descarga la applicación de Qt5 designer en: [Download PyQt5](https://build-system.fman.io/qt-designer-download), esto para realizar la interfaz gráfica que se importará. También se puede instalar PyQt5 utilizando los siguientes comandos:
``` pip3 install PyQt5
pip3 install pyqt5-tools ```
   - Esto asume que se tiene python instalado. En caso de no ser así, visite el siguiente sitio: [Install Python](https://docs.python-guide.org/starting/install3/linux/) 

2. **Modulos**
- Se debe tener conocimiento de los siguientes modulos, ya que serán importantes para la comprensión del código importado desde PyQt designer. 

QtCore − Core non-GUI classes used by other modules

QtGui − Graphical user interface components

QtMultimedia − Classes for low-level multimedia programming

QtNetwork − Classes for network programming

QtOpenGL − OpenGL support classes

QtScript − Classes for evaluating Qt Scripts
QtSql − Classes for database integration using SQL

QtSvg − Classes for displaying the contents of SVG files

QtWebKit − Classes for rendering and editing HTML

QtXml − Classes for handling XML

QtWidgets − Classes for creating classic desktop-style UIs

QtDesigner − Classes for extending Qt Designer

4. **Importar interfáz gráfica de PyQt designer a código en python**
- Para realizar el código de una manera mas sencilla y productiva como se menciono antes se puede importar utilizando el siguiente comando en la terminal: `pyuic5.exe -x p1.ui -o p1.py` en windows ó `pyuic5.exe -x p1.ui -o p1.py` en Linux. Donde p1.ui corresponde al nombre del archivo en Qt Designer y p1.py es el nombre del nuevo archivo en python. En nuetsro caso: para la UI `ui4.py`

5. **Creación de la lógica**
- Una vez importada la interfáz gráfica a python se crea un nuevo archivo .py, en nuestro caso Act4.py, que llevará el código que realiza la lógica en la inetrfáz gráfica. Esto se logra con la siguiente linea de código en este arhivo: `from ui4 import *`
**Nota**: ambos archivos deben estar en la misma carpeta, esto para que al momento de hacer el import lo haga de manera correcta. 

3. **Lectura de datos en la Raspberry Pi 4:**
   - Se desarrollará el código en Python para enviar los mensajes por I2C a la pantalla OLED.
   - Se imprimirán en la pantalla OLED los nombres de los integrantes del equipo.
   - Se recibirá el mensaje que desee imprimir el usuario.
   - Se imprimirá en la pantalla OLED el mensaje enviado por el usuario.

4. **Verificación de la comunicación:**
   - Se monitoreará la salida a través de la visualización de los nombres y el mensaje en la pantalla OLED para confirmar que los mensajes se transmitieran correctamente. 

---
## Entradas y Salidas

### Entradas (Raspberry)
  - Mensaje: el usuario a través del teclado de la computadora conectado a la Raspberry, puede enviar un mensaje no mayor a 50 caracteres.

### Salidas (Raspberry)
   - Nombres: enviar desde la Raspberry el nombre de los integrantes de su equipo de trabajo a la pantalla.
   - Mensaje del usuario: enviar a imprimir el mensaje ingresado por el usuario.

### Visualización (Pantalla OLED)
  - Visualización de los nombres y mensajes enviados de la Raspberry a la pantalla OLED en orden, sin errores de transmisión.


---
## Condiciones de operación del experimento

Las condiciones de operación del experimento son aquellas que se necesitan para operar y ejecutar de manera correcta el programa realizado. Estas son las siguientes:
- Se debe tener instaladas las herramientas necesarias para la ejecución del código en la Raspberry Pi 4. 
     * Estas son las siguientes: Python 3, y las librerías `PIL ` <sub>1</sub> , `adafruit_ssd1306 `<sub>2</sub>, `board`<sub>3</sub> y `busio` <sub>4</sub>
- En la Raspberry Pi, debe estar habilitada la interfaz I2C. 
- La conexión física entre la Raspberry Pi y la pantalla OLED debe realizarse correctamente usando jumpers, conectando los pines SDA y SCL de la pantalla a los pines GPIO correspondientes de la Raspberry Pi.
- También se puede hacer el uso de comandos para verificar la correcta detección del dispositivo I2C:
     ```bash $ i2cdetect -y 1 ```
   - El cual muestra la dirección correspondiente a la pantalla OLED
- El comando para ejecutar el script de Python:
     ```$ python oled.py```
- Se necesita acceso a la terminal donde se ejecutará el programa.
- Se debe garantizar que la resolución de la pantalla OLED sea de 128x64 píxeles y que sea compatible con la librería `adafruit_ssd1306 `.
---
### Especificaciones del sistema

- **Dispositivo:** Raspberry Pi 4  
- **Sistema operativo:** Raspbian Raspberry Pi OS (Legacy, 32-bit) Full, Debian Bullseye. 
- **Modo del sistema operativo:** 32 bits  
- **Arquitectura del procesador:** ARMv8  
- **Lenguaje usado en Raspberry:** Python 3 
- **Interfaz habilitada:** I2C.
- **Pantalla OLED** de 128x64 píxeles con comunicación I2C. 
- **Librerías empleadas:** `PIL`, `adafruit_ssd1306`, `board`, `busio`, `time`. 

---
<sub>1</sub> `PIL` conocida actualmente como `Pillow` es una librería gratuita que permite la edición de imágenes directamente desde Python. En este proyecto, se utiliza para generar imágenes en blanco y negro que contienen texto, las cuales son posteriormente enviadas a la pantalla OLED para su visualización. 

<sub>2</sub> `adafruit_ssd1306` es una librería específica para pantallas OLED que utilizan el controlador SSD1306. Básicamente lo que hace es comunicar con el microcontrolador para obtener los datos y enviarlos a la pantalla OLED para que dibuje esos datos.

<sub>3</sub> `board` es una librería que proporciona acceso a las definiciones estándar de pines de la Raspberry Pi (como SCL, SDA, D4, etc.), facilitando la escritura de código y legibilidad al evitar el uso de números de pin directamente. En este proyecto, se usa para identificar los pines I2C.

<sub>4</sub> `busio` es una librería que forma parte de Adafruit para controlar protocolos de comunicación como I2C. Se utiliza para inicializar y gestionar la conexión I2C entre la Raspberry Pi y la pantalla.
