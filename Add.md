<%@page contentType="text/html" pageEncoding="UTF-8"%>
<!DOCTYPE html>
<%@include file="connection.jsp" %>
<html>
    <head>
        <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
        <title>Add User Page</title>
    </head>
    <body>
        <nav id="nav">
            <ul>
                <li class="active"><a href="index.jsp">Homepage</a></li>
                <li><a href="search.jsp">List User</a></li>
                <li><a href="adduser.jsp">Add User</a></li>
            </ul>
	</nav>
        <form method="post"> 
        <table border="2">
            <tr>
                <td>UserName </td>
                <td> : </td>
                <td><input type="text" name="username" value="" size="30" /></td>
            </tr>
            <tr>
                <td>Password </td>
                <td> : </td>
                <td><input type="text" name="password" value="" size="20" /></td>
            </tr>  
            <tr>
                <td>Fullname </td>
                <td> : </td>
                <td><input type="text" name="fullname" value="" size="30" /></td>
            </tr>
            <tr>
                <td>City </td>
                <td> : </td>
                <td><input type="text" name="city" value="" size="20" /></td>
            </tr>
            <tr>
                <td>Status </td>
                <td> : </td>
                <td><input type="text" name="status" value="" size="20" /></td>
            </tr>
            <td>                    
                    <input type="submit" name="Tambah" />
                    <%
                    String username=request.getParameter("username");
                    String pass=request.getParameter("password");
                    String fullname=request.getParameter("fullname");
                    String city=request.getParameter("city");
                    String status=request.getParameter("status");
                                        
                    if(username==null){}
                    else{
                        
                        PreparedStatement pstatement = null;
                        Class.forName("com.mysql.jdbc.Driver").newInstance();
                        int updateQuery = 0;
                        
                        con = DriverManager.getConnection("jdbc:mysql://localhost:3306/qti","root","1234");
                        String queryString = "INSERT INTO user VALUES (?, ?, ?, ?, ?)";
                        pstatement = con.prepareStatement(queryString);
                        pstatement.setString(1, username);
                        pstatement.setString(2, pass);
                        pstatement.setString(3, fullname);
                        pstatement.setString(4, city);
                        pstatement.setString(5, status);
                                                
                        updateQuery = pstatement.executeUpdate();
                    }
                    %>
                </td>
        </table>
        </form>
    </body>
</html>
