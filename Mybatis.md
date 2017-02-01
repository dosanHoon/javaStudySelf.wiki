
# Mybatis

### DATA 타입
ex) Mysql DATA 타입

데이터타입  | 크기 | 예제
------------- | -------------|----------
CHAR(n)  | 정확히 n (<=255) | CHAR(5) 'Hello'는 5바이트 사용<br/>CHAR(50) 'Hello'는 50바이트 사용
VARCHAR(n)  | 최대 n 까지(<=65535) | VARCHAR(100)'Hello'는 5바이트 사용<br/>VARCHAR(5) 'Hello'는 5바이트 사용
TINYBLOB(n)  | 최대 n (<=255) | 바이너리 데이터로 취급
BLOB(n)  | 최대 n (<=65535) | 바이너리 데이터로 취급

데이터타입  | 크기 | 최소값 | 최대값
------------- | -------------|----------|----------
TINYINT  | 1 | -128<br/>*0 |127 <br/>*255
SMALLINT  | 2 | -32768<br/>*0 |32767<br/>*65535 
MEDIUMINT  | 3 | -8388608 <br/> *0 |8388607 <br/> *16777215
INT or INTEGER  | 4 | -2147483648 <br/> *0 |2147483647 <br/> *4294967295 

*UNSIGNED 일 경우

[mysql data 타입 참고](http://ra2kstar.tistory.com/82)  
[oracle data 타입 참고](http://blog.daum.net/jinfengkuy1/51)  
[텍스트파일(아스키파일) / 이진파일(바이너리파일) 의 차이점 참고](http://mwultong.blogspot.com/2006/09/text-file-binary-file.html)

###DBMS 
DBMS (database management system) 데이터베이스 관리 시스템
ex)orcle , mysql

###Oracle architecture
####Oracle SGA/PGA
 * SGA(System Global Area) - 모든 사용자가 공유 가능하여 사용 
 * PGA(Program Global Area) - 사용자마다 공유하지 않고 개별적으로 사용

[Oracle SGA/PGA 참고](http://1duffy.tistory.com/18)
[Oracle architecture 참고](http://o2sunn.tistory.com/21)

####Data Block, Extent, Segment
![database](http://cfile7.uf.tistory.com/image/140B8C4F50F6C9F0226455)  
[참고](http://hayleyfish.tistory.com/74)



