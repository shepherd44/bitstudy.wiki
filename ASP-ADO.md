ADO.net
데이타 베이스에 연결 처리하기 위한 클래스들의 모음
System.Data의 클래스들

System.Data
DB 관련 class들
System.Data.SqlClient
ms-sql 전용 클래스
System.Data.DleDb
MS-SQL을 제외한 클래스들

SQLDataConnection
DB에 연결을 수행하는 객체
SQLCommand
Connection 객체가 연결한 DB에 명령을 수행하는 객체
SQLDataAdapter
Command객체의 명령을 수해아고 결과값을 받아들이기 위한 객체
DataSet
DB를 추상화한 클래스
table, 제약조건들을 포함하는 클래스

DB 접근방법
1)비연결 지향
Example) Id, Password 검사 쿼리 실행 예제
```C#
SqlConnection conn = new SqlConnection("Data Source=DBNAME;Initial Catalog=*;Persist Security Info=True;User ID=ID;Password=PW");
conn.Open();
SqlCommand cmd = new SqlCommand("Select * from [Bit_StudentInfo] where ? = SID and ? = SPassword", conn);
SqlDataAdapter Adapter = new SqlDataAdapter(cmd);
DataSet data = new DataSet();
Adapter.Fill(data);
GridView.DataSource = data;
GridView.DataBind();
conn.Close();
```
2)연결 지향
SqlCommand.ExcuteReader()

SqlCommand.ExcuteScalar()
단일값 반환
SqlCommand.ExcuteNonQuery()
반환값이 없는 쿼리

Example) SqlDataReader를 이용하여 데이터 가져오기
```C#
SqlConnection conn = new SqlConnection("Data Source=DBNAME;Initial Catalog=*;Persist Security Info=True;User ID=ID;Password=PW!");
conn.Open();
SqlCommand cmd = new SqlCommand("select RPos from bit_Room", conn);
SqlDataReader reader = cmd.ExecuteReader();

conn.Close();
```
