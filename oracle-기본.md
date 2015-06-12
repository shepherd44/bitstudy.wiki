#ORACLE 기본
* [Oracle 명령어]()
* [Oracle 문법]()
* [Table_Join]()

##ORACLE DBMS 명령어   
 * conn (ID)/(Password)   
>계정 연결   

 * create user (유저네임) identified by (패스워드)   
>유저 생성

 * grant (resource), connect to (계정ID)   
 * grant (DBA) to (유저ID);
>권한 부여   

 * @(filepath)   
>sql파일 실행   

 * set (속성) (속성값);   
>속성 설정   

 * rem (문장);   
>주석    

 * ed    
>마지막 명령어가 저장된 버퍼   

 * /   
>마지막 명령어 재실행   

 * exit
>종료   

 * DESC name   
>테이블 콜롬 속성 확인   
>name: Table, View or Synonym name   

##ORACLE SQL 문법
```
대소문자 구분 안함   
문장의 끝은 ';'   
공백은 무시됨   
```

###table검색
* select
>```
select *|{[ALL|DISTINCT] column | expr[alias],...} from table   
>```
>Example)   
>>```SQL
select * from (DBNAME);   
select ename, sal, comm from emp;   
>>```

* nvl(*,*)   
>null일경우 왼쪽값, 아닐경우 오른쪽값으로 대체   
>Example)   
>>```SQL
select ename, nvl(comm,0) from emp;   
>>```

* ||
>문자열 붙이기(strcat)   
>>Example)   
>> ```SQL
select ename||'의입사일자:'||hiredate||'.' from emp;   
>> ```

* literals   
>문자열로 무조건 단따온표 사용('')   
>Example)   
>>```SQL
select ename||'의 생일:'||hiredate||'.' from emp;
>>```

* dual   
>더미 테이블   
>>```SQL
select 100+100 from dual;   
>>```

* case   
>```
switch - case 문법
CASE expr1 WHEN expr2 THEN expr3    
          [WHEN expr4 THEN expr5    
           ……    
           ELSE expr6]     
END
>```
>Example)   
>>```SQL
select ename, sal, deptno,
case deptno
when 10 then sal * 1.2
when 20 then sal * 1.3
when 30 then sal * 1.1
else sal
end new_sal
from emp
>>```

 * where
>'''
검색 조건 지정
>```
>Example)   
>>```SQL
select ename from emp where ename == 'Smith';
select ename, sal from emp where sal >= 1000;
>>```   

* wildcard   
> '%'   
>>0개 이상의 문자   
>   
>'_'   
>>1개의 문자

* comparison operators   
비교연산자
>IN(list)   
>>or 조건으로 검색조건 지정   
>   
>ANY(list)   
>>각 list의 조건을 하나라도 만족하는 데이터를 찾음(=, !=, >, <, <=, >= 필요)   
>   
>ALL(list)   
>>각 list조건을 모두 만족하는 (=, !=, >, <, <=, >= 필요)   
>   
>EXISTS(subquery)   
>>subquery가 하나라도 있다면   
>>```SQL
select * from emp where deptno in(10,20);
select * from emp where job = any('CLERK','SALESMAN');
>>```
>   
> between A and B   
> a like b   
> is null   
>>```SQL
select * from emp where sal between 1000 and 2000;
select * from emp where ename like '%IN%';
select * from emp where hiredate list '81%';
select * from emp where comm is null;
>>```
>   

* order by  
>column 정렬   
>Example)   
>>```SQL
select * from emp order by ename;
select * from emp order by 2desc;
select * from emp order by 3desc;
>>```

* logical operators   
>연산자 우선순위   
>>| 우선순위 | operators  |
>>|---|---|
>>| 1 | Arithmetic operators |
>>| 2 | Comparison operators |
>>| 3 | NOT |
>>| 4 | AND |
>>| 5 | OR |

###Table Join
```
최종적으로 얻고자 하는 data가 여러 개의 table에 흩어져 있는 경우, 또는 최종적으로 얻고자 하는 data를 가져오기 위해 여러 table을 연관시켜야 하는 경우 Join을 사용한다.   
대부분의 경우 한 table의 Primary Key와 다른 table의 Foreign Key를 사용하여 join condition을 작성하게 된다.   
Join condition이 빠지면 Cartesian product가 발생하므로 유의하여야 한다.   
```
* Table Alias   
>```
아래와 같이 table을 두개이상 참조할 경우 동일한 이름의 column은 어느 table의 소속인 불명확하게 된다.
   SELECT  ename, dname
   FROM emp, dept
   WHERE emp.deptno= dept.deptno;
이럴경우 아래와 같이 해당 table의 alias를 주어 column의 소속을 명확하게 해준다.
   SELECT e.ename, d.dname
   FROM empe, dept d
   WHERE e.deptno= d.deptno;
>```

* Oracle Term
>오라클 문법   
>* Cartesian Product   
>>```
>>```
>>Example)   
>>'''SQL
   SELECT * FROM emp 
   CROSS JOIN dept;
>>'''   
>   
>* Equijoin
>>```
A Equijoin is a query retrieves data from more than two related tables using equality comparison operator in the join condition.
>>```   
>>Example) 기본   
>>```SQL
   SELECT * FROM dept, emp 
   WHERE dept.deptno = emp.deptno;
>>```
>>Example) 조건 사용
>>```SQL
31번 부서의 이름과 그 부서에 근무하는 사원의 이름을 출력
   SELECT d.name, e.last_name FROM s_dept d, s_emp e  
   WHERE d.id = e.dept_id AND d.id = 31;
1,2 번 지역의 이름과 그곳에 있는 부서의 이름을 출력
   SELECT r.name, d.name FROM s_region r, s_dept d  
   WHERE r.id = d.region_id AND (r.id =1 OR r.id = 2);
Bunny Boot 라는 제품에 대한 주문번호, 주문 날짜, 수량을 출력
   SELECT o.id, o.date_ordered, i.quantity, p.name  
   FROM s_ord o, s_item i, s_product p 
   WHERE o.id = i.ord_id AND i.product_id = p.id AND p.name =  
   'Bunny Boot';
>>```
>>다른 Join과 비교   
>>```SQL
SELECT * FROM dept NATURAL JOIN emp;
SELECT * FROM dept JOIN emp USING(deptno);
SELECT * FROM dept d JOIN emp e ON (d.deptno = e.deptno);
>>```
>        
>* Non-equijoin   
>>```
Equal(=)이외의 연산자를 사용하여 join condition을 작성한 경우 non-equijoin이라고 한다.
>>```   
>>```SQL
  SELECT *
  FROM emp e, salgrade s
  WHERE  e.sal BETWEEN s.losal AND s.hisal;
>>```
>      
>* Outer join   
>>```
Outer join operator는 하나의 SELECT 문 안에서 하나의 table에만 사용할 수 있으며 아래와 같은 구조를 갖는다.  
   SELECT table.column, table.column
   FROM table1.table2
   WHERE table1.column(+) = table2.column;
(+) 연산자는 조인 조건의 필요한 곳에 붙이도록 한다. 어느 쪽에 붙이느냐 에 따라 의미가 변하므로 올바른 위치에 붙여야 한다.
위의 outer join 경우, table1에 matching 되는 row가 없는 table2의 모든 row에 대해서 Oracle은 table1의 select list 값들을 모두 NULL로 return해준다.
>>```
>> 아래 쿼리문의 차이점은?
>>```SQL
   SELECT e.id, e.last_name, c.name FROM s_emp e, s_customer c 
   WHERE e.id = c.sales_rep_id (+)  ORDER BY  e.id;
   SELECT e.id, e.last_name, c.name FROM s_emp e, s_customer c 
   WHERE e.id (+) = c.sales_rep_id ORDER BY  e.id;
>>```
>>```SQL   
>>SELECT dname, ename
>>FROM dept d, emp e
>>WHERE d.deptno = e.deptno(+);
>>```  
>   
>Self join   
>>```
Self join의 경우 동일한 table 명이 2개 이상 사용되므로 반드시 table alias를 사용한다.
   SELECT emp.ename, mgr.ename
   FROM emp, emp mgr
   WHERE emp.mgr = mgr.empno;
>>```
>> Example)   
>>```SQL
   SELECT worker.last_name ||' works for '|| manager.last_name 
   FROM s_emp worker, s_emp manager  
   WHERE worker.manager_id=manager.id;
>>```   

##Aggregate Function
* Groups by
>```
원하는 row를 동일한 data들로 group을 만든다.
>```
>Example)   
>>```SQL
select job, avg(sal)
from emp
where hiredate between '81/01/01' and '81/12/31'
group by job;
>>```

* aggregate Function
>```
aggregate 함수를 사용하여 그룹내의 항목들의 aggregate를 구하기 위해선 group by를 이용하여 그룹을 묶어주어야 한다.
group by를 사용하지 않을 경우 table의 모든 항목들에 대한 함수 결과 하나를 반환한다.
>```
>Example) group by를 사용한 쿼리와 사용하지 않은 쿼리
>>```SQL
   SELECT MAX(sal), MIN(sal) FROM emp;
   SELECT job, MAX(sal), MIN(sal) FROM emp GROUP BY job;
>>```

* having 조건
>```
You use aggregate functions in the HAVING clause to eliminate groups from the output based on the results of the aggregate functions.
>```
>```
SELECT   column, aggregate_function 
FROM     table
[WHERE   condition]
[GROUP BY  group_by_expression]
[HAVING      aggregate _condition]
[ORDER BY  column];
위 질의의 실행 순서는 다음과 같다. 
(1) FROM clause의 table에서 WHERE clause를 만족하는 row들을 찾는다. 
(2) (1)의 결과 row들을 GROUP BY clause에 따라 grouping한다. 
(3) (2)의 결과 group들에 대해 HAVING clause를 만족하는 group들을 찾는다. 
(4) (3)의 결과 group들에 대해 SELECT list의 expression을 구한다. 
(5) (4)의 결과를 ORDER BY clause에 따라 정렬한다.
>```

###Advanced Query(SubQuery)
*Subquery의 특징 
>```
1. subquery는 괄호로 묶어야 한다. 
2. subquery는 연산자의 오른쪽에 나타나야 한다. 
3. subquery는 여러 SQL 문장에서 사용 가능하다. 
4. subquery 실행 결과 row의 개수에 따라 operator의 종류를 맞게 써준다. 
>```
>Example)  
>>```SQL
SELECT ename,sal FROM emp 
WHERE sal < (SELECT  AVG(sal) FROM emp);
>>```

*subquery 특징
>subquery는 join을 대체가능   
>example) 서브쿼리 사용으로 join 대체
>>```SQL
SELECT e.ename, e.sal
FROM emp e, (SELECT deptno, MAX(sal) msal FROM emp GROUP BY deptno) g
WHERE e.deptno=g.deptno AND e.sal = g.msal;
->
select ename, sal from emp
where sal in (select max(sal) from emp group by deptno)
>>```
>   

##테이블 관리
* create
>```SQL
CREATE　TABLE [schema.]table_name(
   column datatype[DEFAULT expr] [column_constraints],
   …… ,
   [table_constraints]
);
>```
>Example)
>>```SQL
create table student
(
   sCode    number    primary key,
   sName    char(100),
   sId      char(12),
   sPw      char(12),
   sEmail   char(50),
   sPhone   char(12)
)
>>```
>   
>제약조건   
>>

* insert 명령어
>```SQL
INSERT INTO table_name [(column [, column...] )]
{VALUES (value[, value...])|Subquery};  
>```
>Example)
>>```SQL
insert into student
values(1, 'sam', 'bit', 'bit1234', 'bit@bit.com', '00000000000');
insert into student(sCode,sId,sPw)
values(2, 'aaa', 'aaa1234');
>>```

* update 명령어
>```
UPDATE {table_name |subquery}
SET column= value[,column= value}  [WHERE condition];
>```
>Example)
>>```SQL
update student
set sName = 'jone'
where sCode = 2;
>>```

