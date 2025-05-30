Para la ejecución del programa, se abre una terminal en la Raspberry Pi 4, nos movemos a la carpeta donde se encuentra nuestro programa en Python y lo ejecutamos en terminal con `python Act4.py`, como se muestra a continuación: 
![Ejecucion_terminal](https://github.com/user-attachments/assets/904b7f5c-d7c9-4513-9d0e-8ec49bb379b5)

Una vez ejecutado el programa, se obtuvieron los siguientes resultados.

---
### Interfaz gráfica
<table>
    <tr>
        <td><img src=https://github.com/user-attachments/assets/40371e94-0c37-4320-804e-9bf735ed0244 alt="Interfaz"></td>
        <td><img src=https://github.com/user-attachments/assets/7c7565f3-c6c6-4972-9d16-dd915fb45fef alt="Ejemplo-uso-interfaz"></td>
    </tr>
</table>

Como se observa en las imágenes anteriores la interfaz obtenida cumple con los requisitos preestablecidos, ya que permite le permite al usuario llenar el espacio, con el nombre del archivo que se va a crear, el texto que se va a escribir en el archivo y el número de veces que se van a escribir el texto indicado en el archivo. Asimismo, después de llenar los espacios, el usuario puede dar click en el botón "Analizar" y el programa entrega como resultado el número de vocales y consonantes que contiene el archivo creado.

Además, en la imagen mostrada a la derecha se muestra un ejemplo del uso de la interfaz donde el nombre del archivo es "hola", el texto a escribir es "leehan" y el número de líneas en archivo es 10. De este modo, se genera el archivo como se muestra a continuación, y el programa regresa como resultado que el número de vocales y consonantes que contiene el archivo creado es 30 para ambos casos.

---
### Archivo generado
<table>
    <tr>
        <td><img src=https://github.com/user-attachments/assets/2ae0dc7f-5871-4e94-b37b-4f1f2af7d11f alt="Carpeta-archivo"></td>
        <td><img src=https://github.com/user-attachments/assets/c1b580ce-3d7c-49c0-bd66-da568d1eaf6f alt="Ejemplo-archivo"></td>
    </tr>
</table>

Como se observa en las imágenes anteriores al utilizar la interfaz, esta cumple con el requisito de crear el archivo con el nombre, el texto y el número de veces que se van a escribir el texto indicados por el usuario. En la imagen de la izquierda podemos observar que para el ejemplo del uso de la interfaz, se creó el archivo "hola.txt" en la misma carpeta donde se encuentra el código utilizado, y una vez abierto dicho archivo, podemos observar que contiene el texto indicado por el usuario el número de veces indicado; en el caso del ejemplo, el archivo contiene el texto "leehan" 10 veces.

---
### Comparación de resultados esperados vs. resultados obtenidos

A continuación se presenta un resumen de la comparación de los resultados esperados con los que se obtienen, así como comentarios adicionales sobre los resultados que complementan la comparación con una explicación breve del análisis del comportamiento.
<table>
  <tr>
    <th>Resultado esperado</th>
    <th>Resultado obtenido</th>
    <th>Análisis del comportamiento</th>
  </tr>
  <tr>
    <td><img src=https://github.com/user-attachments/assets/60576eb0-75d5-47ea-b739-730f7d289e6a alt="Interfaz-esperada"></td>
    <td><img src=https://github.com/user-attachments/assets/7c7565f3-c6c6-4972-9d16-dd915fb45fef alt="Interfaz-obtenida"></td>
    <td>La interfaz obtenida coincide con la interfaz esperada en estructura y funcionamiento; sin embargo, se le realizaron algunas modificaciones estéticas en cuanto colores y tipografía.</td>
  </tr>
  <tr>
    <td>Archivo generado:<br>Un archivo de texto con nombre, texto y número de líneas indicados por el usuario. Para el ejemplo propuesto, se debe llamar "hola.txt" y debe contener 10 líneas con el texto "leehan".</td>
    <td><img src=https://github.com/user-attachments/assets/c1b580ce-3d7c-49c0-bd66-da568d1eaf6f alt="Interfaz-obtenida"></td>
    <td>Como se observa en el ejemplo del uso de la interfaz, el archivo generado coindice con los resultados esperados como se muestra en la imagen. Aunque, la última línea (número 11) que está en blanco, se debe al salto de línea ('\n') utilizado en el archivo BackEnd de la interfaz, para asegurar que el texto a escribir se encuentre en líneas separadas.</td>
  </tr>
  <tr>
    <td>Número de vocales: 30</td>
    <td>Número de vocales: 30</td>
    <td>Como se puede observar, el número de vocales obtenido coincide con el esperado (el cual se calculó con el número de vocales en el texto base multiplicado por el número de líneas en archivo).</td>
  </tr>
  <tr>
    <td>Número de consonantes: 30</td>
    <td>Número de consonantes: 30</td>
    <td>Como se puede observar, el número de consonantes obtenido coincide con el esperado (el cual se calculó con el número de consonantes en el texto base multiplicado por el número de líneas en archivo).</td>
  </tr>
</table>

---
### Definición de errores

Podemos ver que los resultados obtennidos fueron correctos y coincidieron con los esperados; sin embargo, se consideraron posibles fuentes de error que podrían afectar el funcionamiento del programa, a continuación se muestran los siguientes:

- **Uso de caracteres especiales:** el programa contempla un texto que contenga vocales y consonantes sin carácteres especiales, y si bien, contempla el uso de la letra ñ como consonante, no es capaz de detectar caractéres especiales como carácteres con acentos o diéresis.
- **Errores en el uso de librerías:** es importante detectar que previo al uso del programa, se tengan instaladas las herramientas y librerías utilizadas.

---
### Condiciones del experimento