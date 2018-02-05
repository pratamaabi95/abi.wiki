<%@page contentType="text/html" pageEncoding="UTF-8"%>
<!DOCTYPE html>
<%@include file="connection.jsp" %>

<%             
                    String namacari="";
                    ResultSet rs = null;
                    int updatequery;
                    String username="",paassword="",fullname="",city="",status="";
                    
                    try{
                        con = DriverManager.getConnection("jdbc:mysql://localhost:3306/qti","root","1234");
                    }
                    catch(Exception ex){
                        out.println("Connection Error: "+ex);
                    }                    
%>

<html>
    <head>
        <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
        <title>List User</title>
    </head>
    <body>
        
        <nav id="nav">
            <ul>
                <li class="active"><a href="index.jsp">Homepage</a></li>
                <li><a href="search.jsp">List User</a></li>
                <li><a href="adduser.jsp">Add User</a></li>
            </ul>
            
	</nav>
        
        <h1>List User</h1>
        
        <form action="search.jsp"> 
        <table border="2">
            <p>
        Cari User Berdasarkan Username &nbsp; <input type="text" name="Namaz" value="" />&nbsp;&nbsp;<input type="submit" value="Cari" name="cari" />
        </p>
            <tr>
                <td>Username</td><td>Password</td><td>FullName</td><td>City</td><td>Status</td><td>Edit</td><td>Delete</td>
            </tr>
            <%
               if(request.getParameterNames() != null){
                if(request.getParameter("Namaz")!=null){
                    try{     
                             namacari="%"+request.getParameter("Namaz")+"%";
                             String qwery="select * from user where username like '"+namacari+"'";
                             stmt=con.createStatement();
                             rs=stmt.executeQuery(qwery);
                             while(rs.next()){
                                 username=rs.getString("username");
                                 password=rs.getString("password");
                                 fullname=rs.getString("fullname");
                                 city=rs.getString("city");
                                 status=rs.getString("status");
                                 
                                 %>
                                <tr>
                                    <td><% out.print(username); %></td>
                                    <td><% out.print(password); %></td>
                                    <td><% out.print(fullname); %></td>
                                    <td><% out.print(city); %></td>
                                    <td><% out.print(status); %></td>
                                    <td><a href="updatecss.jsp?inputUN=<%out.print(username);%>&save=Cari"><input type="button" value="Ubah" /></a></td>
                                    <td><a href="deletecss.jsp?un=<%out.print(username);%>&cari=Cari"><input type="button" value="Hapus" /></a></td>
                                </tr>
                                <%
                             }
                    }
                    catch(Exception ex){
                        return;
                    }
                }
               }                    
            %>
        </table>
        </form>
    </body>
</html>
