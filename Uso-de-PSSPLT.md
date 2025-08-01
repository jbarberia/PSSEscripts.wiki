Se recomienda usar la función ECHO para grabar los comandos una vez y luego cambiar el nombre del archivo por el argumento %1%.

```
MENU,OFF      /* FORCE MENU TO CORRECT STATUS
CHNF
%1%
RANG
1
0
POPT
14
1

SLCT
    9
0.0000 1.2000
   10
0.0000 1.2000
   11
0.0000 1.2000
   13
0.0000 1.2000
   14
0.0000 1.2000
0
PLOT
TENSIONES EN EL AREA
30
STOP
@END
```

Los parametros de la impresión como colores y grosores de líneas se encuentran en C:\Program Files (x86)\PTI\PSSE34\PSSPRM\PARMPW.DAT

```
DEFINE_COLOR 10 = 31,119,180
DEFINE_COLOR 11 = 255,127,14
DEFINE_COLOR 12 = 44,160,44
DEFINE_COLOR 13 = 214,39,40
DEFINE_COLOR 14 = 148,103,189
DEFINE_COLOR 15 = 140,86,75
DEFINE_COLOR 16 = 227,119,194

COLOR_MAP = 1,1,10,11,12,13,14,15
NUMBER_OF_PENS = 16
LINE_WIDTHS = 1
FLAG = WHITE
```


