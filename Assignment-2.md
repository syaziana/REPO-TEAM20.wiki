**Un-Normalized Form (UNF)**


Matric No | SName | Organization | Semester | Session | PRAK01 | PRAK02 | CID | CName | IID | IName | IDate | IReffNo | ISectionA | ISectionB | ISectionC | EName | EDate | EID | EReffNo | ESectionA | ESectionB | ESectionC 
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- 
234567 | SARAH BINTI ALI | ONE SOLUTION SDN BHD | 7 | 2017/2018 | 01 | 02 | STIX3912 | PRACTICUM | 000111 | DR YUSOF | 20/11/2018 | 01 | 20 | 20 | 20 | EN ZHAMRI | 19/11/2018 | 222333 | 02 | 20 | 20 | GOOD 
 |  |  |  |  |  |  |  |  |  |  |  |  |  | 10 | 3 | 2 |  |  |  |  | 3 | 10 | DATABASE
 |  |  |  |  |  |  |  |  |  |  |  |  |  | 10 | 10 | 4 |  |  |  |  | 4 | 10 | PROGRAMMING
 |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 2 | 4 |  |  |  |  | 3 |  | NO
 |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 3 | 10 |  |  |  |  | 3 |  |
 |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 2 |  |  |  |  |  | 4 |  | 
 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 3 |  | 


**First Normal Form (1NF)**

Matric No | SName | Organization | Semester | Session | PRAK01 | PRAK02 | CID | CName | IID | IName | IDate | IReffNo | ISectionA | ISectionAa | ISectionAb | ISectionB | ISectionBc | ISectionBd | ISectionBe | ISectionBf | ISectionBg | ISectionC | ISectionCh | ISectionCi | ISectionCj | ISectionCk | EName | EDate | EID | EReffNo | ESectionA | ESectionAa | ESectionAb | ESectionB | ESectionBc | ESectionBd | ESectionC | ESectionC2 | ESectionC3 | ESectionC4 
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
234567 | SARAH BINTI ALI | ONE SOLUTION SDN BHD | 7 | 2017/2018 | 01 | 02 | STIX3912 | PRACTICUM | 000111 | DR YUSOF | 20/11/2018 | 01 | 20 | 10 | 10 | 20 | 3 | 10 | 2 | 3 | 2 | 20 | 2 | 4 | 4 | 10 | EN ZHAMRI | 19/11/2018 | 222333 | 02 | 20 | 3 | 4 | 20 | 10 | 10 | GOOD | DATABASE | PROGRAMMING | NO 


**Second Normal Form (2NF)**

_Table Students_

Matric No | SName | Organization | Semester | Session 
-- | -- | -- | -- | -- 
234567 | SARAH BINTI ALI | ONE SOLUTION SDN BHD | 7 | 2017/2018

_Table Course_

CID | CName
-- | --
STIX3912 | PRACTICUM

_Table PRAK01_

PRAK01 | EName | EDate | EID | EReffNo | ESectionA | ESectionAa | ESectionAb | ESectionB | ESectionBc | ESectionBd | ESectionC | ESectionC2 | ESectionC3 | ESectionC4
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
01 | EN ZHAMRI | 19/11/2018 | 222333 | 02 | 20 | 3 | 4 | 20 | 10 | 10 | GOOD | DATABASE | PROGRAMMING | NO

_Table PRAK02_

PRAK02 | IID | IName | IDate | IReffNo | ISectionA | ISectionAa | ISectionAb | ISectionB | ISectionBc | ISectionBd | ISectionBe | ISectionBf | ISectionBg | ISectionC | ISectionCh | ISectionCi | ISectionCj | ISectionCk
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
02 | 000111 | DR YUSOF | 20/11/2018 | 01 | 20 | 10 | 10 | 20 | 3 | 10 | 2 | 3 | 2 | 20 | 2 | 4 | 4 | 10

**Third Normal Form (3NF)**

_Table Students_

Matric No | SName | Organization | Semester | Session 
-- | -- | -- | -- | -- 
234567 | SARAH BINTI ALI | ONE SOLUTION SDN BHD | 7 | 2017/2018

_Table Course_

CID | CName
-- | --
STIX3912 | PRACTICUM

_Table PRAK01_

PRAK01 | EName | EDate | EID
-- | -- | -- | --
01 | EN ZHAMRI | 19/11/2018 | 222333

_Table Eevaluation Criteria_

EReffNo | ESectionA | ESectionAa | ESectionAb | ESectionB | ESectionBc | ESectionBd | ESectionC | ESectionC2 | ESectionC3 | ESectionC4
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
02 | 20 | 3 | 4 | 20 | 10 | 10 | GOOD | DATABASE | PROGRAMMING | NO

_Table PRAK02_

PRAK02 | IID | IName | IDate
-- | -- | -- | --
02 | 000111 | DR YUSOF | 20/11/2018

_Table Ievaluation Criteria_

IReffNo | ISectionA | ISectionAa | ISectionAb | ISectionB | ISectionBc | ISectionBd | ISectionBe | ISectionBf | ISectionBg | ISectionC | ISectionCh | ISectionCi | ISectionCj | ISectionCk
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
01 | 20 | 10 | 10 | 20 | 3 | 10 | 2 | 3 | 2 | 20 | 2 | 4 | 4 | 10



**VIDEO PRESENTATION**

[ https://youtu.be/2rL7WI06_-I]( https://youtu.be/2rL7WI06_-I)


**REFERENCES**

Ahlawat, A. (n.d.). DBMS & SQL. Retrieved from Normalization of Database: [https://www.studytonight.com/dbms/database-normalization.php](https://www.studytonight.com/dbms/database-normalization.php)

socum. (n.d.). Retrieved from [https://github.com/socuum/STIX3912/blob/master/Forms/PRAK02-UUM.pdf](https://github.com/socuum/STIX3912/blob/master/Forms/PRAK02-UUM.pdf)

Team, L. C. (n.d.). Retrieved from LucidCharts: [https://www.lucidchart.com/pages/tour/ER_diagram_tool](https://www.lucidchart.com/pages/tour/ER_diagram_tool)

team, s. (2016, march). smart Draw. Retrieved from [https://www.smartdraw.com/entity-relationship-diagram/](https://www.smartdraw.com/entity-relationship-diagram/)

visual Paradigm. (n.d.). Retrieved from [https://online.visual-paradigm.com/w/kkpfnfcp/diagrams.jsp#diagramlist:proj=0&new=ERDiagram](https://online.visual-paradigm.com/w/kkpfnfcp/diagrams.jsp#diagramlist:proj=0&new=ERDiagram)


