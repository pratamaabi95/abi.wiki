<%@page contentType="text/html" pageEncoding="UTF-8"%>
<!DOCTYPE html>
<%@page import="java.sql.*" %>
<%
    Class.forName("sun.jdbc.odbc.JdbcOdbcDriver");
    String url = "jdbc:mysql://localhost:3306/qti";
    String user = "root";
    String password = "1234";
    Connection con = DriverManager.getConnection(url, user, password);
    Statement stmt = con.createStatement();
%>
e to the abi wiki!
