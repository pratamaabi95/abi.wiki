<%@page contentType="text/html" pageEncoding="UTF-8"%>
<!DOCTYPE html>
<%@include file="connection.jsp" %>
<html>
    <head>
        <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
        <title>Delete Page</title>
    </head>
    <body>
        <h1>Delete User</h1>
        <%             
               String namacari="";
               PreparedStatement pstmt = null;
               ResultSet rs=null;
               int updatequery;
               String un="",pass="",fn="",city="",status="";
               try{
                   con = DriverManager.getConnection("jdbc:mysql://localhost:3306/qti","root","1234");                   
               }
               catch(Exception ex){
                   out.println("Connection Error: "+ex);
               }                            
               if(request.getParameterNames() != null){
                    if(request.getParameter("un")!=null){
                        try{     
                                 namacari=request.getParameter("un");
                                 String qwery="delete from user where username='"+namacari+"'";                                 
                                 pstmt = con.prepareStatement(qwery);                                  
                                 updatequery = pstmt.executeUpdate();
                                 out.println("<script type='text/javascript'> alert('Data Berhasil Dihapus !'); </script>");                             
                        }
                        catch(Exception ex){
                            out.println(ex);
                            out.println("<script type='text/javascript'> alert('Data Tidak Dapat Dihapus !'); </script>");                             
                        }
                    }
               }                    
            %> 
        
    </body>
</html>
