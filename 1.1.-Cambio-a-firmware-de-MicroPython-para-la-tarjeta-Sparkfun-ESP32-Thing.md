En esta pagina se va a describir el proceso de configuración del firmware de MicroPython para la tarjeta ESP32 Thing de Sparkfun, además de como subir módulos de MicroPython para que sean ejecutados.

## Driver del FT232RL
Para poder comunicarnos con la tarjeta necesitaremos el driver del conversor serial-USB que tiene la ESP32 Thing. El conversor es el FT232RL y los driver se pueden encontrar [aquí](http://www.ftdichip.com/Drivers/VCP.htm).

Para verificar que estamos reconociendo la tarjeta en la terminal ejecutamos:

`ls /dev/tty*`

Deberíamos ver una salida similar a esta:

MacOs: `/dev/tty.usbserial-DN02MUW0`

Linux: `ttyUSB0`

## Herramientas
Para continuar es necesario tener instalado las siguientes herramientas:
* Python v3.6.x
* esptool
* Adafuit-ampy

## Instalación esptool
Para la instalación ejecutamos el siguiente comando:
`pip3 install esptool`

* Para más información puedes visitar este [repositorio](https://github.com/espressif/esptool)

## Instalación Adafruit-ampy
Para la instalación ejecutamos el siguiente comando:
`pip3 install adafruit-ampy`

* Para más información puedes visitar este [repositorio](https://github.com/adafruit/ampy)

## Configuración del firmware de MicroPython
###  Eliminar el firmware por defecto
Antes de instalar el firmware de MicroPython, es necesario eliminar el firmware que ya viene por defecto. Para esto, vamos a hacer uso de la herramienta esptool. Ejecutamos el siguiente comando en la terminal:

`esptool.py --chip esp32 erase_flash` 

Obteniendo una salida similar a esta:

```txt
$ esptool.py --chip esp32 erase_flash
esptool.py v2.2
Connecting........___
Chip is ESP32D0WDQ6 (revision 1)
Uploading stub...
Running stub...
Stub running...
Erasing flash (this may take a while)...
Chip erase completed successfully in 4.6s
Hard resetting...
```

### Instalación del firmware de MicroPython
Ahora que ya eliminamos el firmware anterior, podemos instalar el que necesitamos. En la pagina de [MicroPython](https://micropython.org/download) podemos encontrar lo que necesitamos. Vamos a la parte de Firmware for ESP32 boards y descargamos el archivo esp32-20180626-v1.9.4-204-gb9ec6037.bin (o el que tenga nombre similar).

Con esto nos situamos en la carpeta que contenga este archivo y ejecutamos el siguiente comando:

`esptool.py --chip esp32 --port /dev/tty.usbserial-DN02MUW0 write_flash -z 0x1000 esp32-20180624-v1.9.4-199-g6fc84a74.bin `

Al hacerlo obtendremos una salida similar a esta:
```txt
$ esptool.py --chip esp32 --port /dev/tty.usbserial-DN02MUW0 write_flash -z 0x1000 esp32-20180624-v1.9.4-199-g6fc84a74.bin
esptool.py v2.2
Connecting........_
Chip is ESP32DN02MUW0 (revision 1)
Uploading stub...
Running stub...
Stub running...
Configuring flash size...
Auto-detected Flash size: 4MB
Compressed 936288 bytes to 587495...
Wrote 936288 bytes (587495 compressed) at 0x00001000 in 51.7 seconds (effective 144.8 kbit/s)...
Hash of data verified.

Leaving...
Hard resetting...
```
Con esto ya tendriamos el ESP32 Thing listo para utilizar MicroPython.

## Verificación
Para probar si el proceso se hizo correctamente podemos probar con un terminal serial. En este caso se usará screen que es el que tiene MacOs.

Ejecutamos: `screen /dev/tty.usbserial-DN02MUW0 115200`

Obtendremos la siguiente salida:
```txt
$ screen /dev/tty.SLAB_USBtoUART 115200

>>> 
```
Desde aquí ya podremos ejecutar comandos de MicroPython para que los ejecute la tarjeta. Por ejemplo:

```python
>>> import machine
>>> led = machine.Pin(5, machine.Pin.OUT)
>>> led(1)
>>> led(0)
```
Con esto haremos que el led que trae la tarjeta, que esta en el pin 5, se encienda y se apague.

Para obtener ayuda utilizamos `help()`

```txt
>>> help()
Welcome to MicroPython on the ESP32!

For generic online docs please visit http://docs.micropython.org/

For access to the hardware use the 'machine' module:

import machine
pin12 = machine.Pin(12, machine.Pin.OUT)
pin12.value(1)
pin13 = machine.Pin(13, machine.Pin.IN, machine.Pin.PULL_UP)
print(pin13.value())
i2c = machine.I2C(scl=machine.Pin(21), sda=machine.Pin(22))
i2c.scan()
i2c.writeto(addr, b'1234')
i2c.readfrom(addr, 4)

Basic WiFi configuration:

import network
sta_if = network.WLAN(network.STA_IF); sta_if.active(True)
sta_if.scan()                             # Scan for available access points
sta_if.connect("<AP_name>", "<password>") # Connect to an AP
sta_if.isconnected()                      # Check for successful connection

Control commands:
  CTRL-A        -- on a blank line, enter raw REPL mode
  CTRL-B        -- on a blank line, enter normal REPL mode
  CTRL-C        -- interrupt a running program
  CTRL-D        -- on a blank line, do a soft reset of the board
  CTRL-E        -- on a blank line, enter paste mode

For further help on a specific object, type help(obj)
For a list of available modules, type help('modules')
```

## Subir modulos de MicroPython a la tarjeta
Con lo anterior lo que hacemos es decirle que hacer a la tarjeta en el momento, pero si lo que queremos es subirle un modulo para que se ejecute por si solo, hacemos los siguiente.

Principalmente debemos manejar dos archivos: boot.py y main.py. En el caso de boot.py es el que se ejecuta al encenderse el dispositivo. Y main.py es el que se ejecuta inmediatamente después de ejecutarse boot.py. Tambien podemos tener modulos diferentes a estos y llamarlos normalmente.

Para subir un modulo vamos a utilizar Adafriut-ampy.

```txt
$ ampy --help
Usage: ampy [OPTIONS] COMMAND [ARGS]...

  ampy - Adafruit MicroPython Tool

  Ampy is a tool to control MicroPython boards over a serial connection.
  Using ampy you can manipulate files on the board's internal filesystem and
  even run scripts.

Options:
  -p, --port PORT    Name of serial port for connected board.  Can optionally
                     specify with AMPY_PORT environemnt variable.  [required]
  -b, --baud BAUD    Baud rate for the serial connection (default 115200).
                     Can optionally specify with AMPY_BAUD environment
                     variable.
  -d, --delay DELAY  Delay in seconds before entering RAW MODE (default 0).
                     Can optionally specify with AMPY_DELAY environment
                     variable.
  --version          Show the version and exit.
  --help             Show this message and exit.

Commands:
  get    Retrieve a file from the board.
  ls     List contents of a directory on the board.
  mkdir  Create a directory on the board.
  put    Put a file or folder and its contents on the...
  reset  Perform soft reset/reboot of the board.
  rm     Remove a file from the board.
  rmdir  Forcefully remove a folder and all its...
  run    Run a script and print its output.
```
Con esto podremos subir modulos(put), leer modulos(get), conocer el contenidos de la tarjeta(ls) y otras más.

Si lo que queremos es subir un modulo ejecutamos:
`ampy -p /dev/tty.usbserial-DN02MUW0 put boot.py`
Con esto ya tendremos el modulo en la tarjeta y al reiniciarla se ejecutará.
