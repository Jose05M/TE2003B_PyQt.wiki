# ui4.py
---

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

### Función `retranslateUi(self, MainWindow)`

Esta función se encarga principalmente de "traducir" los textos de los widgets, etiquetas y botones, permitiendo que la interfaz pueda soportar múltiples idiomas.  Dentro de esta función también se asignan los textos visibles a cada componente, como títulos, nombres de los botones o las etiquetas, utilizando el método `setText()`. Esto permite que los textos puedan cambiar dinámicamente según el idioma configurado.

``` python
def retranslateUi(self, MainWindow):
``` 

### Estilos CSS aplicados en la interfaz

Al momenro de crear el archivo desde PyQt designer se editó utilizando estilos CSS para dar formato visual a los widgets Primero comenzamos cambiando el fondo de la interfaz y usando `self.centralwidget.setStyleSheet("background-color: #396348;")` se establecion un estilo al color de fondo.
Se identificaron 3 campos de mensaje `(QTextBrowser)` como etiquetas para indicar el nombre del archivo, texto a escribir, y número de líneas. Dichos campos de mensaje se llamron msg1, msg2 y msg3 respectivamente, Y se añadió color, tipo y tamaño de letra agregando las siguientes líneas de código correspondiente:

  * msg1 (campo de mensaje para el nombre del archivo)
```python
        self.msg1 = QtWidgets.QTextBrowser(self.verticalLayoutWidget)
        self.msg1.setObjectName("msg1")
        self.msg1.setText("Nombre del archivo")
        self.msg1.setStyleSheet("""
        background-color: #9AB7AC;
        color: black;
        font-weight: bold;
        font-size: 14px;
        font-family: Arial;
        """)
```
  * msg2 (campo de mensaje para el texto a escribir)
```python
        self.msg2 = QtWidgets.QTextBrowser(self.verticalLayoutWidget_4)
        self.msg2.setObjectName("msg2")
        self.msg2.setText("Texto a escribir")
        self.msg2.setStyleSheet("""
        background-color: #9AB7AC;
        color: black;
        font-weight: bold;
        font-size: 14px;
        font-family: Arial;
        """)
```
  * msg3 (campo de mensaje para el número de línea)
```python
        self.msg3 = QtWidgets.QTextBrowser(self.verticalLayoutWidget_6)
        self.msg3.setObjectName("msg3")
        self.msg3.setText("Numero de lineas en archivo")
        self.msg3.setStyleSheet("""
        background-color: #9AB7AC;
        color: black;
        font-weight: bold;
        font-size: 14px;
        font-family: Arial;
        """)
```
Además, se identificaron 3 campos de entrada `(QLineEdit)` en donde el usuario podrá ingresar el nombre del archivo, texto a escribir y el número de líneas. Dichos campos  de entrada se llamaron int1, int2 e int3 respectivamente. Y se le añadió color, tipo y tamaño de letra a los campos de entrada, agregando las siguientes líneas de código correspondiente:

  * int1 (campo de entrada para el nombre del archivo)
```python
        self.int1 = QtWidgets.QLineEdit(self.verticalLayoutWidget_2)
        self.int1.setObjectName("int1")
        self.int1.setStyleSheet("""
        background-color: #9AB7A1;
        color: black;
        font-weight: bold;
        font-size: 14px;
        font-family: Arial;
        """)
```
  * int2 (campo de entrada para el texto a escribir)
```python
        self.int2 = QtWidgets.QLineEdit(self.verticalLayoutWidget_3)
        self.int2.setObjectName("int2")
        self.int2.setStyleSheet("""
        background-color: #9AB7A1;
        color: black;
        font-weight: bold;
        font-size: 14px;
        font-family: Arial;
        """)
```
  * int3 (campo de entrada para el número de líneas)
```python
        self.int3 = QtWidgets.QLineEdit(self.verticalLayoutWidget_5)
        self.int3.setObjectName("int3")
        self.int3.setStyleSheet("""
        background-color: #9AB7A1;
        color: black;
        font-weight: bold;
        font-size: 14px;
        font-family: Arial;
        """)
```
Incluido a eso se identificó un botón `(QPushButton)` que será utilizado para que el usuario elija cuando el programa se ejecutara. A este botón se le modificó su color en las siguientes líneas de código:
```python
        self.pushButton = QtWidgets.QPushButton(self.centralwidget)
        self.pushButton.setGeometry(QtCore.QRect(290, 260, 88, 27))
        self.pushButton.setObjectName("pushButton")
        self.pushButton.setStyleSheet("""
        background-color: #396348;
        color: white;
        font-weight: bold;
        font-size: 14px;
        font-family: Arial;
        """)
```
Y finalmente se usaron 2 campos de mensaje `(QTextBrowser)` y 2 etiquetas `(QLabel)` para indicar en el número de vocales y número de consonantes y el espacio en donde se mostraran esos valores. Y al igual es los demás, se le modificó el color, tamaño y tipo de texto de estos campos.

  * msg4 (campo para indicar el número de vocales)
```python
        self.msg4 = QtWidgets.QTextBrowser(self.verticalLayoutWidget_7)
        self.msg4.setObjectName("msg4")
        self.msg4.setText("Numero de vocales")
        self.msg4.setStyleSheet("""
        background-color: #9AB7AC;
        color: black;
        font-weight: bold;
        font-size: 14px;
        font-family: Arial;
        """)
```
  * out1 (etiqueta para mostrar el número de vocales)
```python
        self.out1 = QtWidgets.QLabel(self.verticalLayoutWidget_9)
        self.out1.setAlignment(QtCore.Qt.AlignCenter)
        self.out1.setObjectName("out1")
        self.out1.setStyleSheet("""
        background-color: #9AB7AC;
        color: black;
        font-weight: bold;
        font-size: 14px;
        font-family: Arial;
        """)
```
  * msg5 (campo de mensaje para el número de consonantes)
```python
        self.msg5 = QtWidgets.QTextBrowser(self.verticalLayoutWidget_8)
        self.msg5.setObjectName("msg5")
        self.msg5.setText("Numero de consonantes")
        self.msg5.setStyleSheet("""
        background-color: #9AB7AC;
        color: black;
        font-weight: bold;
        font-size: 14px;
        font-family: Arial;
        """)
```
  * out2 (etiqueta para mostrar el número de consonantes)
```python
        self.out2 = QtWidgets.QLabel(self.verticalLayoutWidget_10)
        self.out2.setAlignment(QtCore.Qt.AlignCenter)
        self.out2.setObjectName("out2")
        self.out2.setStyleSheet("""
        background-color: #9AB7AC;
        color: black;
        font-weight: bold;
        font-size: 14px;
        font-family: Arial;
        """)
```
Con los cambios anteriores, la interfaz gráfica se ve más agradable a la vista. El código completo donde se hicieron estos cambios se encuentra en [interfaz ui4.ui](https://github.com/Jose05M/TE2003B_PyQt/blob/main/ui4.py)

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
---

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

Este método lee el archivo cuyo nombre se obtiene del campo de entrada `int1`, agregando la extensión `.txt`. Para contar correctamente la cantidad total de vocales (a, e, i, o, u), convierte todo el texto del archivo a minúsculas, evitando así errores por el uso de mayúsculas. Finalmente, muestra el resultado del conteo en el widget `out1`. 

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

###  `Método num_consonantes(self)`

Este método hace lo mismo que el metodo anterior, lee el archivo y cuenta el numero de consonantes que este tiene y muestra el resultado del conteo en el widget `out2`. 
```python
        def num_consonantes(self):
                name = self.int1.text()
                name = name + ".txt"
                consonantes = "bcdfghjklmnñpqrstvwxyz"
                num_consonantes = 0
                count = 0
                f = open(name, "r")
                lines = (f.readlines())
                for line in lines:
                        line = line.lower()
                        for i in line:
                                if i in consonantes:
                                        count +=1
                f.close()
                self.out2.setText(f"{count}")
```

###  `Método onClicked(self)`

Cuando el boton es presionado, este metodo obtiene los textos introducidos por el usuario. Obtiene el nombre del archivo, el texto a escrbir y el numero de veces a repetir el texto. Luego crea un archivo de texto (en caso de que el archivo ya existe, lo abrirá y sobreescrbirá en ál) con el nombre leido, y usando un ciclo for escribe el texto `n` veces agregando un salto de linea despues de cada escritura. Finalmente, despues de haber escrito las veces necesaras, se cierrra el archivo y mandamos a llamar los metodos `self.num_vocales()` y `self.num_consonantes()` respectivamente.

```python
        def onClicked(self):
                name = self.int1.text()
                text = self.int2.text()
                num = self.int3.text()
                num = int(num)
                name = name + ".txt"
                f = open(name, "w")
                for i in range (num):
                        f.write(f"{text}\n")
                f.close()
                self.num_vocales()
                self.num_consonantes()
```
   > **Nota:** Cabe destacar que al ingresar un texto, este deber ser simple que no contenga signos de puntuación, caracteres especiales ni letras acentuadas. Esto permite que el conteo de vocales sea directo, sin necesidad de considerar variantes como vocales con tilde o caracteres Unicode complejos.


###  Bloque principal (main)

Finalmente el bloque Main, el cual es el punto de entrada principal del programa. Se encarga de gestionar la ejecución de la aplicación. Se instancia la ventana principal y se muestra en pantalla para así ejecutarse el bucle de eventos mediante `app.exec_()`, lo que permite que la aplicación se mantenga activa y responda a las interacciones del usuario de manera corrceta

```python        
if __name__ == "__main__":
    app = QtWidgets.QApplication([])
    window = Ui_MainWindow()
    window.show()
    app.exec_()
```

