Para la ejecución del programa, se abre una terminal en la Raspberry Pi 4, nos movemos a la carpeta donde se encuentra nuestro programa en Python y lo ejecutamos en terminal con `python Act4.py`, como se muestra a continuación: 
![Ejecucion_terminal](https://github.com/user-attachments/assets/904b7f5c-d7c9-4513-9d0e-8ec49bb379b5)

Una vez ejecutado el programa, se obtuvieron los siguientes resultados, los cuales se clasifican en la interfaz gráfica y el archivo generado.

---
### Interfaz gráfica
<table>
    <tr>
        <td><img src=https://github.com/user-attachments/assets/40371e94-0c37-4320-804e-9bf735ed0244 alt="Interfaz"></td>
        <td><img src=https://github.com/user-attachments/assets/7c7565f3-c6c6-4972-9d16-dd915fb45fef alt="Ejemplo-uso-interfaz"></td>
    </tr>
</table>

Como se observa los 7 mensajes enviados desde el Arduino fueron recibidos de forma satisfactoria en la Raspberry Pi a través del puerto UART. A continuación se muestra un ejemplo de la salida en pantalla:

_Mensaje 1_: Hola mundo <br>
_Mensaje 2_: Equipo 4 <br>
_Mensaje 3_: Tania <br>
_Mensaje 4_: Jose <br>
_Mensaje 5_: Marcos <br>
_Mensaje 6_: Reto Mbot <br>
_Mensaje 7_: Utimo mensaje <br>

---
### Archivo generado
<table>
    <tr>
        <td><img src=https://github.com/user-attachments/assets/2ae0dc7f-5871-4e94-b37b-4f1f2af7d11f alt="Carpeta-archivo"></td>
        <td><img src=https://github.com/user-attachments/assets/c1b580ce-3d7c-49c0-bd66-da568d1eaf6f alt="Ejemplo-archivo"></td>
    </tr>
</table>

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
    <td><img src=img src=https://github.com/user-attachments/assets/7c7565f3-c6c6-4972-9d16-dd915fb45fef alt="Interfaz-obtenida"></td>
    <td>La interfaz obtenida coincide con la interfaz esperada en estructura y funcionamiento; sin embargo, se le realizaron algunas modificaciones estéticas en cuanto colores y tipografía.</td>
  </tr>
  <tr>
    <td>Archivo generado</td>
    <td><img src=https://github.com/user-attachments/assets/c1b580ce-3d7c-49c0-bd66-da568d1eaf6f alt="Interfaz-obtenida"></td>
    <td>Como se observa en el ejemplo del uso de la interfaz, el archivo solicitado por el usuario debe llamarse "hola.txt" y debe contener 10 líneas que digan "leehan". De este modo, como se observa en la imagen, la línea en blanco al final corresponde al salto de línea ('\n') utilizado en el archivo BackEnd de la interfaz, para asegurar que el texto a escribir se encuentre en líneas separadas y se conserven el número de líneas en el archivo indicado por el usuario.</td>
  </tr>
  <tr>
    <td>Número de vocales: 30</td>
    <td>Número de vocales: 30</td>
    <td>Como se puede observar, el número de vocales obtenido coincide con el esperado.</td>
  </tr>
  <tr>
    <td>Número de consonantes: 30</td>
    <td>Número de consonantes: 30</td>
    <td>Como se puede observar, el número de consonantes obtenido coincide con el esperado.</td>
  </tr>
</table>

---
### Definición de errores

Podemos ver que la transmisión de datos fue correcta; sin embargo, se consideraron posibles fuentes de error que podrían afectar la recepción, a continuación se muestran los siguientes:

- **Errores de sincronización UART:** si los baudios (baud rate)entre el emisor y receptor no coinciden, se generan errores de carácter ilegible (no sucedió en esta práctica, pero se contempló).
- **Ruido en la línea de transmisión:** Puede haber errores por interferencia en la intercomunicación, en este caso no se observaron errores provocados por interferencia, ya que se utilizó comunicación por USB.
- **Errores en el cableado:** se validó con pruebas individuales antes de la transmisión completa.

