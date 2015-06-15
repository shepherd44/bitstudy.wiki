#Oracle Create table
목차
:   
##명령어

##조건


###Referential 
*Cascade

history table 만들기
```SQL
create table class_history
as select * from class;
insert into class_history
select * from class;
```