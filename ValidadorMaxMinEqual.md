# FunValMMEDate
A continuacion se presentan las funciones de la clase `FunValMMEDate`:

## valFechaMax
Esta funcion que entrega un boolean, permite obtener la diferencia de dias entre una fecha inicial y una fecha final comparandolo con una cantidad de dias maxima que no puede pasar. En caso de que la diferencia sea mayor a los dias maximos devolvera un false, en caso contrario que la diferencia sea menor o igual a los dias maximos devolvera un true.
<br>Esta funcion tiene 2 versiones, una en la que se entregan las fechas como Date y otra en la que se entregan las fechas como String con un pattern con el formato de las fechas entregadas.

    public boolean valFechaMax(Date fechaIni, Date fechaFin, Integer diasMax)

o

    public boolean valFechaMax(String fechaIni, String fechaFin, String pattern, Integer diasMax)

## valFechaMin
Esta funcion que entrega un boolean, permite obtener la diferencia de dias entre una fecha inicial y una fecha final comparandolo con una cantidad de dias minimo que no puede pasar. En caso de que la diferencia sea menor a los dias minimos devolvera un false, en caso contrario que la diferencia sea mayor o igual a los dias maximos devolvera un true.
<br>Esta funcion tiene 2 versiones, una en la que se entregan las fechas como Date y otra en la que se entregan las fechas como String con un pattern con el formato de las fechas entregadas.

    public boolean valFechaMin(Date fechaIni, Date fechaFin, Integer diasMin)

o

    public boolean valFechaMin(String fechaIni, String fechaFin, String pattern, Integer diasMin)

## valFechaEqual
Esta funcion que entrega un boolean, permite obtener la diferencia de dias entre una fecha inicial y una fecha final y verificar que estas sean iguales comparandolo con una cantidad de dias igual a 0 . En caso de que la diferencia sea igual a 0 devolvera un true, en caso contrario que la diferencia sea distinto a 0 devolvera un false.
<br>Esta funcion tiene 2 versiones, una en la que se entregan las fechas como Date y otra en la que se entregan las fechas como String con un pattern con el formato de las fechas entregadas.

    public boolean valFechaEqual(Date fechaIni, Date fechaFin)

o

    public boolean valFechaEqual(String fechaIni, String fechaFin, String pattern)