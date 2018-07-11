En esta pagina se explica el uso de ampy, para el uso de las tarjetas que utilizan el ESP32.

* Si esta usando la tarjeta Spurkfun ESP32 Thing, debes de cargar primero el firmware de MicroPython. Para ello visita [esta](https://github.com/Fabeltranm/esp32-sigfox/wiki/Config-ESP32-MicroPython) pagina.

# Instalación Adafruit-ampy
Para la instalación ejecutamos el siguiente comando:
`pip3 install adafruit-ampy`

# Comandos
Si ejecutamos ``ampy --help`` nos arrojara los comandos disponibles de la herramienta.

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



* ## get
Con ``get`` podremos cargar archivos, carpetas y módulos de MicroPython a nuestra tarjeta.

### Archivo o modulo:
``ampy -p /dev/tty.usbserial-DN02MUW0 put boot.py``

Con esto habremos cargado el modulo ``boot.py`` a la raíz de la tarjeta.

### Carpeta:

``ampy -p /dev/tty.usbserial-DN02MUW0 put lib/``

Con esto habremos cargado la carpeta ``lib``, y su contenido, a la tarjeta.

### Archivo o modulo a una carpeta dentro de la tarjeta:

``ampy -p /dev/tty.usbserial-DN02MUW0 put main.py /Test/main.py``

Con esto habremos cargado el modulo ``main.py`` a la carpeta Test, dentro de la tarjeta.


* ## ls
Con ``ls``podremos visualizar el contenido de la tarjeta, incluyendo el contenido de las carpetas que estén almacenadas.

### Raiz de la tarjeta:

``ampy -p /dev/tty.usbserial-DN02MUW0 ls``

Con esto nos mostrara el contenido de la tarjeta de una forma similar a la siguiente:
```txt
$ ampy -p /dev/tty.usbserial-DN02MUW0 ls
boot.py
Test
```

### Carpeta almacenada en la tarjeta

``ampy -p /dev/tty.usbserial-DN02MUW0 ls /Test``

Con esto nos mostrara el contenido de la carpeta Test.

``ampy -p /dev/tty.usbserial-DN02MUW0 ls /Test/archivos``

Con esto nos mostrara el contenido de la carpeta archivos, contenida en Test.

* ## rm
Con ``rm`` podremos eliminar archivos o carpetas vacías, de nuestra tarjeta.

``ampy -p /dev/tty.usbserial-DN02MUW0 rm boot.py``

Elimina el modulo boot.py de la tarjeta.

* ## rmdir
Con ``rmdir`` podemos eliminar carpetas, que no estén vacías, junto con todo su contenido.

``ampy -p /dev/tty.usbserial-DN02MUW0 rmdir Test``

Elimina la carpeta Test, y su contenido, de la tarjeta.

* ## mkdir
Con ``mdir``creamos una carpeta en la tarjeta, o en una carpeta que ya esté en la tarjeta.

``ampy -p /dev/tty.usbserial-DN02MUW0 mkdir Test``

Con esto se crea la carpeta Test en la raíz de la tarjeta.

``ampy -p /dev/tty.usbserial-DN02MUW0 mkdir /Test/datos``

Con esto se crea la carpeta datos, dentro de la carpeta Test, en la tarjeta.
