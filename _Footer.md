Primero se tuvo que realizar la interfaz gráfica en PyQt Designer y se guardó como `ui4.ui` para después convertirlo a un archivo `.py` usando el siguiente comando: `pyuic5 -x nombre.ui -o nombre.py`. 

## Código generado por PyQt Designer
---
El código `.py` que se obtuvo se le hicieron modificaciones estéticas, dichas modificaciones abarcan color de fondo, color, tamaño y tipo de los cuadros de mensaje. 
Primero empezamos cambiando el fondo de la interfaz y usando `self.centralwidget.setStyleSheet("background-color: #396348;")` se establecion un estilo al color de fondo.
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

  *msg4 (campo para indicar el número de vocales)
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
