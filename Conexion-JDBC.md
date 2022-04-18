1. settins

![image](https://user-images.githubusercontent.com/53587040/163844369-a3810e24-e4a5-4919-8628-5b69433aec74.png)

add ignore
database navegator

2. wiew - tools  - browser
![image](https://user-images.githubusercontent.com/53587040/163844502-a268eafd-b65e-43c1-a3c8-3f5a9b7568c7.png)
postgresql
3.Establecer la conexion
![image](https://user-images.githubusercontent.com/53587040/163844651-438e428a-4242-4ffc-b0d6-2ab4bd2a4337.png)
![image](https://user-images.githubusercontent.com/53587040/163844914-6ca79665-8e37-453d-912e-d74fd8949b50.png)
en DB se visualizan las tablas
4. clase de conexionDB y establecer la conexion

**5. descargar el driver**
![image](https://user-images.githubusercontent.com/53587040/163849695-8228e04d-54f7-4c18-9ede-e692e3d18d1e.png)
https://codigoxules.org/conectar-postgresql-utilizando-driver-jdbc-java-postgresql-jdbc/
clic derecho - OPen modul settin

add driver postgre donde se descargo

![image](https://user-images.githubusercontent.com/53587040/163849938-3074d429-649d-4d3f-bd5d-045ee29de2e1.png)

crear la Class conexion DB

import java.sql.Connection;
import java.sql.DriverManager;

public class ConectarBD {

    public void connectDatabase() {
        try {
            // We register the PostgreSQL driver
            // Registramos el driver de PostgresSQL
            try {
                Class.forName("org.postgresql.Driver");
            } catch (ClassNotFoundException ex) {
                System.out.println("Error al registrar el driver de PostgreSQL: " + ex);
            }
            Connection connection = null;
            // Database connect
            // Conectamos con la base de datos
            connection = DriverManager.getConnection(
                    "jdbc:postgresql://free-tier14.aws-us-east-1.cockroachlabs.cloud:26257/wilted-ayeaye-943.defaultdb",
                    "sai", "krK0TdZqokc0fqahjqgY1Q");

            boolean valid = connection.isValid(50000);
            System.out.println(valid ? "TEST OK" : "TEST FAIL");
        } catch (java.sql.SQLException sqle) {
            System.out.println("Error: " + sqle);
        }
    }

    /**
     * Testing Java PostgreSQL connection with host and port
     * Probando la conexión en Java a PostgreSQL especificando el host y el puerto.
     */

    /**
     * Testing Java PostgreSQL connection with host and port
     * Probando la conexión en Java a PostgreSQL especificando el host y el puerto.
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        ConectarBD javaPostgreSQLBasic = new ConectarBD();
        javaPostgreSQLBasic.connectDatabase();

    }
}

**RUN** TEST OK