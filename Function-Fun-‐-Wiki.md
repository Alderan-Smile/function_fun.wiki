Dependencia Maven personal para facilitar el uso de funciones nuevas y antiguas.

## ¿Como usar?

Primero se debe agregar la dependencia al pom.xml

    <dependency>
        <groupId>io.github.alderan-smile</groupId>
        <artifactId>function_fun</artifactId>
        <version>0.0.1</version>
    </dependency>

Luego se debe importar la clase `FunctionFun` y se podrá usar las funciones que se encuentran en ella declarándola.

    import function_fun.DateAndTime.FunDate;
    public class Main {
        FunDate funDate = new FunDate();
    }