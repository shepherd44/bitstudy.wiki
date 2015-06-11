#ORACLE 기본
   
##ORACLE DBMS 명령어   
 - conn (ID)/(Password) : 계정 연결   
 - create user (유저네임) identified by (패스워드);
 - grant (resource), connect to (계정ID); - 권한 부여   
 - grant (DBA) to (유저ID); - 권한 부여   
 - @(filepath)   
>    
>sql파일 실행   
 - set (속성) (속성값);   
>    
>속성 설정   
 - rem (문장);   
>    
>주석   
 - ed   
>    
>마지막 명령어가 저장된 버퍼   
 - /   
>마지막 명령어 재실행   
 - exit
>종료   
 - DESC name   
>테이블 콜롬 속성 확인   
>name: Table, View or Synonym name   

##ORACLE SQL 문법
 - 대소문자 구분 안함   
 - 문장의 끝은 ';'   
 - 공백은 무시됨   

 - select *|{[ALL|DISTINCT] column | expr[alias],...} from table   
>
>ex) select * from (DBNAME);   
>select ename, sal, comm from emp;   
 - nvl(*,*)   
>    
> null일경우 왼쪽값, 아닐경우 오른쪽값으로 대체   
>     