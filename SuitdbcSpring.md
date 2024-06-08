# AnnotationsJdbcSpring.TableName
A continuación, se presentan las funcionalidad de la clase `TableName`:
<br><br>Esta clase funciona como una anotación sobre el nombre de la clase para darle el nombre de la tabla, esta funcionalidad complementaria obligatoria es para poder usar correctamente las funciones de la SuitJdbcSpring.
<br>Ejemplo:

<br><br>`@Data`
<br>`@TableName("MY_TABLE_NAME")`
<br>`public class MyModel{`

<br>`private FirstKey firstkey;`
<br>`private String secondVariable;`

<br>`}`

# AnnotationsJdbcSpring.PrimaryKey
A continuación, se presentan las funcionalidad de la clase `PrimaryKey`:
<br><br>Esta clase funciona como una anotación sobre las variables para darle el nombre de las columnas de una tabla, esta funcionalidad complementaria obligatoria es para poder usar correctamente las funciones de la SuitJdbcSpring.
<br>Ejemplo:

<br><br>`@Data`
<br>`@TableName("MY_TABLE_NAME")`
<br>`public class MyModel{`

<br>`@PrimaryKey`
<br>`private FirstKey firstkey;`
<br>`private String secondVariable;`

<br>`}`

# AnnotationsJdbcSpring.ColumnName
A continuación, se presentan las funcionalidad de la clase `ColumnName`:
<br><br>Esta clase funciona como una anotación sobre las variables para darle el nombre de las columnas de una tabla, esta funcionalidad complementaria obligatoria es para poder usar correctamente las funciones de la SuitJdbcSpring.
<br>Ejemplo:

<br><br>`@Data`
<br>`@TableName("MY_TABLE_NAME")`
<br>`public class MyModel{`

<br>`@PrimaryKey`
<br>`private FirstKey firstkey;`
<br>`@ColumnName("SECOND_VARIABLE")`
<br>`private String secondVariable;`

<br>`}`