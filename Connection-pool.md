tomcat의 connection pool 사용
servers server.xml 수정

```
<Context docBase="PJ02" path="/PJ02" reloadable="true" source="org.eclipse.jst.jee.server:PJ02">
	      <Resource name="jdbc/mytest"
	          auth="Container"
	          type="javax.sql.DataSource"
	          driverClassName="com.mysql.jdbc.Driver"
	          url="url"
	          username="username"
	          password="password"
	          maxActive="5"
	          maxIdle="3"
	          maxWait="1000"    
          />
      </Context>
```