**Introducción**

En esta práctica se analizará el funcionamiento del puerto de comunicación I2C mediante el uso de una pantalla OLED. El objetivo principal es enviar desde la Raspberry mensajes preprogramados y uno desde la terminal, evaluando así la correcta implementación del protocolo I2C.

**¿Qué se va a hacer?**

Se realizará una interfaz de comunicación entre una Raspberry y una pantalla OLED utilizando el protocolo I2C. La pantalla deberá mostrar inicialmente el nombre de los integrantes del equipo. Además, se habilitará una función para que el usuario, pueda ingresar un mensaje personalizado de hasta 50 caracteres, el cual también se mostrará en pantalla.

**Herramientas que se emplearán**

- Raspberry Pi

- Pantalla OLED de 128x64 píxeles

- Duponts

**Elementos que garantizan los resultados esperados**

- El uso de librerías como `adafruit-circuitpython-ssd1306` garantizará la compatibilidad entre la Raspberry y la pantalla OLED

- La correcta conexión física y las herramientas de depuración en Python para asegurar la correcta comunicación entre los dispositivos

- La salida en tiempo real e impresión de mensajes personalizados, comprobando así la eficacia del sistema

**Metodología**

La solución se diseñó utilizando Python en la Raspberry, con una pantalla OLED conectada mediante protocolo I2C. Para facilitar el control del hardware, se utilizaron librerías especializadas como `adafruit-circuitpython-ssd1306`, `PIL` y `busio`.

El sistema implementado consiste en una función que muestra de forma secuencial los nombres de los integrantes del equipo en la pantalla OLED. Finalmente, el usuario puede introducir un mensaje personalizado, el cual también se visualiza en la pantalla.

El flujo de ejecución incluye las siguientes etapas:

- Se configura el bus I2C mediante la librería `busio` y se inicializa la pantalla OLED con las dimensiones correspondientes (128x64 píxeles)

- Se crea en memoria una imagen monocromática (modo `'1'`) del mismo tamaño que la pantalla, la cual funciona como buffer gráfico. En este espacio se renderizan los textos u otros elementos gráficos mediante la librería `ImageDraw`

- Se imprime en pantalla el nombre de cada integrante del equipo, con un intervalo de tiempo entre cada mensaje

- Se solicita al usuario un texto de máximo 50 caracteres, el cual es renderizado y mostrado en la pantalla OLED siguiendo el mismo procedimiento gráfico

Este diseño modular facilita el mantenimiento del código y permite futuras expansiones.

**Entradas**

- Nombres de los integrantes (predefinidos en el código)

- Entrada del usuario mediante teclado (`input()`), limitada a una cadena de texto simple

**Salidas**

- Visualización secuencial de los nombres en la pantalla OLED

- Impresión del mensaje proporcionado por el usuario

**Condiciones de operación del experimento**

- La pantalla OLED debe estar conectada correctamente a los pines I2C de la Raspberry

- La Raspberry debe tener acceso a las librerías necesarias

- Se deben respetar los límites de visualización (máximo 128x64 píxeles)

Con estas condiciones, aseguramos el correcto funcionamiento del sistema y se cumple el objetivo de comunicar eficazmente con el periférico mediante I2C.

**Resultados**

El objetivo principal del experimento fue establecer comunicación I2C entre la Raspberry y la pantalla OLED, y visualizar texto.

https://github.com/user-attachments/assets/12d34ef4-6668-41a2-9e7b-76758adc71a7

En general, el sistema cumplió con todos los parámetros funcionales establecidos para la prueba.

**Errores en la medición y su calibración**

Algunas veces, si el mensaje que se escribe es muy largo o muy corto, no queda bien centrado en la pantalla o se sale del espacio disponible. Esto no afecta el funcionamiento, pero puede dificultar la lectura. Para evitarlo, se podría agregar una función que centre el texto automáticamente o que corte lo que no cabe.

La letra que se usa por defecto (`ImageFont.load_default()`) solo incluye caracteres básicos, si se escriben símbolos especiales o letras con acento, es posible que no se vean bien. Para solucionar esto, se puede usar otro tipo de letra más completo, como una fuente TTF cargada desde el sistema.

Al momento de cambiar el texto en la pantalla, puede aparecer un pequeño parpadeo. Esto es normal en este tipo de pantallas, aunque se puede reducir si se mejora el código para que solo actualice lo necesario y no toda la pantalla completa.

**Condiciones del experimento**

El experimento se realizó bajo las siguientes condiciones:

- Raspberry conectada a la pantalla OLED de 128x64 píxeles mediante interfaz I2C. Se usaron los pines SCL y SDA estándar.

- Python 3 con las librerías `adafruit-circuitpython-ssd1306`, `busio`, `PIL` y `ImageDraw`.

- Acceso al sistema mediante entorno gráfico remoto (VNC) y ejecución desde terminal de la Raspberry Pi.

- La pantalla fue alimentada directamente desde el pin 5V de la Raspberry.

**Conclusiones**

Para que la práctica funcionara bien, fue muy importante que la conexión entre la Raspberry y la pantalla OLED a través del puerto I2C estuviera bien hecha. También fue necesario instalar correctamente las librerías que se usaron para poder mostrar texto en la pantalla.

El programa que se creó cumplió con lo que se pedía: mostrar los nombres de los integrantes del equipo y permitir que el usuario escribiera un mensaje personalizado. Esto demostró que la pantalla recibió bien la información y que el sistema funcionó como se esperaba.

Los puntos más importantes que ayudaron a obtener buenos resultados fueron:

- Que el código borrara y actualizara bien la pantalla.

- Que se usaran pausas entre cada mensaje para que se pudiera leer bien lo que aparecía.

- Que primero se dibujara el texto en memoria y luego se enviara todo junto a la pantalla.

De acuerdo con lo que se observó durante la práctica, se podrían hacer algunas mejoras:

- Usar una fuente de letra que permita ver bien acentos o símbolos especiales

- Agregar una función para centrar el texto automáticamente o cortar lo que no quepa

- Cambiar el código para que la pantalla no parpadee tanto al actualizar

En resumen, la práctica se realizó con éxito, se lograron los objetivos y se comprendió cómo se comunica la Raspberry Pi con una pantalla OLED usando I2C.

**Anexo**

      #Actividad I2C

      from board import SCL, SDA
      import busio
      from PIL import Image, ImageDraw, ImageFont
      import adafruit_ssd1306
      import time
      i2c = busio.I2C(SCL, SDA)
      disp = adafruit_ssd1306.SSD1306_I2C(128, 64, i2c)
      disp.fill(0)
      disp.show()
      width = disp.width
      height = disp.height


      def imprimeNombres():
          image = Image.new('1', (width, height))
          draw = ImageDraw.Draw(image)
          font = ImageFont.load_default()
          draw.rectangle((200,200,width,height), outline=300, fill=270)
    
          time.sleep(2)
          draw.text((20, 25), 'Antonio', font=font, fill=270)
          disp.image(image)
          disp.show()
    
          image = Image.new('1', (width, height))
          draw = ImageDraw.Draw(image)
          font = ImageFont.load_default()
          draw.rectangle((200,200,width,height), outline=300, fill=270)
    
          time.sleep(2)
          draw.text((20, 25), 'Josue', font=font, fill=270)
          disp.image(image)
          disp.show()
    
          image = Image.new('1', (width, height))
          draw = ImageDraw.Draw(image)
          font = ImageFont.load_default()
          draw.rectangle((200,200,width,height), outline=300, fill=270)
    
          time.sleep(2)
          draw.text((20, 25), 'Omar', font=font, fill=270)
          disp.image(image)
          disp.show()
          print("Dame un nombre")
          name=str(input())
          image = Image.new('1', (width, height))
          draw = ImageDraw.Draw(image)
          font = ImageFont.load_default()
          draw.rectangle((200,200,width,height), outline=300, fill=270)
    
          time.sleep(2)
          draw.text((20, 25), name, font=font, fill=270)
          disp.image(image)
          disp.show()

      imprimeNombres()
