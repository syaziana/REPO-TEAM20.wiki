## Create Table

         import java.sql.*;
         import java.sql.Connection;
         import java.sql.DriverManager;
         import java.sql.Statement;


         public class JdbcTry {
         public static void main(String args[]) {
         Connection c = null;
         Statement stmt = null;
         try {
         Class.forName("org.postgresql.Driver");
         c = DriverManager
            .getConnection("jdbc:postgresql://localhost:5432/practicum",
            "postgres", "**********");
     
      System.out.println("Opened database successfully");
    stmt = c.createStatement();
      
       String Student   = "CREATE TABLE STUDENT " +
            "(matricNo         INT PRIMARY KEY   NOT NULL, "  +
            " sName            TEXT              NOT NULL, "  +
            " Organization     TEXT              NOT NULL, "  +
            " Semester         INT               NOT NULL, "  +
            " Session          CHAR(50) )";
         stmt.executeUpdate(Student);
         
      String Course   = "CREATE TABLE COURSE " +
            "(courseID         CHAR(24)               NOT NULL, "  +
            " CourseName       TEXT                   NOT NULL) ";
         stmt.executeUpdate(Course);   
         
      String Prak01   = "CREATE TABLE PRAK01 " +
            "(Prak01         CHAR(24)               NOT NULL, "  +
            " EmployeeID     INT     PRIMARY KEY    NOT NULL, "  +
            " EmployeeName   TEXT                   NOT NULL, "  +
            " EmployeeDate   CHAR(24)               NOT NULL) ";           
           stmt.executeUpdate(Prak01);

      String ETableEvaluationCriteria   = "CREATE TABLE ETABLEEVALUATIONCRITERIA " +
           
           " (EmployeeReffNo  CHAR(24)  NOT NULL," +
           " ESectionA        INT , "   +
           " ESectionAa       INT , "   +
           " ESectionAb       INT , "   +
           " ESectionB        CHAR(24) , "   +
           " ESectionBc       INT , "   +
           " ESectionBd       INT , "   +
           " ESectionC        CHAR(24), "   +
           " ESectionC2       TEXT, "   +
           " ESectionC3       TEXT, "   +
           " ESectionC4       TEXT) " ;
      stmt.executeUpdate(ETableEvaluationCriteria);        
     
      String Prak02   = "CREATE TABLE PRAK02 " +
            "(Prak02         CHAR(24)    NOT NULL, "  +
            " InstructorID   INT     PRIMARY KEY    NOT NULL, "  +
            " InstructorDate CHAR(24)               NOT NULL, "  +
            " InstructorName TEXT                   NOT NULL) " ; 
      stmt.executeUpdate(Prak02);
      
      String ITableEvaluationCriteria   = "CREATE TABLE ITABLEEVALUATIONCRITERIA " +
            "( InstructorReffNo   CHAR(24)  NOT NULL," +
            " ISectionA           INT,"  +
            " ISectionAa          INT,"  +
            " ISectionAb          INT,"  +
            " ISectionB           INT,"  +
            " ISectionBc          INT,"  +
            " ISectionBd          INT,"  +
            " ISectionBe          INT,"  +
            " ISectionBf          INT,"  +
            " ISectionBg          INT,"  +
            " ISectionC           INT,"  +
            " ISectionCh          INT,"  +
            " ISectionCi          INT,"  +
            " ISectionCj          INT,"  +
            " ISectionCk          INT)";       
             
      stmt.executeUpdate(ITableEvaluationCriteria);              
     
         
         stmt.close();
         c.close();
      } catch ( Exception e ) {
         System.err.println( e.getClass().getName()+": "+ e.getMessage() );
         System.exit(0);
      }
      System.out.println("Table created successfully");
     }
     }

![01](https://github.com/syaziana/REPO-TEAM20/blob/master/jdbcrun.png)
![02](https://github.com/syaziana/REPO-TEAM20/blob/master/jdbc_pgadmin.png)
![03](https://github.com/syaziana/REPO-TEAM20/blob/master/tableInPgAdmin.png)

## Insert Table

         package insertable;

         import java.sql.Connection;
         import java.sql.DriverManager;
         import java.sql.Statement;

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

## Select Table

         package selecttable;
         import java.sql.Connection;
         import java.sql.DriverManager;
         import java.sql.ResultSet;
         import java.sql.Statement;

         public class SELECTTABLE {

         public static void main( String args[] ) {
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
         ResultSet student = stmt.executeQuery( "SELECT * FROM STUDENT;" );
         while ( student.next() ) {
            int matricNo = student.getInt("matricNo");
            String  sName = student.getString("sName");
            String Organization  = student.getString("Organization");
            int Semester = student.getInt("Semester");
            String Session = student.getString("Session");
            System.out.println( "\nMATRIC NO    : " + matricNo );
            System.out.println( "SNAME        : " + sName  );
            System.out.println( "ORGANIZATION : " + Organization );
            System.out.println( "SEMESTER     : " + Semester );
            System.out.println( "SESSION      : " + Session);
            System.out.println();
         }
         student.close();
         ResultSet course = stmt.executeQuery( "SELECT * FROM COURSE;" );
         while ( course.next() ) {
            String courseID  =  course.getString("courseID");
            String CourseName =  course.getString("CourseName");
            System.out.println( "COURSE ID    : " + courseID );
            System.out.println( "COURSE NAME  : " + CourseName );           
            System.out.println();
         }
         course.close();
         
                ResultSet prak01 = stmt.executeQuery( "SELECT * FROM PRAK01;" );
         while ( prak01.next() ) {
            String Prak01 = prak01.getString("Prak01");
            int EmployeeID  = prak01.getInt("EmployeeID");
            String EmployeeName  = prak01.getString("EmployeeName");
            String EmployeeDate = prak01.getString("EmployeeDate");
            System.out.println( "\nPRAK01 ID    : " + Prak01 );
            System.out.println( "EMPLOYEE ID  : " + EmployeeID  );
            System.out.println( "EMPLOYEE NAME: " + EmployeeName );
            System.out.println( "EMPLOYEE DATE: " + EmployeeDate );
            System.out.println();
         }
         prak01.close();
         
         ResultSet ETableEvaluationCriteria= stmt.executeQuery( "SELECT * FROM ETABLEEVALUATIONCRITERIA;" );
         while ( ETableEvaluationCriteria.next() ) {
            String EmployeeReffNo = ETableEvaluationCriteria.getString("EmployeeReffNo");
            int ESectionA     = ETableEvaluationCriteria.getInt    ("ESectionA");
            int ESectionAa    = ETableEvaluationCriteria.getInt    ("ESectionAa");
            int ESectionAb    = ETableEvaluationCriteria.getInt    ("ESectionAb");
            String ESectionB  = ETableEvaluationCriteria.getString ("ESectionB");
            int ESectionBc    = ETableEvaluationCriteria.getInt    ("ESectionBc");
            int ESectionBd    = ETableEvaluationCriteria.getInt    ("ESectionBd");
            String ESectionC  = ETableEvaluationCriteria.getString ("ESectionC");
            String ESectionC2 = ETableEvaluationCriteria.getString ("ESectionC2");
            String ESectionC3 = ETableEvaluationCriteria.getString ("ESectionC3");
            String ESectionC4 = ETableEvaluationCriteria.getString ("ESectionC4");
            System.out.println( "EMPLOYEE REFF NO       : " + EmployeeReffNo );
            System.out.println( "TOTAL VALUE SECTION A  : " + ESectionA  );
            System.out.println( "VALUE OF SECTION A-a   : " + ESectionAa );
            System.out.println( "VALUE OF SECTION A-b   : " + ESectionAb );
            System.out.println( "TOTAL VALUE SECTION B  : " + ESectionB  );
            System.out.println( "VALUE OF SECTION B-c   : " + ESectionBc );
            System.out.println( "VALUE OF SECTION B-d   : " + ESectionBd );
            System.out.println( "TOTAL VALUE SECTION C  : " + ESectionC  );
            System.out.println( "VALUE OF SECTION C-2   : " + ESectionC2 );
            System.out.println( "VALUE OF SECTION C-3   : " + ESectionC3 );
            System.out.println( "VALUE OF SECTION C-4   : " + ESectionC4 );
            System.out.println();
         }
         ETableEvaluationCriteria.close();
         
         ResultSet prak02 = stmt.executeQuery( "SELECT * FROM PRAK02;" );
         while ( prak02.next() ) {
            String Prak02         = prak02.getString("Prak02");
            int InstructorID       = prak02.getInt("InstructorID");
            String InstructorDate  = prak02.getString("InstructorDate");
            String InstructorName  = prak02.getString("InstructorName");
            System.out.println( "\nPRAK02 ID    : " + Prak02 );
            System.out.println( "INSTRUCTOR ID  : " + InstructorID  );
            System.out.println( "INSTRUCTOR NAME: " + InstructorDate );
            System.out.println( "INSTRUCTOR DATE: " + InstructorName );
            System.out.println();
         }
         prak02.close();
          ResultSet ITableEvaluationCriteria= stmt.executeQuery( "SELECT * FROM ITABLEEVALUATIONCRITERIA;" );
         while ( ITableEvaluationCriteria.next() ) {
            String InstructorReffNo = ITableEvaluationCriteria.getString("InstructorReffNo");
            int ISectionA   = ITableEvaluationCriteria.getInt    ("ISectionA");
            int ISectionAa  = ITableEvaluationCriteria.getInt    ("ISectionAa");
            int ISectionAb  = ITableEvaluationCriteria.getInt    ("ISectionAb");
            int ISectionB   = ITableEvaluationCriteria.getInt    ("ISectionB");
            int ISectionBc  = ITableEvaluationCriteria.getInt    ("ISectionBc");
            int ISectionBd  = ITableEvaluationCriteria.getInt    ("ISectionBd");
            int ISectionBe  = ITableEvaluationCriteria.getInt    ("ISectionBe");
            int ISectionBf  = ITableEvaluationCriteria.getInt    ("ISectionBf");
            int ISectionBg  = ITableEvaluationCriteria.getInt    ("ISectionBg");
            int ISectionC   =ITableEvaluationCriteria.getInt     ("ISectionC");
            int ISectionCh  = ITableEvaluationCriteria.getInt    ("ISectionCh");
            int ISectionCi  = ITableEvaluationCriteria.getInt    ("ISectionCi");
            int ISectionCj  = ITableEvaluationCriteria.getInt    ("ISectionCj");
            int ISectionCk  = ITableEvaluationCriteria.getInt    ("ISectionCk");
            System.out.println( "INSTRUCTOR REFF NO       : " + InstructorReffNo);
            System.out.println( "TOTAL VALUE SECTION A  : " + ISectionA  );
            System.out.println( "VALUE OF SECTION A-a   : " + ISectionAa );
            System.out.println( "VALUE OF SECTION A-b   : " + ISectionAb );
            System.out.println( "TOTAL VALUE SECTION B  : " + ISectionB  );
            System.out.println( "VALUE OF SECTION B-c   : " + ISectionBc );
            System.out.println( "VALUE OF SECTION B-d   : " + ISectionBd );
            System.out.println( "VALUE OF SECTION B-e   : " + ISectionBe );
            System.out.println( "VALUE OF SECTION B-f   : " + ISectionBf );
            System.out.println( "VALUE OF SECTION B-g   : " + ISectionBg );
            System.out.println( "TOTAL VALUE SECTION C  : " + ISectionC  );
            System.out.println( "VALUE OF SECTION C-h   : " + ISectionCh );
            System.out.println( "VALUE OF SECTION C-i   : " + ISectionCi );
            System.out.println( "VALUE OF SECTION C-j   : " + ISectionCj );
            System.out.println( "VALUE OF SECTION C-k   : " + ISectionCk );
            System.out.println();
         }
         ITableEvaluationCriteria.close();
         stmt.close();
         c.close();
      } catch ( Exception e ) {
         System.err.println( e.getClass().getName()+": "+ e.getMessage() );
         System.exit(0);
      }
      System.out.println("Operation done successfully");
      }
      }

![01](https://github.com/syaziana/REPO-TEAM20/blob/master/selecttablerun.png)
![02](https://github.com/syaziana/REPO-TEAM20/blob/master/selecttablerun2.png)
![03](https://github.com/syaziana/REPO-TEAM20/blob/master/selecttablerun3.png)
![04](https://github.com/syaziana/REPO-TEAM20/blob/master/selecttablerun4.png)
![05](https://github.com/syaziana/REPO-TEAM20/blob/master/selecttablerun5.png)

## Update Table

         package updatetable;

         import java.sql.Connection;
         import java.sql.DriverManager;
         import java.sql.ResultSet;
         import java.sql.Statement;

         public class UpdateTable {

         public static void main( String args[] ) {
         Connection c = null;
         Statement stmt = null;
         try {
         Class.forName("org.postgresql.Driver");
         c = DriverManager
            .getConnection("jdbc:postgresql://localhost:5432/practicum",
            "postgres", "*********");
         c.setAutoCommit(false);
         System.out.println("Opened database successfully");

         stmt = c.createStatement();
         String student = "UPDATE STUDENT set Session= '2016/2017' where matricNo=234567;";
         stmt.executeUpdate(student);
         c.commit();

         ResultSet rs = stmt.executeQuery( "SELECT * FROM STUDENT;" );
         while ( rs.next() ) {
            int matricNo = rs.getInt("matricNo");
            String  sName = rs.getString("sName");
            String Organization  = rs.getString("Organization");
            int  Semester = rs.getInt("Semester");
            String Session = rs.getString("Session");
           System.out.println( "\nMATRIC NO    : " + matricNo );
            System.out.println( "SNAME        : " + sName  );
            System.out.println( "ORGANIZATION : " + Organization );
            System.out.println( "SEMESTER     : " + Semester );
            System.out.println( "SESSION      : " + Session);
            System.out.println();
         }
         rs.close();
         
         String course = "UPDATE COURSE set CourseName= 'practicum' where courseID='STIX3912';";
         stmt.executeUpdate(course);
         c.commit();

         ResultSet cs = stmt.executeQuery( "SELECT * FROM COURSE;" );
         while ( cs.next() ) {
            String courseID  =  cs.getString("courseID");
            String CourseName =  cs.getString("CourseName");
            System.out.println( "COURSE ID    : " + courseID );
            System.out.println( "COURSE NAME  : " + CourseName ); 
         }
         cs.close();
         
         String prak01 = "UPDATE PRAK01 set EmployeeDate= '20/11/2018' where Prak01='01';";
         stmt.executeUpdate(prak01);
         c.commit();

         ResultSet p1 = stmt.executeQuery( "SELECT * FROM PRAK01;" );
         while ( p1.next() ) {
            String Prak01 = p1.getString("Prak01");
            int EmployeeID  = p1.getInt("EmployeeID");
            String EmployeeName  = p1.getString("EmployeeName");
            String EmployeeDate = p1.getString("EmployeeDate");
            System.out.println( "\nPRAK01 ID    : " + Prak01 );
            System.out.println( "EMPLOYEE ID  : " + EmployeeID  );
            System.out.println( "EMPLOYEE NAME: " + EmployeeName );
            System.out.println( "EMPLOYEE DATE: " + EmployeeDate );
            System.out.println();
         }
         p1.close();
         String prak02 = "UPDATE PRAK02 set InstructorDate= '28/11/2018' where Prak02='02';";
         stmt.executeUpdate(prak02);
         c.commit();

         ResultSet p2 = stmt.executeQuery( "SELECT * FROM PRAK02;" );
         while ( p2.next() ) {
              String Prak02         = p2.getString("Prak02");
            int InstructorID       = p2.getInt("InstructorID");
            String InstructorDate  = p2.getString("InstructorDate");
            String InstructorName  = p2.getString("InstructorName");
            System.out.println( "\nPRAK02 ID    : " + Prak02 );
            System.out.println( "INSTRUCTOR ID  : " + InstructorID  );
            System.out.println( "INSTRUCTOR NAME: " + InstructorDate );
            System.out.println( "INSTRUCTOR DATE: " + InstructorName );
            System.out.println();
         }
         p2.close();
         stmt.close();
         c.close();
      } catch ( Exception e ) {
         System.err.println( e.getClass().getName()+": "+ e.getMessage() );
         System.exit(0);
      }
      System.out.println("Operation done successfully");
      }
      }

![01](https://github.com/syaziana/REPO-TEAM20/blob/master/updateTablerun.png)
![02](https://github.com/syaziana/REPO-TEAM20/blob/master/updatetable_pgadminStudents.png)

## Delete table

         package deletetable;

         import java.sql.Connection;
         import java.sql.DriverManager;
         import java.sql.ResultSet;
         import java.sql.Statement;

         public class DeleteTable {
         public static void main(String[] args) {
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
         String student = "DELETE from STUDENT where matricNo=234567;";
         stmt.executeUpdate(student);
         c.commit();

         ResultSet rs = stmt.executeQuery( "SELECT * FROM STUDENT;" );
         while ( rs.next() ) {
            int matricNo = rs.getInt("matricNo");
            String  sName = rs.getString("sName");
            String Organization  = rs.getString("Organization");
            int  Semester = rs.getInt("Semester");
            String Session = rs.getString("Session");
           System.out.println( "\nMATRIC NO    : " + matricNo );
            System.out.println( "SNAME        : " + sName  );
            System.out.println( "ORGANIZATION : " + Organization );
            System.out.println( "SEMESTER     : " + Semester );
            System.out.println( "SESSION      : " + Session);
            System.out.println();
         }
         rs.close();
         String prak01 = "DELETE from PRAK01 where EmployeeID=444555;";
         stmt.executeUpdate(prak01);
         c.commit();
         
         ResultSet p1 = stmt.executeQuery( "SELECT * FROM PRAK01;" );
         while ( p1.next() ) {
            String Prak01 = p1.getString("Prak01");
            int EmployeeID  = p1.getInt("EmployeeID");
            String EmployeeName  = p1.getString("EmployeeName");
            String EmployeeDate = p1.getString("EmployeeDate");
            System.out.println( "\nPRAK01 ID    : " + Prak01 );
            System.out.println( "EMPLOYEE ID  : " + EmployeeID  );
            System.out.println( "EMPLOYEE NAME: " + EmployeeName );
            System.out.println( "EMPLOYEE DATE: " + EmployeeDate );
            System.out.println();
         }
         p1.close();
         String prak02 = "DELETE from PRAK02 where InstructorID=222333;";
         stmt.executeUpdate(prak02);
         c.commit();

         ResultSet p2 = stmt.executeQuery( "SELECT * FROM PRAK02;" );
         while ( p2.next() ) {
              String Prak02         = p2.getString("Prak02");
            int InstructorID       = p2.getInt("InstructorID");
            String InstructorDate  = p2.getString("InstructorDate");
            String InstructorName  = p2.getString("InstructorName");
            System.out.println( "\nPRAK02 ID    : " + Prak02 );
            System.out.println( "INSTRUCTOR ID  : " + InstructorID  );
            System.out.println( "INSTRUCTOR NAME: " + InstructorDate );
            System.out.println( "INSTRUCTOR DATE: " + InstructorName );
            System.out.println();
         }
         p2.close();
         stmt.close();
         c.close();
      } catch ( Exception e ) {
         System.err.println( e.getClass().getName()+": "+ e.getMessage() );
         System.exit(0);
      }
      System.out.println("Operation done successfully");
      }
      }

![latest](https://github.com/syaziana/REPO-TEAM20/blob/master/updatetable_pgadminStudents.png)
![01](https://github.com/syaziana/REPO-TEAM20/blob/master/deletetablerun.png)
![02](https://github.com/syaziana/REPO-TEAM20/blob/master/deletetableRun2.png)
![03](https://github.com/syaziana/REPO-TEAM20/blob/master/deletetable_student.png)
![04](https://github.com/syaziana/REPO-TEAM20/blob/master/deletetable_prak01.png)
![05](https://github.com/syaziana/REPO-TEAM20/blob/master/deletetable_prak02.png)

## VIDEO PRESENTATION
[https://youtu.be/1xwFXfazaxc](https://youtu.be/1xwFXfazaxc)

## REFERENCES

Alexander, A. (2017, august 18). A Java MySQL. Retrieved from [https://alvinalexander.com/java/java-mysql-select-query-example](https://alvinalexander.com/java/java-mysql-select-query-example)

Muteti, M. (2017, September 24). Youtube. Retrieved from [https://www.youtube.com/watch?v=za9yrIGPQL8](https://www.youtube.com/watch?v=za9yrIGPQL8)

PgAdmin. (2009, march 5). Retrieved from [https://www.pgadmin.org/download/](https://www.pgadmin.org/download/)

Tutorial Point. (2018). Retrieved from [https://www.tutorialspoint.com/postgresql/postgresql_java.htm]

UUM. (2016, september 17). Collage of Art and Sciences. Retrieved from [http://ppacas.uum.edu.my/index.php/practicum/download](http://ppacas.uum.edu.my/index.php/practicum/download)

UUM. (2018, January 15). School of Computing. Retrieved from [http://soc.uum.edu.my/](http://soc.uum.edu.my/)
