<%@page contentType="text/html" pageEncoding="UTF-8"%>
<!DOCTYPE html>
<%@include file="connection.jsp" %>
<% ResultSet rs = stmt.executeQuery("select * from user");%>
<html>
    <head>
        <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
        <title>Page Data User</title>
    </head>
    <body>
        
        <nav id="nav">
            <ul>
                <li class="active"><a href="index.jsp">Homepage</a></li>
                <li><a href="search.jsp">List User</a></li>
                <li><a href="adduser.jsp">Add User</a></li>
            </ul>
	</nav>
        <h1>Data User</h1>
        <table border="1">
            <tr>
                <td>Username</td><td>Password</td><td>Fullname</td><td>City</td><td>Status</td>
            </tr>
            <%
                while (rs.next())
                {
                    String username = rs.getString(1);
                    String pass = rs.getString(2);
                    String FullN = rs.getString(3);
                    String city = rs.getString(4);
                    String status = rs.getString(5);
                
            %>
            <tr>
                <td><%=username%></td>
                <td><%=pass%></td>
                <td><%=FullN%></td>
                <td><%=city%></td>
                <td><%=status%></td>
            </tr>
            <%
                }
            %>
        </table>
    </body>
</html>