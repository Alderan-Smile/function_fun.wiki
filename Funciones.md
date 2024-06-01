# FunDate
A continuación se presentan las funciones de la clase `FunDate`:

## StringToDate
Convierte una fecha String en un objeto Date.
Se le debe entregar el formato de la fecha segun el string

`public static Date StringToDate(String pattern, String fechaHora)`

Ejemplo:
<br>`String fechaHora = "10/07/1994"`
<br>`String pattern = dd/MM/yyyy`
<br>o
<br>`String fechaHora = "07/10/1994"`
<br>`String pattern = MM/dd/yyyy`

## DateToString
Convierte un objeto Date en un String.
<br>Se le debe entregar el formato de salida en pattern.

`public static String DateToString(String pattern, Date fechaHora)`

## DateSuma
Suma o resta una cantidad de tiempo a un objeto Date y lo mantiene como Date o convierte a String según sea necesario.
<br>Se le debe entregar el formato de salida en pattern si lo quiere como String.

`public synchronized Date DateSuma(Date fechaHora, Integer day, Integer month, Integer year, Integer hour, Integer minute, Integer second)`
<br>o
<br>`public synchronized String DateSuma(String pattern, Date fechaHora, Integer day, Integer month, Integer year, Integer hour, Integer minute, Integer second)`

## DateSumaMonth
Suma o resta los meses que quieras a un objeto Date y lo mantiene como Date o convierte a String según sea necesario.
<br>Se le debe entregar el formato de salida en pattern si lo quiere como String.

`public synchronized Date DateSumaMonth(Date fechaHora, Integer month)`
<br>o
<br>`public synchronized String DateSumaMonth(String pattern, Date fechaHora, Integer month)`

## DateSumaYear
Suma o resta los años que quieras a un objeto Date y lo mantiene como Date o convierte a String según sea necesario.
<br>Se le debe entregar el formato de salida en pattern si lo quiere como String.

`public synchronized String DateSumaYear(String pattern, Date fechaHora, Integer year)`
<br>o
<br>`public synchronized Date DateSumaYear(Date fechaHora, Integer year)`

## DateSumaHour
Suma o resta las horas que quieras a un objeto Date y lo mantiene como Date o convierte a String según sea necesario.
<br>Se le debe entregar el formato de salida en pattern si lo quiere como String.

`public synchronized Date DateSumaHour(Date fechaHora, Integer horas)`
<br>o
<br>`public synchronized String DateSumaHour(String pattern, Date fechaHora, Integer horas)`

## DateSumaDay
Suma o resta los dias que quieras a un objeto Date y lo mantiene como Date o convierte a String según sea necesario.
<br>Se le debe entregar el formato de salida en pattern si lo quiere como String.

`public synchronized String DateSumaDay(String pattern, Date fechaHora, Integer day)`
<br>o
<br>`public synchronized Date DateSumaDay(Date fechaHora, Integer day)`

# FunValInt
A continuación se presentan las funciones de la clase `FunValInt`:

## IntegerValidador
Valida que el objeto Integer no venga null y en caso contrario lo iguala a 0.

`public int IntegerValidador(Integer numero)`

# FunValDate
A continuación se presentan las funciones de la clase `FunValDate`:

## DateValidador
Valida que el objeto Integer no venga null y en caso contrario lo iguala a 0.

`public Date DateValidador(Date fechaHora)`

# FunValStr
A continuación se presentan las funciones de la clase `FunValStr`:

## StringValidador
Valida que el objeto Integer no venga null y en caso contrario lo iguala a 0.

`public String StringValidador(String texto)`