# FunDate
A continuación se presentan las funciones de la clase `FunDate`:

## StringToDate
Convierte una fecha String en un objeto Date.
Se le debe entregar el formato de la fecha según el string

    public static Date StringToDate(String pattern, String fechaHora)

Ejemplo:

    String fechaHora = "10/07/1994"
    String pattern = dd/MM/yyyy
    o
    String fechaHora = "07/10/1994"
    String pattern = MM/dd/yyyy

## DateToString
Convierte un objeto Date en un String.
Se le debe entregar el formato de salida en pattern.

    public static String DateToString(String pattern, Date fechaHora)

## DateSuma
Suma o resta una cantidad de tiempo a un objeto Date y lo mantiene como Date o convierte a String según sea necesario.
Se le debe entregar el formato de salida en pattern si lo quiere como String.

    public synchronized Date DateSuma(Date fechaHora, Integer day, Integer month, Integer year, Integer hour, Integer minute, Integer second)
    o
    public synchronized String DateSuma(String pattern, Date fechaHora, Integer day, Integer month, Integer year, Integer hour, Integer minute, Integer second)

## DateSumaMonth
Suma o resta los meses que quieras a un objeto Date y lo mantiene como Date o convierte a String según sea necesario.
Se le debe entregar el formato de salida en pattern si lo quiere como String.

    public synchronized Date DateSumaMonth(Date fechaHora, Integer month)
    o
    public synchronized String DateSumaMonth(String pattern, Date fechaHora, Integer month)

## DateSumaYear
Suma o resta los años que quieras a un objeto Date y lo mantiene como Date o convierte a String según sea necesario.
Se le debe entregar el formato de salida en pattern si lo quiere como String.

    public synchronized String DateSumaYear(String pattern, Date fechaHora, Integer year)
    o
    public synchronized Date DateSumaYear(Date fechaHora, Integer year)

## DateSumaHour
Suma o resta las horas que quieras a un objeto Date y lo mantiene como Date o convierte a String según sea necesario.
Se le debe entregar el formato de salida en pattern si lo quiere como String.

    public synchronized Date DateSumaHour(Date fechaHora, Integer horas)
    o
    public synchronized String DateSumaHour(String pattern, Date fechaHora, Integer horas)

## DateSumaDay
Suma o resta los días que quieras a un objeto Date y lo mantiene como Date o convierte a String según sea necesario.
Se le debe entregar el formato de salida en pattern si lo quiere como String.

    public synchronized String DateSumaDay(String pattern, Date fechaHora, Integer day)
    o
    public synchronized Date DateSumaDay(Date fechaHora, Integer day)