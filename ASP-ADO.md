#ADO.net   
데이타 베이스에 연결 처리하기 위한 클래스들의 모음

##ADO.NET class
* ADO.NET 주요 class   
 주로 쓰이는 클래스들   

>System.Data   
>>DB 관련 class들   
>   
>System.Data.SqlClient   
>>ms-sql 전용 클래스   
>   
>System.Data.OleDb   
>>MS-SQL을 제외한 클래스들   
>   
>SQLDataConnection   
>>DB에 연결을 수행하는 객체   
>   
>SQLCommand   
>>Connection 객체가 연결한 DB에 명령을 수행하는 객체   
>   
>SQLDataAdapter   
>>Command객체의 명령을 수해아고 결과값을 받아들이기 위한 객체   
>   
>DataSet   
>>DB를 추상화한 클래스   
>>table, 제약조건들을 포함하는 클래스   

##DB 접근방법
* 비연결 지향   
>Example) Id, Password 검사 쿼리 실행 예제   
>```C#
SqlConnection conn = new SqlConnection("Data Source=DBNAME;Initial Catalog=*;Persist Security Info=True;User ID=ID;Password=PW");
conn.Open();
SqlCommand cmd = new SqlCommand("Select * from [Bit_StudentInfo] where ? = SID and ? = SPassword", conn);
SqlDataAdapter Adapter = new SqlDataAdapter(cmd);
DataSet data = new DataSet();
Adapter.Fill(data);
GridView.DataSource = data;
GridView.DataBind();
conn.Close();
>```

* 연결 지향   
>SqlCommand.ExcuteReader()   
>Example) SqlDataReader를 이용하여 데이터 가져오기   
>>```C#
SqlConnection conn = new SqlConnection("Data Source=DBNAME;Initial Catalog=*;Persist Security Info=True;User ID=ID;Password=PW!");
conn.Open();
SqlCommand cmd = new SqlCommand("select RPos from bit_Room", conn);
SqlDataReader reader = cmd.ExecuteReader();
if(reader.Read())
string str = reader["RPos"].ToString();
conn.Close();
>>```
>   
>SqlCommand.ExcuteScalar   
>단일값 반환   
>Example)   
>>```C#
string cmdstr = string.Format("select count(*) from bit_StudentInfo where SID='{0}' and SPassword='{1}'", tb_id.Text, tb_pw.Text);
SqlCommand cmd = new SqlCommand(cmdstr, conn);
int count = int.Parse(cmd.ExecuteScalar().ToString());
if (count == 1)
{
    Session.Add("SID", tb_id.Text);
    Response.Redirect("/Default.aspx");
}          
conn.Close();
>>```
>   
>SqlCommand.ExcuteNonQuery   
>반환값이 없는 쿼리   
>>Example)   
>>```C#
string temp;
>>```

* 저장된 procedure로 쿼리 실행   
>Example) 로그인 procedure와 procedure를 이용한 쿼리 실행 예
>>```SQL
CREATE PROCEDURE UP_STUDENTINFO_LOGIN_HJM
	@id varchar(20),
	@pw varchar(20)
AS
	SELECT COUNT(*)
	from Bit_StudentInfo
	where SID = @id and SPassword = @pw;
>>```
>>```C#
SqlCommand cmd = new SqlCommand();
cmd.Connection = conn;
cmd.CommandType = CommandType.StoredProcedure;
cmd.CommandText = "UP_STUDENTINFO_LOGIN_HJM";
//매개변수
SqlParameter pid = new SqlParameter("@id", this.tb_id.Text);
SqlParameter ppw = new SqlParameter("@pw", this.tb_pw.Text);
cmd.Parameters.Add(pid);
cmd.Parameters.Add(ppw);
int cnt = int.Parse(cmd.ExecuteScalar().ToString());
>>```


##DAO


---