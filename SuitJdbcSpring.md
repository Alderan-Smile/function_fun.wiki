# AnnotationsJdbcSpring.TableName
A continuación, se presentan las funcionalidad de la clase `TableName`:
Esta clase funciona como una anotación sobre el nombre de la clase para darle el nombre de la tabla, esta funcionalidad complementaria obligatoria es para poder usar correctamente las funciones de la SuitJdbcSpring.
Ejemplo:

    @Data
    @TableName("MY_TABLE_NAME")
    public class MyModel{

        private FirstKey firstkey;
        private String secondVariable;

    }

Y

    @Data
    public class FirstKey{

        private String firstVariable
        private Integer thirtVariable
    }

# AnnotationsJdbcSpring.PrimaryKey
A continuación, se presentan las funcionalidad de la clase `PrimaryKey`:
Esta clase funciona como una anotación sobre la declaración de clase para PrimaryKey para darle el nombre de las columnas de una tabla, esta funcionalidad complementaria obligatoria es para poder usar correctamente las funciones de la SuitJdbcSpring.
Observación: el uso de una clase que actué como primary key es obligatorio ya que la sentencia update la usa para poder identificar/filtrar los datos y poder actualizar.
Ejemplo:

    @Data
    @TableName("MY_TABLE_NAME")
    public class MyModel{

        @PrimaryKey
        private FirstKey firstkey;
        private String secondVariable;

    }

Y

    @Data
    public class FirstKey{

        private String firstVariable
        private Integer thirtVariable
    }

# AnnotationsJdbcSpring.ColumnName
A continuación, se presentan las funcionalidad de la clase `ColumnName`:
Esta clase funciona como una anotación sobre las variables para darle el nombre de las columnas de una tabla, esta funcionalidad complementaria obligatoria es para poder usar correctamente las funciones de la SuitJdbcSpring.
Ejemplo:

    @Data
    @TableName("MY_TABLE_NAME")
    public class MyModel{

        @PrimaryKey
        private FirstKey firstkey;
        @ColumnName("SECOND_VARIABLE")
        private String secondVariable;

    }

Y

    @Data
    public class FirstKey{

        @ColumnName("FIRST_VARIABLE")
        private String firstVariable
        @ColumnName("THIRT_VARIABLE")
        private Integer thirtVariable
    }

# FunJdbcSpringSave
A continuacion se presenta la interface `FunJdbcSpringSave` la cual contiene la declacacion de las funciones:

    <T, R> void save(T obj)

y

    <T> void saveAll(List<T> list)

Para usar se debe hacer bajo el siguiente ejemplo:

    public interface MyRepository extends FunJdbcSpringSave{

        List<MyModel> getModel();
    }

# impl.FunJdbcSpringSaveImpl
A continuacion se presenta la clase `FunJdbcSpringSaveImpl` la cual contiene la funcionalidades de las declaraciones anteriores de `FunJdbcSpringSave`, y para usar se debe hacer bajo el siguiente ejemplo:

    public class MyRepositoryImpl extends FunJdbcSpringSaveImpl implements MyRepository {

        private JdbcTemplate jdbcTemplate;

        public MyRepositoryImpl (@Qualifier("data-base-connection") DataSource dataSource){
            super(new JdbcTemplate(dataSource));
        }

        @Override
        List<MyModel> getModel() {
            // resto de codigo que deba o quiera usar.
        }
    }

De esta manera podra usar sin problema las funciones `MyRepository.save(MyModel myModel, FirstKey firstKey)` y `MyRepository.saveAll(List<MyModel> myModelList)` donde sea que declare su repositorio.