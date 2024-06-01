# FunDate
A continuación se presentan las funciones de la clase `FunDate`:

## StringToDate
Convierte un String en un objeto Date.

`public static Date StringToDate(String pattern, String fechaHora)`

## DateToString
Convierte un objeto Date en un String.

`public static String DateToString(String pattern, Date fechaHora)`

## DateSuma
Suma o resta una cantidad de tiempo a un objeto Date y lo mantiene como Date o convierte a String según sea necesario.

`public synchronized Date DateSuma(Date fechaHora, Integer day, Integer month, Integer year, Integer hour, Integer minute, Integer second)`
<br>o
<br>`public synchronized String DateSuma(String pattern, Date fechaHora, Integer day, Integer month, Integer year, Integer hour, Integer minute, Integer second)`

## DateSumaMonth
Suma o resta los meses que quieras a un objeto Date y lo mantiene como Date o convierte a String según sea necesario.

`public synchronized Date DateSumaMonth(Date fechaHora, Integer month)`
<br>o
<br>`public synchronized String DateSumaMonth(String pattern, Date fechaHora, Integer month)`

## DateSumaYear
Suma o resta los años que quieras a un objeto Date y lo mantiene como Date o convierte a String según sea necesario.

`public synchronized String DateSumaYear(String pattern, Date fechaHora, Integer year)`
<br>o
<br>`public synchronized Date DateSumaYear(Date fechaHora, Integer year)`

## DateSumaHour
Suma o resta las horas que quieras a un objeto Date y lo mantiene como Date o convierte a String según sea necesario.

`public synchronized Date DateSumaHour(Date fechaHora, Integer horas)`
<br>o
<br>`public synchronized String DateSumaHour(String pattern, Date fechaHora, Integer horas)`

## DateSumaDay
Suma o resta los dias que quieras a un objeto Date y lo mantiene como Date o convierte a String según sea necesario.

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