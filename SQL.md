#SQL
*SQL(Structured Query Language, 구조화 질의어)는 관계형 데이터베이스 관리 시스템(RDBMS)의 데이터를 관리하기 위해 설계된 특수 목적의 프로그래밍 언어이다.
##DDL, DML, DCL이란?
* **DDL(Data Definition Language)** 은 데이터베이스의 스키마 객체를 생성(CREATE),변경(ALTER), 제거(DROP) 하거나 권한의 부여나 박탈(GRANT, REVOKE), 주석(COMMENT), 자료의 버림(TRUNCATE) 등을 수행하는 문장의 집단을 의미한다.
트랜잭션 제어 가능
    
* **DML(Data Manipulation Language)**은 스키마 객체의 데이터를 입력(INSERT), 수정(UPDATE),조회(SELECT), 삭제(DELETE)하거나 테이블에 잠금을 설정하거나 (LOCK TABLE), SQL문의 처리의 절차에 대한 정보를 얻거나 (EXPLAIN PLAN), PL/SQL 모듈을 호출하는 작업(CALL)의 집단이다.
    
* **DCL(Data Control Language)**은 트랜잭션의 성격을 제어하는 것으로서 SET TRANSACTION, COMMIT, ROLLBACK, SAVEPOINT와 같은 종류가 있다.
  
[참고](http://yagi815.tistory.com/288)

### 데이터베이스 스키마

* 데이터베이스 스키마(database schema)는 데이터베이스에서 자료의 구조, 자료의 표현 방법, 자료 간의 관계를 형식 언어로 정의한 구조  
[참고](https://ko.wikipedia.org/wiki/데이터베이스_스키마)

## SQL 쿼리
###SQL 문장 실행 원리
####SELECT 문 실행 원리



![쿼리 실행](http://cfile7.uf.tistory.com/image/274A363553BA84E00D68A2)  

*유저프로세스가 sql문을 서버프로세스에게 가져다 줍니다.  
서버프로세스가 인스턴스에 들어가서 Parse(구문분석), Bind(치환), Execute(실행), Patch(인출) 4가지 과정을 거쳐서 작업을 합니다.   

1. Parse(구문분석)
  1. Syntax Check(문법검사)
  2. Semantic Check(의미검사)
  3. 권한검사
  4. 실행계획
2. Bind (치환)
3. Execute (실행)
4. Fetch (인출)

* Update 문 실행과정
select 문 실행과정에서 Fatch만 없고 나머지는 동일합니다  
[참고](http://titanwing.tistory.com/entry/SQL-문장-실행-원리)

### SQL 쿼리 문

* INSERT

```
INSERT INTO table_name (column1,column2,column3,...)
VALUES (value1,value2,value3,...);
```

* INSERT INTO SELECT
```
INSERT INTO table2
(column_name(s))
SELECT column_name(s)
FROM table1;
```

* INNER JOIN
```
SELECT column_name(s)
FROM table1
INNER JOIN table2
ON table1.column_name=table2.column_name;
```
![innerjoin](http://www.w3schools.com/sql/img_innerjoin.gif)

* LEFT OUTER JOIN
```
SELECT column_name(s)
FROM table1
LEFT OUTER JOIN table2
ON table1.column_name=table2.column_name;
```
![LEFT OUTER JOIN](http://www.w3schools.com/sql/img_leftjoin.gif)

### 집계함수
* sum()
* avg()
* count()

### WHERE 및 HAVING을 사용하여 행 필터링
* WHERE 에는 집계함수가 들어갈수 없다.

[참고](http://egloos.zum.com/sweeper/v/3000619)

### 서브쿼리

* **스칼라서브쿼리** : SELET 절에서 함수처럼 사용되는 쿼리문을 말하면 **반환 값은 한개 **여야 한다.
* **인라인뷰** : FROM 절에서 임시 공간에 테이블을 생성하여 사용하는 뷰와 비슷한 저장 형태
* **서브쿼리** : WHERE 조건 절에서 비교형태로 사용 되는 형태

### UNION
```
SELECT column_name(s) FROM table1
UNION
SELECT column_name(s) FROM table2;
```

Union : 중복 제거  
Union ALL : 중복 포함

[참고](http://www.1keydata.com/kr/sql/sql-union-all.php)