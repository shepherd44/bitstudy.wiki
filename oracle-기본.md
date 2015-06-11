#ORACLE 기본
   
##ORACLE DBMS 명령어   
 * conn (ID)/(Password)   
계정 연결   
 * create user (유저네임) identified by (패스워드)   
유저 생성
 * grant (resource), connect to (계정ID)   
 * grant (DBA) to (유저ID);
권한 부여   
 * @(filepath)   
sql파일 실행   
 * set (속성) (속성값);   
속성 설정   
 * rem (문장);   
주석    
 * ed    
마지막 명령어가 저장된 버퍼   
 * /   
마지막 명령어 재실행   
 * exit
종료   
 * DESC name   
테이블 콜롬 속성 확인   
name: Table, View or Synonym name   

##ORACLE SQL 문법
 * 대소문자 구분 안함   
 * 문장의 끝은 ';'   
 * 공백은 무시됨   
 * 
select *|{[ALL|DISTINCT] column | expr[alias],...} from table   
```SQL
select * from (DBNAME);   
select ename, sal, comm from emp;   
```
 * nvl(*,*)   
null일경우 왼쪽값, 아닐경우 오른쪽값으로 대체   
```SQL
select ename, nvl(comm,0) from emp;   
```
 * ||
>문자열 붙이기(strcat)   
```SQL
select ename||'의입사일자:'||hiredate||'.' from emp;   
```
 * literals   
>문자열로 무조건 단따온표 사용('')   
>ex) ex) select ename||'의 생일:'||hiredate||'.' from emp;   
 * dual   
더미 테이블   
```SQL
select 100+100 from dual;    
```   

 * case   
switch - case 문법
```SQL
CASE expr1 WHEN expr2 THEN expr3    
          [WHEN expr4 THEN expr5    
           ……    
           ELSE expr6]     
END
```    
```SQL
select ename, sal, deptno,
case deptno
when 10 then sal * 1.2
when 20 then sal * 1.3
when 30 then sal * 1.1
else sal
end new_sal
from emp
```
 * where
검색 조건 지정
```SQL
select ename from emp where ename == 'Smith';
select ename, sal from emp where sal >= 1000;
```
   

   
 * wildcard   
1. '%'   
0개 이상의 문자
2. '_'   
1개의 문자   


 * comparison operators   
>IN(list)   
>>or 조건으로 검색조건 지정   
>ANY(list)   
>>각 list의 조건을 하나라도 만족하는 데이터를 찾음(=, !=, >, <, <=, >= 필요)   
>ALL(list)   
>>각 list조건을 모두 만족하는 (=, !=, >, <, <=, >= 필요)   
>EXISTS(subquery)   
>>subquery가 하나라도 있다면   
```SQL
select * from emp where deptno in(10,20);
select * from emp where job = any('CLERK','SALESMAN');
```
> between A and B   
> a like b   
> is null   
```SQL
select * from emp where sal between 1000 and 2000;
select * from emp where ename like '%IN%';
select * from emp where hiredate list '81%';
select * from emp where comm is null;
```
 * order by 
정렬
```SQL
select * from emp order by ename;
select * from emp order by 2desc;
select * from emp order by 3desc;
```

 * logical operators

>우선순위   
>>| 우선순위 | operators  |
>>|---|---|
>>| 1 | Arithmetic operators |
>>| 2 | Comparison operators |
>>| 3 | NOT |
>>| 4 | AND |
>>| 5 | OR |

