# Librería lcd para MicroPython

Esta librería permite hacer uso de una pantalla lcd 16x2, en MicroPython. Esta adaptada, para el uso de tarjetas que utilicen el ESP32, del repositorio [micropython-lcd](https://github.com/wjdp/micropython-lcd).

## Uso

Lo primero es cargar el modulo ``lcd.py``. Si no sabes como hacerlo, [aquí](https://github.com/Fabeltranm/esp32-sigfox/wiki/Uso-de-Adafruit-ampy) esta explicado.

Las conexiones se muestran a continuación:

|Pin |Code    |Description         |Do what with it                          |
|----|--------|--------------------|-----------------------------------------|
|1   |VSS     |GND                 |A tierra                                 |
|2   |VDD     |+5V                 |Alimentación 5V                          |
|3   |V0      |Contrast (0-5V)*    |Contraste                                |
|4   |RS      |Register select     |Conectado a la tarjeta, 0 en el arreglo  |
|5   |R/W     |Read/write          |A tierra                                 |
|6   |E       |Enable              |Conectado a la tarjeta, 1 en el arreglo  |
|7   |DB0     |Data Bit 0          | Sin usar                                |
|8   |DB1     |Data Bit 1          |Sin usar                                 |
|9   |DB2     |Data Bit 2          |Sin usar                                 |
|10  |DB3     |Data Bit 3          |Sin usar                                 |
|11  |DB4     |Data Bit 4          |Conectado a la tarjeta, 2 en el arreglo  |
|12  |DB5     |Data Bit 5          |Conectado a la tarjeta, 3 en el arreglo  |
|13  |DB6     |Data Bit 6          |Conectado a la tarjeta, 4 en el arreglo  |
|14  |DB7     |Data Bit 7          |Conectado a la tarjeta, 5 en el arreglo  |
|15  |A       |Backlight +someV    | Alimentación del backlight              |
|16  |K       |Backlight GND       | A tierra                                |

Para asignar los pines que usará la pantalla LCD de la tarjeta, utilizamos el atributo PINS. El siguiente es un pequeño ejemplo en el que se muestra en la pantalla el mensaje "Hola a todos".

```python
from lcd import  HD44780

lcd = HD44780()
lcd.PINS = [32, 33, 16, 17, 4, 21]
lcd.init()

lcd.set_line(0)
lcd.set_string("Hola a")
lcd.set_line(1)
lcd.set_string("todos")
```