## Insert Table

         package insertable;

         import java.sql.Connection;
         import java.sql.DriverManager;
         import java.sql.Statement;

         @author Nuri Puspitasari Jafperi
         public class Insertable {
         public static void main(String args[]) {
         Connection c = null;
         Statement stmt = null;
         try {
         Class.forName("org.postgresql.Driver");
         c = DriverManager
             .getConnection("jdbc:postgresql://localhost:5432/practicum",
            "postgres", "**********");
         c.setAutoCommit(false);
         System.out.println("Opened database successfully");

         stmt = c.createStatement();
         String Student = "INSERT INTO STUDENT (matricNo,sName,Organization,Semester,Session) "
            + "VALUES (234567, 'Sarah binti Ali', 'One Solution sdn bhd', 7, '2017/2018' )"
                 + ", (255272, 'Amirah binti Ahmad', 'Two Solution sdn bhd', 7, '2017/2018');";
         stmt.executeUpdate(Student);
         
         String Course = "INSERT INTO COURSE (courseID,CourseName)"
         + "VALUES ('STIX3912','PRACTICUM' )"
                 + ",('STIX3912','PRACTICUM');";
         stmt.executeUpdate(Course);
         
        String Prak01   = "INSERT INTO PRAK01 (Prak01, EmployeeID, EmployeeName, EmployeeDate) " 
            + "VALUES ('01', 222333, 'ENCIK ZHAMRI', '19/11/2018' )"
                + ",('01', 444555, 'PUAN ZAHIRAH', '19/11/2018');";
           stmt.executeUpdate(Prak01); 
           
        String ETableEvaluationCriteria   = "INSERT INTO ETABLEEVALUATIONCRITERIA (EmployeeReffNo, ESectionA, ESectionAa,ESectionAb"
                + ",ESectionB,ESectionBc, ESectionBd,ESectionC, ESectionC2, ESectionC3, ESectionC4)" 
                + "VALUES ('01',20,3,4,'20',10,10,'GOOD','DATABASE', 'PROGRAMMING', 'NO' )"
                + ",('01',20,3,4,'20',10,10,'GOOD','DATABASE', 'PROGRAMMING', 'NO');";
        stmt.executeUpdate(ETableEvaluationCriteria);  
        
        String Prak02   = "INSERT INTO PRAK02 (Prak02, InstructorID,InstructorDate,InstructorName )"
              + "VALUES ('02', 000111, '20/11/2018', 'DR YUSOF' )"
                + ",('02', 222333, '20/11/2018', 'DR YASMIN' );";
      stmt.executeUpdate(Prak02);
      
      String ITableEvaluationCriteria   = "INSERT INTO ITABLEEVALUATIONCRITERIA (InstructorReffNo,ISectionA,ISectionAa,ISectionAb, ISectionB,ISectionBc,ISectionBd,ISectionBe,ISectionBf,ISectionBg,ISectionC,ISectionCh,ISectionCi,ISectionCj,ISectionCk)"
        + "VALUES ('02', 20,10, 10, 20, 3,10, 2,3,2, 20,2,4,4,10)"
              + ",('02', 20,10, 10, 20, 3,10, 2,3,2, 20,2,4,4,10);";
     stmt.executeUpdate(ITableEvaluationCriteria);     
        
         stmt.close();
         c.commit();
         c.close();
      } catch (Exception e) {
         System.err.println( e.getClass().getName()+": "+ e.getMessage() );
         System.exit(0);
      }
      System.out.println("Records created successfully");
      }
      }    

![Insert Table](https://github.com/syaziana/REPO-TEAM20/blob/master/inserttable_run.png)
![Student](https://github.com/syaziana/REPO-TEAM20/blob/master/inserttable_pgadminstudent.png)
![Course](https://github.com/syaziana/REPO-TEAM20/blob/master/inserttable_pgadmincourse.png)
![image](https://github.com/syaziana/REPO-TEAM20/blob/master/inserttable_pgadminPRAK01.png)
![Employee](https://github.com/syaziana/REPO-TEAM20/blob/master/inserttable_pgadminETABLEEVALUATIONCRITERIA.png)
![image](https://github.com/syaziana/REPO-TEAM20/blob/master/inserttable_pgadminPRAK02.png)
![Instructor](https://github.com/syaziana/REPO-TEAM20/blob/master/inserttable_pgadminITABLEEVALUATIONCRITERIA.png)


