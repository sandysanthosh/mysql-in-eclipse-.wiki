`package first;


import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;




public class sql {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		try
		{
	
	Connection con=DriverManager.getConnection("jdbc:mysql://localhost:3306/sandy","root","sandy");

	PreparedStatement stmt1=con.prepareStatement("select * from school");
	ResultSet rs1=stmt1.executeQuery();
	while(rs1.next())
	{
		 System.out.println(rs1.getString("name")+" "+rs1.getString("subject"));
	}
	con.close();
	}
	catch(Exception e)
	{ 
		System.err.println(e);
		}


	
}
}
	
`