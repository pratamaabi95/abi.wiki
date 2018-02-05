<%@page contentType="text/html" pageEncoding="UTF-8"%>
<!DOCTYPE html>
<%@include file="connection.jsp" %>
<html>
    <head>
        <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
        <title>Update</title>
    </head>
    <body>
        <form action="updatecss.jsp">
        <%@page import="java.sql.Connection, java.sql.DriverManager,java.sql.PreparedStatement, java.sql.ResultSet,java.sql.Statement"%>
        <%  
               String pointer = request.getParameter("save");
               int updatequery;
               PreparedStatement prst=null;
               ResultSet rs = null;
               String username="",pass="",fullname="",city="",status="";
               try{
                   con = DriverManager.getConnection("jdbc:mysql://localhost:3306/qti","root","1234");                                      
               }
               catch(Exception ex){
                   out.println("Connection Error: "+ex);
               }    
               
               if(request.getParameterNames() != null){    
                        if(request.getParameter("save")!=null){
                            String btn = request.getParameter("save");
                            if (btn.equals("Cari")){
                                if(request.getParameter("inputUN")!=null){                           
                                String US =request.getParameter("inputUN");                                             
                                if(US.equals("")||US==null){}
                                else{
                                 try{                              
                                      String qwery="select * from user where username = '"+US+"'";
                                      stmt=con.createStatement();                             
                                      rs=stmt.executeQuery(qwery);
                                         while(rs.next()){
                                            username=rs.getString("username");
                                            password=rs.getString("password");
                                            fullname=rs.getString("fullname");
                                            city=rs.getString("city");
                                            status=rs.getString("status");
                                                                            
                                        }                         
                                     }
                                     catch(Exception ex){
                                         out.println(ex);

                                     }
                                     finally{                        
                                         if(con != null) con.close(); 
                                     }                                                           
                                if(username.equals("")||username==null){
                                    out.println("Data tidak Ditemukan !");
                                }
                                else{
        %>                  
        <div class="row">
        <div class="col-md-3"></div>
        <div class="col-md-6">
        <table class="table table-striped">
            <tr>
                <td>Username</td>
                <td><input type="text" name="username" value="<% out.println(username); %>" size="30"/></td>
            </tr>
            <tr>
                <td>Password</td>
                <td><input type="text" name="password" value="<% out.println(password); %>" size="20" /></td>
            </tr>
            <tr>
                <td>Full Name</td>
                <td><input type="text" name="fullname" value="<% out.println(fullname); %>" size="30" /></td>
            </tr>
            <tr>
                <td>City</td>
                <td><input type="text" name="city" value="<% out.print(city); %>" size="20" /></td>
            </tr>
            <tr>
                <td>Status</td>
                <td><input type="text" name="status" value="<% out.print(status); %>" size="20" /></td>
            </tr>
            
            <tr>
                <td></td>
                <td><input type="submit" value="SIMPAN" name="save" /></td>                
            </tr>
        </table>
            </div>
            <div class="col-md-3"></div>
        </div>
        <%
            }}}}
                else{
                   String passwordd=request.getParameter("password");
                   String un=request.getParameter("username");  
                   
                   String fn = request.getParameter("fullname");
                   String ct=request.getParameter("city");
                   String stts = request.getParameter("status");
                   
                    try{       
                        
                        
                        String hasilquery="UPDATE user SET username=?,password=?,fullname=?,city=?,status=? where username='"+un+"'";
                        prst = con.prepareStatement(hasilquery);                        
                        prst.setString(1, un);
                        prst.setString(2, passwordd);
                        prst.setString(3, fn);
                        prst.setString(4, ct);
                        prst.setString(5, stts);
                        updatequery = prst.executeUpdate();
                        
                        out.println("<script type='text/javascript'> alert('Pendaftaran Berhasil !'); </script>");
                        response.sendRedirect("search.jsp");
                        }
                        catch(Exception ex){
                            out.println(ex);
                            out.println("<script type='text/javascript'> alert('Pendaftaran Gagal !'); </script>");                             
                       }
                }
                        }}         
        %>       
        </form>
    </body>
</html>
