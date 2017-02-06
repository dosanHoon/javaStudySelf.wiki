
##DATABASE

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
ex)oracle , mysql

###Oracle architecture
####Oracle SGA/PGA
 * SGA(System Global Area) - 모든 사용자가 공유 가능하여 사용 
 * PGA(Program Global Area) - 사용자마다 공유하지 않고 개별적으로 사용

[Oracle SGA/PGA 참고](http://1duffy.tistory.com/18)  
[Oracle architecture 참고](http://o2sunn.tistory.com/21)

###Oracle Sql 처리 과정
####* Parse(구문분석) -> Bind( 바인드) -> Execute(실행) -> Fetch(인출)
![](http://cfile3.uf.tistory.com/image/23014F4E51F69BF324D8EF)

#### ※ SQL 파싱(Parsing)
파싱종류	| 설명
-------|-----
소프트파싱 (Soft Parsing) | SQL과 실행계획을 캐시에서 찾아 곧바로 실행단계로 넘어가는 경우
하드파싱(Hard Parsing) | SQL과 실행계획을 캐시에서 찾지 못해 최적화 과정을 거치고 나서 실행단계로 넘어가는 경우
#### ※ Optimizer : 만들어져있는 가장 좋은 인덱스에 실행계획 생성
(최적의 SQL사용 + 전략적 인덱스 구성, 각종 무결성 제약조건 설정)  
[참고](http://www.dbguide.net/db.db?cmd=view&boardUid=148212&boardConfigUid=9&categoryUid=216&boardIdx=137&boardStep=1)

###Data Block, Extent, Segment
![database](http://cfile7.uf.tistory.com/image/140B8C4F50F6C9F0226455)  
[참고](http://hayleyfish.tistory.com/74)

##Mybatis

#### 설치
[mybatis lib](https://github.com/mybatis/mybatis-3/releases)  

 mybatis-3.4.2.jar 라이브러리추가  

#### configuration

```
<configuration>
  <environments default="development">
    <environment id="development">
      <transactionManager type="JDBC"/>
      <dataSource type="POOLED">
        <property name="driver" value="${driver}"/>
        <property name="url" value="${url}"/>
        <property name="username" value="${username}"/>
        <property name="password" value="${password}"/>
      </dataSource>
    </environment>
  </environments>
  <mappers>
    <mapper resource="org/mybatis/example/BlogMapper.xml"/>
  </mappers>
</configuration>
```

### SqlSessionFactory 빌드


```
String resource = "org/mybatis/example/mybatis-config.xml";
InputStream inputStream = Resources.getResourceAsStream(resource);
SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(inputStream);
```

### SQL 구문 매핑


```
<mapper namespace="org.mybatis.example.BlogMapper">
  <select id="selectBlog" resultType="Blog">
    select * from Blog where id = #{id}
  </select>
</mapper>
```

### 매핑된 SQL 구문 호출


```
Blog blog = (Blog) session.selectOne("org.mybatis.example.BlogMapper.selectBlog", 101);
```

```
BlogMapper mapper = session.getMapper(BlogMapper.class);
Blog blog = mapper.selectBlog(101);
```

2번째 권장

[참고](http://www.mybatis.org/mybatis-3/ko/getting-started.html)