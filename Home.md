Welcome to the new-JDBC wiki!
package com.telcoma.jdbc;


import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.Statement;


//This is the example of JDBC


public class JdbcExample{

   public static void main(String[] args) {
      try{
       Class.forName("com.mysql.jdbc.Driver");
       Connection connection = DriverManager.getConnection("jdbc:mysql://localhost:3306/telcoma", "root", "");
       PreparedStament ps=connection.prepareStatement("insert into customer values(?,?,?,?)");
       ps.setInt(1,3);
       ps.setString(2, "AKT");
       ps.setInt(3, 30);
       ps.setInt(4, 1800);

       ps.executeUpdate();
       

System.out.println("Table created Successfully.........");
}catch(Exception exception){
     System.out.println(exception.getMessage());

}
}
}