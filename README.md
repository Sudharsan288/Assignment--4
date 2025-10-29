import java.sql.*;
import java.io.*;

public class ExportCSV {
    public static void main(String[] args) throws Exception {
        Connection con = DriverManager.getConnection(
            "jdbc:mysql://localhost:3306/testdb", "root", "password");
        Statement st = con.createStatement();
        ResultSet rs = st.executeQuery("SELECT * FROM students");

        BufferedWriter bw = new BufferedWriter(new FileWriter("students.csv"));
        ResultSetMetaData md = rs.getMetaData();
        int cols = md.getColumnCount();

        // Write header
        for (int i = 1; i <= cols; i++) {
            bw.write(md.getColumnName(i) + (i < cols ? "," : ""));
        }
        bw.newLine();

        // Write data rows
        while (rs.next()) {
            for (int i = 1; i <= cols; i++) {
                bw.write(rs.getString(i) + (i < cols ? "," : ""));
            }
            bw.newLine();
        }

        bw.close();
        con.close();
        System.out.println("Data exported to students.csv");
    }
}



//To create sample database
CREATE DATABASE testdb;
USE testdb;

CREATE TABLE students (
  id INT PRIMARY KEY AUTO_INCREMENT,
  name VARCHAR(50),
  age INT
);

INSERT INTO students (name, age) VALUES
('Arjun', 20),
('Meera', 21),
('Ravi', 19);
