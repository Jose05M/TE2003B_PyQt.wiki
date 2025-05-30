# ui4.py

### Descripción del archivo ui4.py

Este archivo contiene el código Python generado automáticamente a partir de una interfaz gráfica diseñada con **Qt Designer**, una herramienta visual para crear interfaces gráficas de usuario (GUI). La conversión se realizó utilizando el siguiente comando:

`pyuic5.exe -x ui4.ui -o ui4.py`

Este proceso convierte el archivo `.ui` (archivo que describe visualmente la interfaz) en un archivo `.py` que contiene clases y métodos en Python que representan la interfaz gráfica (UI). Este código permite ejecutar la GUI sin necesidad de Qt Designer.

La interfaz se basa en la biblioteca _PyQt5_, que es un binding (enlace) de Qt5 para Python. Este archivo contiene una clase llamada `Ui_MainWindow`, que define widgets, botones, etiquetas, cuadros de texto, y su disposición dentro de una ventana principal.

### Librerías
El código emplea la importación de tres librerías de PyQt5: `QtCore`, `QtGui` y `QtWidgets`.  
- `QtCore` permite el manejo de eventos y la comunicación interna entre objetos. Es la base para el control y la comunicación interna entre objetos en una aplicación PyQt.
- `QtGui` gestiona los elementos visuales como colores, fuentes e iconos.  
- `QtWidgets` proporciona los componentes gráficos como botones, cuadros de texto y otros widgets necesarios para construir la interfaz de usuario.

### Clase `Ui_MainWindow`
En el código `class Ui_MainWindow(object)` es la principal (clase) en el programa de PyQt, ya que define la interfaz gráfica principal de la aplicación. Esta clase contiene la definición de todos los widgets, como por ejemplo, botones, texto, etiquetas, layouts, y en general su configuración visual. La cual se encarga de organizar los elementos en la ventana principal.

### Método `setupUi(self, MainWindow)`
Este metodo es el que inicializa y configura la ventana principal (MainWindow) y agrega todos los widgets, layouts, y estilos necesarios para la interfaz gráfica.
- `MainWindow` es la instancia de `QMainWindow` donde se crean y organizan los elementos visuales.

### Atributos y widgets principales

Los atributos y widgets son definidos como atributos de la instancia usando `self.*`. Esto permite que cada widget sea accesible en cualquier método de la clase para modificar su comportamiento, estado o propiedades. Por ejemplo, si se crea un botón llamado `pushButton` y se asigna a `self.pushButton`, este botón puede ser referenciado y manipulado en otros métodos como `self.pushButton.setText("Nuevo texto")` o `self.pushButton.clicked.connect(funcion)`.

### Estilos CSS aplicados en la interfaz

Al momenro de crear el archivo desde PyQt designer se editó utilizando estilos CSS para dar formato visual a los widgets, por ejemplo:

```css
background-color: #9AB7A1;
color: black;
font-weight: bold;
font-size: 14px;
font-family: Arial;
```

### Función `retranslateUi(self, MainWindow)`

Esta función se encarga principalmente de "traducir" los textos de los widgets, etiquetas y botones, permitiendo que la interfaz pueda soportar múltiples idiomas.  Dentro de esta función también se asignan los textos visibles a cada componente, como títulos, nombres de los botones o las etiquetas, utilizando el método `setText()`. Esto permite que los textos puedan cambiar dinámicamente según el idioma configurado.

``` python
def retranslateUi(self, MainWindow):
``` 

### Bloque principal (main)
El bloque main es el princiapal encargado de inicializar y ejecutar la aplicación desarrollada con PyQt.  Este bloque representa el punto de entrada fundamental en cualquier aplicación basada en PyQt, configurándola mediante el método `setupUi()`. La ventana se muestra con el método `.show()`. Finalmente, se ejecuta el bucle de eventos con `app.exec_()`, lo cual mantiene la aplicación corriendo y permite que responda a las interacciones del usuario.


``` python
if __name__ == "__main__":
    import sys
    app = QtWidgets.QApplication(sys.argv)
    MainWindow = QtWidgets.QMainWindow()
    ui = Ui_MainWindow()
    ui.setupUi(MainWindow)
    MainWindow.show()
    sys.exit(app.exec_())
```

# Act4.py

### Descripción del archivo ui4.py

Este archivo contiene el código Python que implementa el backend de la aplicación gráfica, que permite al usuario crear un archivo de texto con un contenido específico repetido varias veces. La interfaz cuenta con campos para ingresar el nombre del archivo, el texto a escribir y el número de repeticiones. Al guardar el archivo, la aplicación analiza el contenido generado para calcular y mostrar la cantidad de vocales y consonantes presentes en el archivo. La comunicación entre la interfaz gráfica y la lógica se realiza mediante métodos que leen y escriben en archivos de texto y actualizan los widgets de salida correspondientes.

### Librerías
El código presentado comienza con la importación de tres librerías `os`, `PyQt5.QtGui` y `PyQt5.QtCore`. El módulo `os` proporciona funcionalidades para interactuar con el sistema operativo. Por otro lado, `PyQt5.QtGui` y `PyQt5.QtCore` son módulos de PyQt que permiten gestionar aspectos gráficos, eventos y funcionalidades básicas de la interfaz. Finalmente, se importa `ui4` que es el módulo generado automáticamente por Qt Designer. 

```Python
import os
from PyQt5 import QtGui, QtCore
from ui4 import *
``` 

### Clase `Ui_MainWindow`

Esta hereda de `QtWidgets.QMainWindow` y de la clase `Ui_MainWindow` del archivo `ui4.py`, la cual es la principal encargada de manejar la ventana y la lógica de la aplicación.

###  Método `__init__(self, *args, **kwargs)`

```Python
def __init__(self, *args, **kwargs):
                QtWidgets.QMainWindow.__init__(self, *args, **kwargs)
                self.setupUi(self)

                name = self.int1.text()
                text = self.int2.text()
                num = self.int3.text()
                #-------------------------
                self.pushButton.clicked.connect(self.onClicked)
``` 

Una vez declarada la clase, se define el método `__init__` el cual inicializa la ventana principal y configura la interfaz utilizando `setupUi`. Este obtiene los textos iniciales de los widgets de entrada `int1`, `int2` e `int3`. También conecta la señal de clic del botón `pushButton` con el método `onClicked`, que se encarga de manejar la acción cuando se presiona este botón.

###  `Método num_vocales(self)`

```Python
def num_vocales(self):
                name = self.int1.text()
                name = name + ".txt"
                vocales = "aeiou"
                num_vocales = 0
                count = 0
                f = open(name, "r")
                lines = (f.readlines())
                for line in lines:
                        line = line.lower()
                        for i in line:
                                if i in vocales:
                                        count +=1
                f.close()
                self.out1.setText(f"{count}")
```
